# DCX Research AI Agent: 4개 도메인 고객 데이터 수집 워크플로 (n8n)

> **LG전자 AX School 2차 팀 프로젝트(LG AI 베베)에서 내가 직접 설계·구현한 n8n 에이전트 워크플로**입니다. (2026년 9~10월)

채팅으로 조사 목적, 키워드, 수집 도메인, 기간을 받으면 **네이버 카페(커뮤니티), 네이버 블로그, 네이버 뉴스, 유튜브**에서 글을 모아 하나의 공통 스키마로 정리하는 n8n 워크플로다. 수집한 글은 TypeSafe Jev API로 관련성과 광고·노이즈 여부를 판정해 걸러내고, 사람이 도메인별 데이터 현황을 확인한 뒤 추가 수집을 하거나 분석 단계로 넘긴다. 프로젝트에서는 아기 수면과 관련해 부모들이 겪는 불편을 모으는 데 썼다.

- **파일:** `workflow.json`은 n8n에서 바로 가져올 수 있는 공개용 사본이다. 자격증명, API 키, webhook ID, 스프레드시트 ID, 계정 정보는 지웠고, 수집된 게시글(pinData)은 들어 있지 않다.

---

## 화면

전체 캔버스 (노드 115개)

![overview](images/overview.png)

4개 도메인 수집 구간: 키워드 확장 → 도메인별 검색 API → 중복 제거 → 공개·기간 필터 → 공통 스키마 → Merge

![collection](images/collection.png)

병합 이후: TypeSafe Jev 관련성·노이즈 판정 → 데이터 품질 분석 → 고정 Human Checkpoint

![pipeline](images/pipeline.png)

분석 Planner와 Tool 체인, Agent Evaluation Loop

![agents](images/agents.png)

---

## 1. 수집 대상

| 도메인 | `source` 값 | 수집 방법 |
|---|---|---|
| 네이버 카페 (커뮤니티) | `naver_cafe` | NCP 검색 API(`/search/v1/cafearticle`)로 후보를 찾은 뒤 공개 글만 본문을 가져온다. 회원 전용 글은 건수만 기록한다. |
| 네이버 블로그 | `naver_blog` | NCP 검색 API(`/search/v1/blog`)로 후보를 찾고 모바일 PostView에서 본문을 가져온다. 네이버 외 블로그는 대상 외(`NON_NAVER_BLOG`)로 기록만 한다. |
| 네이버 뉴스 | `naver_news` | NCP 검색 API(`/search/v1/news`)로 찾은 기사를 제목과 요약만으로 먼저 판정해 관련 확률 0.3 미만을 빼고, 남은 기사만 `n.news.naver.com`에서 본문을 가져온다. 언론사만 다른 같은 보도자료는 `DUPLICATE_STORY`로 제외한다. |
| 유튜브 | `youtube`, `youtube_transcript`, `youtube_description` | YouTube Data API v3로 영상을 찾고, 1시간 초과·라이브·어린이용 영상을 뺀 뒤 댓글, 자막, 설명글을 모은다. 댓글은 고객 목소리로, 자막과 설명글은 정보성 근거로 나눠 쓴다. |

모든 도메인은 키워드 확장, 중복 제거(URL 기준), 공개 여부와 기간 필터를 거친다. `Route Community`와 `Route Review` 분기는 다른 수집기를 붙일 수 있게 남겨 둔 자리(stub)이며 지금은 빈 결과를 돌려준다.

## 2. 트리거

- **`When chat message received` (Chat Trigger):** n8n 채팅 창에 조사 요청을 보내면 실행이 시작된다. 조사 목적, 키워드, 도메인, 기간, 원하는 출력물 가운데 빠진 값이 있으면 Chat 노드(`sendAndWait`)가 같은 실행 안에서 다시 묻는다.

첫 메시지 예시:

```
아기 수면과 관련해서 부모들이 겪는 불편과 문제를 알고 싶어.
키워드는 "아기 수면", "아기 잠투정", "통잠"으로 하고, 네이버 블로그와 유튜브에서 수집해줘.
기간은 최근 5년이야. 결과로는 페르소나, 페인포인트, 기회영역을 보고 싶어.
```

## 3. 노드 흐름

노드 이름을 실행 순서대로 적었다. 괄호 안은 AI Agent에 붙은 하위 노드다.

**① 조사 범위 확인**

`When chat message received` → `Research Scope Agent` (OpenAI Chat Model, Conversation Memory, Research Config Parser) → `Normalize Research Config` → `Research Config Complete?`
- 값이 빠졌으면 `Ask Missing Research Info`로 다시 묻는다.
- 값이 다 있으면 `Keyword Expansion Agent` (Keyword Parser) → `Build Domain Collection Jobs`로 넘어간다.

**② 도메인별 수집 (병렬 분기 → `Merge Domain Results`)**

- **카페:** `Route Naver Cafe` → `Expand Cafe Keywords` → `NAVER Cafe Search API` → `Split + Deduplicate Cafe Results` → `Fetch Cafe Articles (Naver API)` → `Public + In-Period Only` → `Cafe → Common Schema`
- **블로그:** `Route Naver Blog` → `Expand Blog Keywords` → `NAVER Blog Search API` → `Split + Deduplicate Blog Results` → `Fetch Blog Posts (Naver)` → `Blog Public + In-Period Only` → `Blog → Common Schema`
- **뉴스:** `Route Naver News` → `Expand News Keywords` → `NAVER News Search API` → `Split + Deduplicate News Results` → `Build News Prefilter Request` → `TypeSafe Jev — News Prefilter` → `Apply News Prefilter` → `Fetch News Articles (Naver)` → `News Public + In-Period Only` → `News → Common Schema`
- **유튜브:** `Route YouTube` → `Expand YouTube Keywords` → `YouTube Search API` → `Split + Deduplicate YouTube Videos` → `YouTube Video Details API` → `Select YouTube Videos` → `YouTube Comments API` → `Flatten YouTube Comments` → `Fetch YouTube Transcripts` → `Add YouTube Descriptions` → `YouTube Public + In-Period Only` → `YouTube → Common Schema`
- **확장용 자리:** `Route Community` → `Community Collector (CONFIGURE)`, `Route Review` → `Review Collector (CONFIGURE)`
- **원본 저장(선택):** `Google Sheets — RAW_*` 노드 6개가 각 도메인 원본을 시트에 쌓도록 되어 있으며 기본값은 꺼짐(disabled)이다.

**③ 관련성 판정과 회차 누적**

`Merge Domain Results` → `Build Jev Request` → `TypeSafe Jev — Judge Relevance & Noise` → `Attach JEV Labels` → `Accumulate Rounds`

**④ 사람 확인 (Human-in-the-loop)**

`Preliminary Data Quality Analyzer` → `Data Strategy Recommendation Agent` (Data Strategy Parser) → `Build Fixed Data Checkpoint` → `FIXED HITL — Choose Data Strategy` → `Parse Human Data Strategy` → `Additional Collection?`
- 추가 수집을 고르면 `Ask Additional Collection Scope` → `Research Scope Agent`로 돌아가 새 글만 더한다.
- 진행을 고르면 `Schema Normalize + Clean + Dedupe`에서 분석 대상 글을 확정한다.

**⑤ 분석 단계로 전달 (수집 결과를 받는 뒷단)**

`Analysis Planner Agent` (Analysis Plan Parser) → `LDA / Topic Tool (REPLACE WITH Python)` → `Actor Extraction Tool` → `Action Extraction Tool` → `Pain Point Tool` → `Opportunity Area Tool` → `Persona Evidence + Generator` → `Insight Tool` → `Collect Analysis Results` → `Analysis Quality Evaluator Agent` (Quality Eval Parser) → `Evidence Sufficient?`
- 근거가 충분하면 `Final Synthesis Agent` → `Send Final Report to Chat`로 끝난다.
- 부족하면 `Agent Recommendation - Human Decision` → `Human Wants Report?`를 거쳐 리포트로 가거나 `Analysis Planner Agent`에서 다시 계획한다.

> 분석 단계의 Tool 노드(LDA, Actor, Action, Pain Point, Opportunity, Persona, Insight)는 교체 가능한 stub 구조다. Analysis Planner Agent가 어떤 도구를 실행할지 판단하고, LDA는 Python 구현으로 바꿔 끼울 자리로 남겨 두었다.

**연결하지 않고 남겨 둔 노드:** 네이버 카페 본문 수집 방식을 바꿔 가며 시도한 흔적이다. 시행착오 내용은 캔버스의 메모(Sticky Note)에 적어 두었다.
- `Fetch Public Cafe Article` → `Extract ArticleRead URL` → `Fetch ArticleRead Body`: 첫 시도였는데, HTTP 요청만으로는 본문 대신 HTML 껍데기만 받았다.
- `Build Cafe Enrichment Batch` → `Run an Actor` → `Get dataset items`: Apify 헤드리스 브라우저로 수집하려던 시도다.
- `TEST - Limit 5 Cafe Articles` → `Extract Cafe Article Key` → `Naver Cafe Gate Info` → `Naver Cafe Article API` → `Attach Cafe Search Metadata`: 대량 운영 때 쓸 HTTP 노드 체인으로, 지금은 Code 노드 하나(`Fetch Cafe Articles (Naver API)`)가 이 역할을 대신한다.

## 4. 출력 형식

**도메인 공통 스키마 (수집 직후, 행 1개 = 글/댓글/자막 구간 1개)**

| 필드 | 설명 |
|---|---|
| `source` | `naver_cafe`, `naver_blog`, `naver_news`, `youtube`, `youtube_transcript`, `youtube_description` |
| `keyword` | 이 글을 찾은 검색어 |
| `title` | 글 제목 (유튜브는 영상 제목) |
| `content` | 본문, 댓글, 자막 구간(1,500자 단위) 또는 설명글 |
| `date` | 작성일 (자막·설명글은 영상 게시일) |
| `url` | 원문 링크 |
| `author` | 카페 글과 유튜브 댓글은 저장하지 않음(`null`), 블로그는 블로거 닉네임, 뉴스는 언론사, 자막·설명글은 채널명 |
| `engagement` | 블로그 댓글 수, 유튜브 댓글 좋아요 수 또는 조회수 (`engagement_basis`에 기준 표시) |

**판정 후 추가되는 필드:** `jev_status`, `jev_is_relevant`, `jev_analyzable`, `jev_is_ad_or_noise`, `jev_content_type`, `jev_relevance_score`, `jev_reason`, `jev_p_*`(원 확률값), `collection_round`(몇 번째 수집 회차인지)

**분석 단계로 넘기는 형태:** `Schema Normalize + Clean + Dedupe`가 관련 있음, 분석 가능, 광고 아님으로 판정된 글만 남겨 `post_id`(`P1`, `P2`, …)를 붙이고, 제외한 글은 사유별 건수(`not_relevant`, `ad_or_noise` 등)만 기록한다.

```json
{
  "post_id": "P1",
  "source": "naver_blog",
  "keyword": "아기 잠투정",
  "title": "(예시) 100일 아기 밤잠 잠투정 기록",
  "content": "(예시 본문)",
  "date": "2025-03-14",
  "url": "https://blog.naver.com/<blogId>/<logNo>",
  "author": "",
  "engagement": 12,
  "jev_content_type": "experience",
  "jev_relevance_score": 0.91
}
```

위 값은 형식을 보여 주기 위한 예시이며 실제 수집 데이터가 아니다.

- **채팅 응답:** 수집 현황 체크포인트(도메인별 원본 수, 분석 가능 수, 관련도·노이즈·신선도, 에이전트 추천)와 최종 리포트를 n8n 채팅 창으로 보낸다.
- **Google Sheets(선택):** `RAW_Naver_Cafe`, `RAW_Naver_Blog`, `RAW_Naver_News`, `RAW_YouTube`, `RAW_Community`, `RAW_Review` 탭에 원본을 저장할 수 있다.

## 5. 사용한 n8n 노드

| 노드 | 개수 | 쓰임 |
|---|---:|---|
| Code (`n8n-nodes-base.code`) | 39 | 키워드 확장, 본문 수집 루프, 중복 제거, 공통 스키마 변환, 판정 요청 생성, 회차 누적 |
| HTTP Request (`n8n-nodes-base.httpRequest`) | 12 | NCP 검색 API, YouTube Data API, TypeSafe Jev API, 네이버 카페 API |
| If (`n8n-nodes-base.if`) | 10 | 도메인 라우팅, 입력 완료 여부, 추가 수집 여부, 근거 충분 여부 |
| Filter (`n8n-nodes-base.filter`) | 4 | 공개 글 + 기간 내 필터 |
| Merge (`n8n-nodes-base.merge`) | 1 | 6개 도메인 결과 합치기 |
| Limit (`n8n-nodes-base.limit`) | 1 | 테스트용 개수 제한 (보류 체인) |
| Google Sheets (`n8n-nodes-base.googleSheets`) | 6 | 도메인별 원본 저장 (기본 꺼짐) |
| Sticky Note | 15 | 단계 설명, 시행착오 기록, 예문 |
| Chat Trigger (`@n8n/n8n-nodes-langchain.chatTrigger`) | 1 | 채팅 시작 |
| Chat (`@n8n/n8n-nodes-langchain.chat`) | 5 | 사람에게 묻고 답을 기다림(`sendAndWait`), 최종 리포트 전송 |
| AI Agent (`@n8n/n8n-nodes-langchain.agent`) | 6 | 조사 범위 파악, 키워드 확장, 데이터 전략 추천, 분석 계획, 품질 평가, 최종 종합 |
| Basic LLM Chain (`@n8n/n8n-nodes-langchain.chainLlm`) | 6 | Actor·Action·Pain Point·기회영역·페르소나·인사이트 도구 |
| Structured Output Parser | 5 | 에이전트 출력을 JSON으로 고정 |
| OpenAI Chat Model | 1 | 모든 에이전트와 체인이 함께 쓰는 LLM |
| Simple Memory (`memoryBufferWindow`) | 1 | 채팅 대화 기억 |
| Apify (`@apify/n8n-nodes-apify`, 커뮤니티 노드) | 2 | 헤드리스 브라우저 수집 시도 (보류 체인) |

## 6. 실행하려면

이 워크플로에는 자격증명이 들어 있지 않다. **실행하려면 각자 자격증명을 만들어 해당 노드에 연결해야 한다.**

1. **n8n 준비:** n8n 2.31.7(Docker)에서 만들었다. Apify 노드를 쓰려면 커뮤니티 노드 `@apify/n8n-nodes-apify`를 설치한다(보류 체인에만 있으므로 설치하지 않아도 주 흐름은 돈다).
2. **가져오기:** n8n 편집 화면에서 *Import from File*로 `workflow.json`을 불러온다.
3. **자격증명 연결:**

| 서비스 | 자격증명 종류 | 연결할 노드 |
|---|---|---|
| OpenAI | OpenAI API | `OpenAI Chat Model` |
| 네이버 클라우드(NCP) 검색 API | 헤더 값 직접 입력: `X-NCP-APIGW-API-KEY-ID`, `X-NCP-APIGW-API-KEY` | `NAVER Cafe/Blog/News Search API`의 `YOUR_NCP_API_KEY_ID`, `YOUR_NCP_API_KEY` 자리를 바꾼다. 공유할 생각이라면 Header Auth 자격증명으로 옮기는 편이 안전하다. |
| TypeSafe Jev | Header Auth (Name `Authorization`, Value `Bearer <키>`) | `TypeSafe Jev — Judge Relevance & Noise`, `TypeSafe Jev — News Prefilter` |
| YouTube Data API v3 | Query Auth (Name `key`) | `YouTube Search API`, `YouTube Video Details API`, `YouTube Comments API` |
| Google Sheets (선택) | Google Sheets OAuth2 | `Google Sheets — RAW_*` 노드를 켜고 Spreadsheet ID를 넣는다. |
| Apify (선택) | Apify API | `Run an Actor`, `Get dataset items` |

4. **수집량 조절:** 테스트할 때는 각 `Fetch …` Code 노드 위쪽의 `PUBLIC_TARGET`(도메인당 공개 글 목표 수)을 작게 둔다. 수집량을 크게 늘리면 Code 노드가 실행 시간 제한에 걸리므로 `N8N_RUNNERS_TASK_TIMEOUT`을 늘려야 한다.
5. **주의:** 네이버 카페 본문과 유튜브 자막은 공식 공개 API가 아닌 경로로 가져오기 때문에 서비스 구조가 바뀌면 동작하지 않을 수 있다. 사용하기 전에 각 서비스의 이용약관을 확인해야 한다. 카페 글과 유튜브 댓글은 작성자를 저장하지 않지만 블로그는 닉네임이 남으므로, 수집 결과를 공유할 때는 이 값을 지워야 한다.

---

## English summary

An n8n workflow I designed and built for the **LG AI 베베 team project (2nd team project) at LG Electronics AX School, Sep–Oct 2026**. A chat message (Chat Trigger) defines the research goal, keywords, domains and period. The workflow then expands keywords and collects posts in parallel from **Naver Cafe (community), Naver Blog, Naver News and YouTube** (comments, transcripts, descriptions), deduplicates them and maps them to one common schema (`source, keyword, title, content, date, url, author, engagement`). Each post is labeled for relevance and ad/noise with the TypeSafe Jev API. A human checkpoint in the chat decides whether to collect more or move on, and the cleaned posts are passed to the downstream analysis agents. Built with Code, HTTP Request, If/Filter/Merge, Chat and LangChain Agent nodes (OpenAI). **No credentials are included:** add your own OpenAI, Naver Cloud search API, TypeSafe Jev and YouTube Data API keys before running.
