# LangChain OpenWiki 기술 검토 — AgentOps KB(OKF) 적용 관점

- 검토일: 2026-08-17
- 검토 대상: [langchain-ai/openwiki](https://github.com/langchain-ai/openwiki) `v0.3.3` (commit `31dddea`, MIT, Node >= 22)
- 기준 스펙: [Open Knowledge Format (OKF)](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md) — **현재 원문은 v0.2**

## 0. 검토 전제 (중요)

`kajohyang/agentops-kb`, `agentops-skill`, `agentops-runtime-code`, `agentops-pii-guard` 네 리포지토리를 모두 확인했으나 **커밋이 하나도 없는 빈 리포지토리**였다. 따라서 "우리가 설계한 AgentOps KB(OKF)" 산출물과 1:1 대조는 하지 못했고, 아래 검토는

1. OpenWiki 소스 코드 실측(직접 클론·정독),
2. OKF 스펙 원문,
3. AgentOps KB에 일반적으로 요구되는 요건(출처·신뢰도·수명주기·PII 경계·감사 추적)

을 기준으로 작성했다. 설계 문서를 리포에 올려주면 항목별 갭 분석으로 다시 좁힐 수 있다.

## 1. 결론 요약

**"KB 생성/갱신 파이프라인"으로는 채택 권고, "KB 거버넌스 레이어"로는 불충분.**

OpenWiki는 OKF 번들을 만들어 주지만, OKF v0.2가 정의한 신뢰·출처 계열(`generated` / `verified` / `sources` / `status` / `stale_after`)을 **생성하지도, 검증하지도 않는다**. AgentOps KB의 핵심 가치가 "이 지식을 믿어도 되는가"라면 그 레이어는 우리가 별도로 얹어야 한다. 반대로 "리포 → 구조화된 에이전트용 컨텍스트" 변환과 그 자기수복(self-healing) 루프는 직접 만들 이유가 없을 만큼 잘 되어 있다.

## 2. 아키텍처 (실측)

DeepAgents 기반 문서화 에이전트를 **결정론적 미들웨어가 앞뒤로 감싸는** 샌드위치 구조다 (`src/agent/okf-middleware.ts:31-88`).

| 단계 | 주체 | 하는 일 |
|---|---|---|
| `beforeAgent` | 코드 | `migrateWikiToOkf` — 기존 페이지 front matter를 OKF 적합 상태로 정규화 |
| `wrapToolCall` | 코드 | 쓰기 도구 결과에 front matter 위반 경고를 붙여 모델에게 되돌림 |
| 본문 생성 | 모델 | 소스 근거 기반 문서 작성 (`/openwiki` 하위만 쓰기 가능) |
| `afterAgent` | 코드 | Mermaid 검증 → `index.md` 결정론 재생성 → 내부 링크 검증/스탬프 |

- **증분 갱신**: `/openwiki/.last-update.json`의 `gitHead`와 현재 HEAD를 diff (`src/agent/prompts/code.ts:387,418`). → CI에서 `fetch-depth: 0` 필수, 얕은 클론이면 변경 요약이 빈 채로 돈다.
- **디렉터리 인덱스는 코드가 생성**(`src/okf/index-sync.ts`), 본문·front matter는 모델. 즉 **구조는 결정론적, 내용은 확률적**.
- **경계**: docs-only 백엔드로 `/openwiki` 외 쓰기 차단, `AGENTS.md`/`CLAUDE.md`는 `<!-- OPENWIKI:START -->` 블록만 갱신.

## 3. OKF 적합성 평가

| OKF 항목 | OpenWiki 구현 | 판정 |
|---|---|---|
| 필수 `type` | 파싱·비어있지 않음 검증 (`src/okf/frontmatter.ts:118`) | 충족 |
| `title`/`description`/`resource`/`timestamp` 문자열 검증 | 구현 (`OKF_STRING_FIELDS`) | 충족 |
| `tags` 리스트 검증 | 구현 | 충족 |
| 예약 파일 `index.md` | 결정론적 생성, 모델 편집 금지 | 충족(스펙 이상) |
| 예약 파일 `log.md` | **아무도 생성하지 않음.** 인덱스 제외 목록에만 존재 (`src/okf/index-sync.ts:15-21`) | **미구현** |
| 확장 필드 라운드트립 보존 | 정상 경로에서는 보존 | 조건부 충족 (§4 R2) |
| `okf_version` 선언 | 루트 인덱스에 `"0.1"` **하드코딩** (`src/okf/index-sync.ts:236`) | **버전 드리프트** |
| 신뢰/출처 계열 (`generated`,`verified`,`sources`,`status`,`stale_after`) | 미지원 | **미구현** |
| 깨진 링크 처리 | 실패시키지 않고 HTML 주석 스탬프 (`src/agent/wiki-link-validator.ts`) | fail-open |

## 4. 리스크 (우선순위 순)

### R1. PII/시크릿 경계가 "프롬프트 + 읽기 차단"까지만 — 우리 프로젝트와 정면으로 관련
`.openwikiignore`는 파일시스템 탐색과 shell 실행을 필터링하는 **읽기 경계**다. README가 명시하듯 *"해당 주제가 문서에 언급되지 않음을 보장하지 않는다"* — 테스트·README·커밋 메시지 같은 허용된 근거로부터 모델이 추론해 쓸 수 있다. 시크릿 금지도 시스템 프롬프트의 규범(`src/agent/prompts/code.ts:56-60`)일 뿐 강제 검사가 아니다.

> 대응: 생성 산출물(`openwiki/**`)을 **agentops-pii-guard의 스캔 대상으로 반드시 게이트**. OpenWiki가 여는 docs PR에 PII 스캐너를 required check로 걸면 이 갭은 닫힌다. 오히려 우리 제품의 자연스러운 적용처다.

### R2. 비적합 페이지의 확장 필드 유실
`normalizeConceptContent`는 `type`이 없거나 YAML 파싱이 깨진 페이지를 **최소 front matter(`type`,`title`,`openwiki_generated: true`)로 재구성**하고, `openwiki_translation_pending` 하나를 제외한 **모든 확장 필드를 버린다** (`src/okf/frontmatter.ts:380-399`, `PRESERVED_EXTENSION_FIELDS`).

- 발동 조건은 좁다: `type`이 유효하면 파일은 그대로 통과(`changed: false`).
- 그러나 모델이 YAML을 한 번 깨뜨리면, 우리가 심어둔 `owner`, `pii_class`, `verified`, `sources` 같은 거버넌스 필드가 **조용히 사라진다**.

> 대응: 거버넌스 메타데이터를 페이지 front matter에만 두지 말 것. 별도 사이드카(`kb/governance/*.yaml`) 또는 커밋 후 재주입 단계를 두고, PR diff에서 `openwiki_generated: true` 출현을 경보로 취급.

### R3. OKF 버전 핀 0.1 vs 스펙 0.2
프롬프트·인덱스 생성기 전반이 `"0.1"`로 고정되어 있다. v0.2가 추가한 것이 바로 우리에게 필요한 신뢰·수명주기 필드(`verified`, `status`, `stale_after`)이므로, 우리 KB가 v0.2를 목표로 한다면 **OpenWiki 산출물은 v0.2 하위집합**으로만 취급해야 한다.

### R4. 감사 추적(log.md) 부재
OKF의 변경 이력 문서를 생성하지 않으므로, "언제 무엇이 왜 바뀌었나"는 git 히스토리와 docs PR로만 남는다. AgentOps 관점에서 KB 변경 이력이 KB 안에 없다는 건 약점. 우리가 후처리로 `log.md`를 생성하는 편이 저렴하다.

### R5. 라이브러리 API 없음
`package.json`에 `exports` 없이 `bin`만 노출한다. OKF 검증기(`src/okf/*`)를 우리 파이프라인에서 재사용하려면 **CLI 호출 또는 벤더링/포크**가 필요하다. MIT라 라이선스 제약은 없다.

### R6. 텔레메트리 기본 ON
익명·집계 수준이고(파일 내용/경로/리포명/프롬프트 미수집), `OPENWIKI_TELEMETRY_DISABLED=1` 또는 `DO_NOT_TRACK=1`로 끌 수 있다. 다만 제공 CI 예제에서는 **주석 처리된 상태**라 그대로 복사하면 켜진 채 돈다. 사내 표준 워크플로에는 명시적으로 박아둘 것.

### R7. CI 예제의 권한 범위
예제 워크플로는 `contents: write` + `pull-requests: write`에, `add-paths`에 **워크플로 파일 자신(`.github/workflows/openwiki-update.yml`)까지** 포함한다. 자기 수정 경로는 공급망 관점에서 제거 권장.

### R8. 폐쇄망 제약
`openwiki visualize`(및 static export)는 그래프/Markdown/다이어그램 라이브러리를 **공용 CDN에서 로드**한다. 내부망 배포 시 별도 번들링 필요.

### R9. 비용·시간
`--init`은 리포 전체 스캔형이라 초기 비용이 크다. 12개 프로바이더를 지원하므로 게이트웨이(LiteLLM 등) 뒤에서 모델을 통제하는 구성이 가능하다.

## 5. AgentOps 관점 강점

- **자기수복 루프**: 깨진 Mermaid는 `text` 펜스로 강등 + 사유 주석 → 다음 `--update`가 그 주석을 보고 복구. 깨진 링크도 인라인 스탬프 후 다음 회차 복구. 실패를 축적하지 않고 **회차를 거듭할수록 수렴**하는 설계는 그대로 배울 만하다.
- **무변경 = 무커밋**: 실행 후 스냅샷 비교로 변경 없을 때 메타데이터도 안 쓴다 → 스케줄 잡이 PR 소음을 만들지 않는다.
- **`openwiki` 확장 네임스페이스**가 우리 스킬 라우팅과 궁합이 좋다: `roles`, `change_kinds`, `source_paths`, `symbols`, `test_paths`, `invariants`, `validation_commands` (`src/agent/prompts/code.ts:120-140`). 특히 `invariants` + `validation_commands`는 런타임 에이전트가 "이 영역을 건드렸으면 이 검증을 돌려라"로 바로 소비 가능.
- **LangSmith 커넥터(code 모드)**: 최근 트레이스(도구 호출·실패·지연)를 문서에 반영. AgentOps에 직결되는 기능. 단 **프로젝트당 20 트레이스, 그중 에러 최대 10개로 고정**(`src/connectors/sources/langsmith/index.ts`, `MAX_TRACES`/`ERROR_CAP`)이고 설정 불가 — 통계적 대표성보다 "이상치 샘플"에 가깝다는 점을 이해하고 써야 한다.
- **커스텀 MCP 커넥터**로 우리 내부 소스를 별도 통합 없이 연결 가능.

## 6. 권고 채택안

1. **파일럿(1주)**: `agentops-runtime-code` 한 곳에 `openwiki --init`. 산출물을 OKF v0.2 기준으로 갭 측정(특히 `type` 어휘의 일관성).
2. **PII 게이트 결합**: OpenWiki docs PR에 `agentops-pii-guard`를 required check로. 우리 스택에서 OpenWiki를 안전하게 쓰는 전제 조건이자, 동시에 pii-guard의 레퍼런스 유스케이스.
3. **거버넌스 후처리 단계 추가**: `openwiki --update` 이후 우리 스크립트가 (a) `log.md` 생성, (b) `generated`/`sources`/`status`/`stale_after` 주입, (c) `openwiki_generated: true` 잔존 페이지 경보, (d) 깨진 링크 스탬프 수를 KB 품질 지표로 집계.
4. **모델·텔레메트리 표준화**: 사내 게이트웨이 고정 + `OPENWIKI_TELEMETRY_DISABLED=1` 명시, 워크플로 자기수정 경로 제거.
5. **재평가 트리거**: 업스트림이 `okf_version`을 0.2로 올리고 신뢰 계열을 지원하면 3번의 후처리 대부분을 걷어낼 수 있다. 0.3.x는 변화가 빠르므로(체인지로그 기준 주 단위) 버전 핀 운용 권장.

## 7. 근거 파일

- `src/agent/okf-middleware.ts` — 미들웨어 3단 구조
- `src/okf/frontmatter.ts` — OKF 검증/정규화, 확장 필드 보존 정책
- `src/okf/index-sync.ts` — 결정론적 인덱스, `okf_version` 하드코딩
- `src/agent/prompts/code.ts` — front matter 규약, 보안 규칙, 증분 갱신 지시
- `src/agent/wiki-link-validator.ts` — 링크 fail-open 스탬프
- `src/connectors/sources/langsmith/` — 트레이스 샘플링 상한
- `examples/openwiki-update.yml` — CI 권한/텔레메트리 기본값
