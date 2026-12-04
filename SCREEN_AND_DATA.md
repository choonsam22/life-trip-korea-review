# 서울 첫날의 화면·엔진·저장 구조

2026-12-04 기준 제품은 seoul-1.6.0이다. 아래에서 “완료 및 검증됨”은 적시한 범위의 동작만 뜻한다. 이 문서는 요구사항 추적표의 U-01~04, C-04, T-01~06을 상세화한다. [Master PRD §10~12](PRD_BASELINE.md) · [요구사항별 판정](TRACEABILITY.md)

## 1. 플레이 화면 SCR-01~20

원본 §10에는 우선순위가 붙은 화면군 15개가 있고 개별 SCR 번호는 없다. 여기서는 Character/Departure, Wallet/Quest, Passport/Album, NPC/Creator, Shop/Checkout을 각각 둘로 나눠 검토용 ID 20개를 부여했다. 현재는 한 장면 위에 선택지와 여권·지도·수첩을 여는 구성이다. 각 행은 독립 탭 신설 요청이 아니다. 코드·시험 열의 약칭은 표 아래에 연결했다.

| ID · 목적 | 상태 | 현재 화면·증거 | 남은 일 → 해당 화면이 완료되는 조건 |
|---|---|---|---|
| SCR-01 Landing · 여행 시작 | 부분 구현 | 표지·무료 시작·언어, 별도 실플레이 녹화 A·F | 표지의 10~20초 실플레이·게임/연출 표시 → 느린 연결에서도 시작하고 촬영 장면으로 진입 |
| SCR-02 Character · 나만의 여행 | 부분 구현 | 이름·출발 지역·6성향·게스트, 여권에 표시 A·C | 아바타/선택 대명사, 계정 연결 시점 → 입력 생략/이전 저장 복원과 보상 차별 없는 진행 |
| SCR-03 Departure · 첫 약속 | 부분 구현 | 기간 1~3박과 창가 사진/일기 A·C | 장기 일정 및 실제 체류 콘텐츠 결합 → 선택한 박수만큼 숙박·출발·종료가 일치 |
| SCR-04 Story Player · 대화·선택 | 완료 및 검증됨 | 정상 모바일 장면, 한국어/영어, 비용·자막·스킵·재생 A·C·F | 첫날 기준. 다음 장면에도 영상 실패 시 선택과 다음 저장까지 같은 테스트 유지 |
| SCR-05 Map/City · 갈 곳 찾기 | 부분 구현 | 방문지 문자열 목록 A; 일정 경로는 장면에서 선택 B | 미방문 장소·갈 수 있는 길/시간/의뢰 표시 → 제안한 경로를 게임 안에서 실행, 실제 행선지 기록 |
| SCR-06 Day Planner · 오늘의 여유 | 부분 구현 | 인천에서 출발 시간·카페·다음 장소를 계획하고 재편집 B·D | 다음날 편집과 오후 자유 슬롯 → 생소한 지명 없이 추천을 따라가거나 직접 고치고 두 경로로 완주 |
| SCR-07 Wallet · 지출 판단 | 부분 구현 | HUD 잔액·이동 영수증 A·E, 서버 원장은 있음 | 게스트가 항목·사유·잔액을 다시 볼 화면 → 교통/숙소/사진의 명세 합계와 서버 원장 일치 |
| SCR-08 Quest · 다음 목표 | 부분 구현 | 여권 완료/미완료, 사진 단서·보상 A·C | 수락·진행·완료·수령 구분 → 초심자가 오후 의뢰와 다음 보상을 보고, 중복 지급 없이 완료 |
| SCR-09 Passport · 여행 정체성 | 부분 구현 | 이름·여행일·레벨·친밀도·기념품 A·C | 계정/도시 간 누적 스탬프 → 서로 다른 두 여행을 복원해 각각의 출처와 소유를 확인 |
| SCR-10 Album · 기록·유입 | 부분 구현 | 접은 인화물·사진·회차 일기·여행 수첩 A·C·D | 선택한 컷으로 비공개 미리보기/선택 공유 → 취소·다운로드·공유 유입을 분리해 재현 |
| SCR-11 Accommodation · 머물 곳 | 부분 구현 | 3종 객실/무료 쉼터, 체크인·짐·객실별 컷 A·C·F | 연장·체크아웃·잔여박 → 예약과 실제 숙박일 비교, 중복 입력에도 한 번 청구 |
| SCR-12 NPC · 재회의 이유 | 부분 구현 | 지우·유나 등 대화/회상·관계 수치 A·B·C | 관계 임계값 후속 의뢰 → 합류 뒤 직전 선택과 누적 관계가 각각 다른 대사/행동을 연다 |
| SCR-13 Creator · 활동 성장 | 미구현 | 촬영 점수·사진 보상만 C, 크리에이터 작업 화면 없음 | 게시물 초안·평가·가상 조회·의뢰 목록 → 성장으로 새 의뢰 해금, 조작·재시도 수익 중복 차단 |
| SCR-14 Mini-game · 손으로 달성 | 부분 구현 | 2개 다이얼·실패 피드백·재도전/무료 건너뛰기 C·F; 음식은 선택 | 시장 주문/조합에 실제 판정 추가 → 성공·실패·접근성 대체 모두 다음 스토리로 진행 |
| SCR-15 Shop · 더 깊은 경험 | 부분 구현 | 선택지에 붙는 모의 특별편과 무료 계속 A·E | 준비된 경험의 실제 분량·가격·미리보기 → 무료 회차를 마친 사람이 선택 여부를 스스로 결정 |
| SCR-16 Checkout · 소유·복원 | 의도적으로 보류 | 개발용 권한 grant 및 복원 E. 실제 주문·가격·환불 UI 없음 | 계약·권리 승인 후 sandbox 주문→복구/환불까지 검증, 상품가와 가상 원화 분리 |
| SCR-17 Real Korea · 실제 방문 | 의도적으로 보류 | 공식 출처는 기획 문서에 있음 B, 게임 내 상품 연결 없음 | 편집 검수된 정보 카드와 신청형 제휴 → 만료/동의/취소·외부 판매자 표기 확인 |
| SCR-18 Room/Long Stay · 생활 | 의도적으로 보류 | 첫날 체크인 자산 F, 방 꾸미기·장기 생활 없음 | 장기 체류 승인 뒤 장식 배치와 기간 저장 → 별개 회차 간 간섭 없이 복원 |
| SCR-19 Settings · 편안한 재생 | 부분 구현 | 음소거·음량·자막·언어·시스템 모션 설정·절약 모드 A·F | 개인정보 설정, 실제 기기·200% 확대·스크린리더 검증 → 화면과 선택 유지 |
| SCR-20 Admin · 안전한 게시 | 부분 구현 | 작성 JSON·검증·불변 로컬 게시 G; 운영 UI 없음 | 작성·검토·게시 역할과 변경 diff/롤백 → 승인하지 않은 버전 차단, 과거 저장 재검증 |

화면 증거 A는 HTML (내부 근거 `public/index.html`)·장면과 패널 (내부 근거 `public/client.js`), B는 일정 데이터 (내부 근거 `content/seoul-itinerary.json`)·동선의 출처 (내부 근거 `docs/design/seoul-first-itinerary.md`), C는 서울 노드 (내부 근거 `content/seoul.json`)·게임 규칙 시험 (내부 근거 `tests/game.test.js`)이다. D는 수첩 화면 (내부 근거 `public/trip-book.js`)·별도 일정 모바일 시험 (내부 근거 `tests/itinerary-browser.test.js`), E는 저장·원장 (내부 근거 `src/store.js`)·API (내부 근거 `src/server.js`), F는 재생기 (내부 근거 `public/scene-player.js`)·브라우저 시험 (내부 근거 `tests/browser.test.js`), G는 검증·게시 (내부 근거 `src/content.js`)다.

기본 화면 **Journey**는 진행 중인 노드·다음 목표·무료 선택을 한 손으로 제공한다. **Map**은 초보자에게 지금 가능한 두 곳과 예상 비용·시간을 먼저, 상세 편집은 기존 수첩에서 제공하는 설계가 적합하다. **Passport**는 어느 날 어떤 선택으로 얻었는지 돌려보는 기존 패널을 확장한다. **Life**는 관계 의뢰·창작 활동을 실제로 수락할 수 있을 때 연결한다. **Shop**은 첫 무료 엔딩에서 준비된 별도 에피소드 미리보기로 연결한다. 다음 구현에서 모든 진입점은 동일한 서버 상태·버전·권한을 읽고 현재 장면으로 복귀한다. 출시 전 사용자가 누를 수 있는 메뉴에는 작동하는 목적지가 있어야 한다.

## 2. 아홉 모듈의 책임과 의존성

| 모듈 | 1.6.0의 실제 경계와 검증 | 다음 책임과 호출 규칙 |
|---|---|---|
| Game Engine | engine.newJourney/choose/view가 순수 상태 전이, store가 트랜잭션 소유. 지갑·체력·엔딩 재현 | 버전 고정된 팩과 현재 journey만 입력. 웹은 행동을 요청하고 서버 결과를 그린다 |
| Story Engine | content.validate와 engine이 선택 목적지·기본 조건·flag 대사·효과 검증. 레벨/관계 일반 조건 부재 | 허용된 조건 목록에 의뢰 해금 추가, 무료 탈출·상태별 도달성을 출판 전 시험 |
| Travel Engine | itinerary와 서울 JSON이 시간·예상 운임·짐·약속·합류 처리. 기존 일반 교통은 노드 효과 | 출발/도착·교통 ID와 비용 견적/확정을 하나의 규칙에서 산출. 일정별 지역 전용 규칙은 팩에 보관 |
| Economy Engine | engine이 지갑/체력·수익 제한, store가 원장과 지급 일괄 저장 | 게임머니 단위 정수 유지, 지급 사유와 grant 키를 저장. 돈이 부족해도 무료로 완주 |
| Quest Engine | photography가 촬영과 단서, itinerary가 약속, engine이 completed/once 처리 | 수락/진행/평가/지급 단위를 데이터화. XP·친밀도 입력, 지급은 Economy·Inventory와 동일 DB 트랜잭션 |
| Inventory Engine | engine이 journey.album에 고유 아이템·날짜·노드·도시·촬영값 저장 | 여행 기록과 계정 소유 분리, 같은 grant가 양쪽에 두 번 반영되지 않도록 유일 제약 |
| Payment / Entitlement | server가 현재 게스트/접근권한, store가 여행 수첩 단위 모의 영구 권한 관리 | 승인 뒤 주문 이벤트가 권한 발급·취소, 웹 반환 URL은 지급 근거로 사용하지 않음. 게임머니 원장 분리 |
| Content Repository | contentRegistry가 검증된 JSON을 버전 고정·캐싱, 전역 current 하나 | 도시별 live version과 카탈로그 필요. 기존 journey는 도시별 게시 순서와 무관하게 고정 버전 복원 |
| Media Repository | manifest·소스 레지스트리, server가 파일 권한, scene-player가 폴백 처리. GCP 개발용 보관 어댑터 있음 | 비공개 원판·공개 무료 변형·보호 유료 변형 분리, 해시·권리·승인 범위·삭제/버전 정책에 따라 배포 |

코드 경계는 실제 파일에서 확인할 수 있다. 게임·스토리 (내부 근거 `src/engine.js`) · 이동 (내부 근거 `src/itinerary.js`) · 촬영 의뢰 (내부 근거 `src/photography.js`) · 거래·저장 (내부 근거 `src/store.js`) · API (내부 근거 `src/server.js`) · 콘텐츠 저장소 (내부 근거 `src/content.js`) · 미디어 목록 (내부 근거 `content/media.json`) · 개발용 보관 어댑터 (내부 근거 `scripts/gcp-media.js`)

## 3. 현재 DB와 T-02 대조

검사한 **로컬 데모 DB**의 SQLite STRICT 테이블 6개는 journeys, receipts, wallet_ledger, entitlements, travel_books, travel_slots다. journey 소유 키는 쿠키에서 얻은 게스트 식별자 또는 내부 회차 ID다. 게임 저장과 별도로 관찰 도구가 field_sessions를 쓴다. 현재 PRAGMA foreign_keys, WAL, busy_timeout과 BEGIN IMMEDIATE를 사용한다. 수행되는 DDL과 저장 (내부 근거 `src/store.js`) · 관찰 도구 (내부 근거 `scripts/playtest.js`) · 저장·격리·동시성 시험 (내부 근거 `tests/trip-book.test.js`)

| PRD의 실제 모델명 | 상태 | 저장 매체·현재 증거 | 부족한 것과 완료 판정 |
|---|---|---|---|
| users | 미구현 | server 게스트 cookie 및 owner 해시 | 사용자 ID·언어·동의·생성시각, 게스트 연결·삭제와 소유권 테스트 |
| player_profiles | 부분 구현 | journeys.state.profile 이름/출발/성향 | 계정 프로필·아바타와 여행 스냅샷 구분, 회차별 선택 보존 |
| journeys | 부분 구현 | owner PK, JSON에 version/node/day/minutes/revision; 여행 수첩에 회차 링크 | user/도시/모드/seed 및 FK·조회 인덱스, 두 계정·두 도시에 저장 복원 |
| journey_stats | 부분 구현 | 상태 JSON에 XP/체력/행복/사진/한국어 | 요리·명성·팔로워, 유효범위와 성장 해금 검증 |
| wallets | 부분 구현 | state.wallet, 정수 비용 규칙·원장 nonnegative | 독립 통화와 잔액 제약, 경합 후 원장합=잔액 |
| wallet_transactions | 부분 구현 | wallet_ledger(owner,revision,delta,balance) | 사유·지급 ID·UTC, 잔액보존과 중복/롤백에 연결 |
| cities / locations | 부분 구현 | 도시/장소 로컬 팩·영한 문자열, 도시 fixture 시험 | 카탈로그·검수된 지리/출처 FK·발행 상태; 도시별 활성본 두 개 동시 조회 |
| travel_routes | 부분 구현 | 서울 교통 choice와 itinerary 경로·운임·소요시간 | 범용 경로 ID와 조건·사건 풀. 도시 경계를 넘는 한 경로 견적/정산 일치 |
| accommodations / stays | 부분 구현 | 숙소 선택 효과·여행의 stay/nights 및 일정 예약 | 객실·예약/체크아웃 일자·상태. 기간 변경·중복 청구 시험 |
| npcs / npc_relationships | 부분 구현 | 팩 사전/대사·journey.affinity/flags | 버전 고정 NPC 기준자료와 관계 해금, 두 회차의 관계가 서로 독립 |
| stories / story_nodes / choices | 부분 구현 | 팩 그래프·조건 일부, 불변 node/choice 연결 AC-05 | 일반화된 해금 조건·독립 authoring 모델, 옛 버전 실행과 조건 경계 시험 |
| quests / player_quests | 부분 구현 | 팩 quests 및 completed/once, 사진 의뢰 단서 | 목표·진행·반복 주기·수령 시각/ID. 경쟁 수령에도 단 한 번 지급 |
| items / player_inventory | 부분 구현 | 팩 items와 여행 수집물 목록 | 장비·수량·소유 범위·지급 출처, 인벤토리 재접속 동일 |
| collectibles / player_collectibles | 부분 구현 | album에 여행별 고유 아이템/도시/노드, 일부 촬영 메타데이터 | 계정 고유 수집과 획득한 각 여행 연결. 두 회차 및 계정 병합 뒤 출처 유지 |
| travel_logs / journal_entries | 부분 구현 | receipts·album·여행 수첩 lines 및 선택 기억 | UTC·game day·편집 가능한 기록·보유 정책; 회차별 기록 재구성/삭제 동작 |
| media_assets | 부분 구현 | 파일 경로·변형·권리 레지스트리·릴리스 해시 | 모든 배포본에 권리 용도/상태/승인자/가시성·버전 FK, 미승인 상업 게시 거부 |
| products | 부분 구현 | 팩에 모의 SKU 표시 이름 | 현금 가격 minor unit·통화·공급/만료 정책. 게임머니와 혼동 없는 가격 검증 |
| orders / payment_events | 의도적으로 보류 | 엔드포인트·테이블 없음 | 승인 뒤 sandbox 주문·이벤트 유일성·환불/복원, 이중 webhook 지급·환불 없음 |
| entitlements | 부분 구현 | SQLite (owner,product) PK, 수첩 회차에 권한 공유 | 계정·원주문·상태·만료·철회. 재접속·환불 뒤 무료 진행 및 유료 차단 |
| action_requests | 부분 구현 | receipts(owner,request) PK, payload 원문 비교와 저장된 response 재전송 | Postgres 이식 시 동일 내용 재시도/다른 내용 충돌·만료 정책, 반환 바이트·보상 동일 |
| content_versions / content_sources | 부분 구현 | 불변 팩 파일/current, 일부 출처·라이선스·편집 정보 | 게시 시각/상태/승인·만료·롤백, 옛 저장의 출처와 판본 재현 |
| affiliate_links / affiliate_clicks | 의도적으로 보류 | 제휴 추적 저장 없음 | 승인 파트너·allowlist·동의/만료, 거부된 링크와 취소 전환 집계 분리 |
| render_jobs | 미구현 | 녹화 제작 CLI 존재, 플레이어별 렌더 큐 없음 | 입력 스냅샷·소유권·상태·비용·재시도/삭제, 취소/이중 제출 검증 |
| analytics_events / audit_logs | 부분 구현 | field_sessions 연구 레코드, Git 게시 이력·수동 QA | 서비스 이벤트·관리자 감사 서로 분리, 동의·유일 키·UTC·검수자·버전을 가진 집계/필터 |

### 전환 순서와 판단 근거

1. 현재 장점은 키 없이 즉시 로컬 실행하고, 같은 시드 상태로 규칙·미디어·재시도를 재현하는 데 있다. Node 서버와 브라우저가 함께 배포되며 읽을 코드가 적다. 반면 파일 DB는 여러 Cloud Run 인스턴스의 동시 저장에 쓸 수 없다. node --check와 콘텐츠 검증은 정적 타입 검사 범위를 제공하지 않는다. [설계 결정](DECISIONS.md) · 현재 명령 (내부 근거 `package.json`)
2. 저장 변경 전 현재와 예전 서울 판본, 부산 샘플, 계정 연결 전 게스트·회차 두 개의 기대값을 고정한다. 저장 경계에서 동일 테스트를 SQLite와 격리된 PostgreSQL에 실행한다. users / profiles, journeys / wallets, wallet_transactions / action_requests, player_collectibles / entitlements를 분리하고 유일 키와 FK를 건다. 먼저 재시도·경합·원장합·구버전 복원을 일치시킨다. 기술 선택은 여기서 실제 동작 차이로 판단한다.
3. 인증 연결 때 서버가 게스트 소유권을 증명하고, 계정 누적 수집·구매권한과 여행별 기록을 한 번만 합친다. 충돌·실패 시 원래 두 상태를 복구하고 다른 사람의 수첩을 열 수 없는지 시험한다. 결제 계약/배포와 분리된 로컬 단계다.
4. 그 뒤 승인된 개발/staging에서 Cloud Run→Cloud SQL 저장, 비공개 원판→검수한 Cloud Storage·CDN 변형, 동의한 이벤트→분석 저장소 순으로 연결한다. 지역·비용 한도·권리·스토리지 가시성·백업 복구·API 지연을 실제로 측정한 뒤 운영을 결정한다. 현재 GCP 개발 증거와 운영 전제는 별도 기록에 있다. GCP 개발 기록 (내부 근거 `docs/GCP_DEVELOPMENT.md`)

## 4. 두 번째 도시의 실행 증거

실제 부산의 운임·장소를 주장하지 않는 가상 부두 4노드, 2장소, 1명, 1의뢰, 1수집품이다. 기존 데모 삽화 2개를 재사용했다. 임시 폴더의 콘텐츠·DB를 사용하고, 일반 게임 HTTP·UI로 시작했다. 실행 시 원본 서울 팩·엔진·배포 미디어를 편집하지 않았다. fixture (내부 근거 `tests/fixtures/busan-sample.json`) · HTTP 및 재시작 테스트 (내부 근거 `tests/city-pack.test.js`) · 390×844 Edge 모바일 테스트 (내부 근거 `tests/browser.test.js`)

| 직접 확인한 경로 | 동작 |
|---|---|
| 무료 게스트 → 나룻배 → 솔에게 엽서 → 난간 → 종료 | 20,000→18,000→21,000 게임 원, 체력 80→76, XP 10, 친밀도 2, 종이배 1개. 같은 요청을 다시 보내도 동일 영수증. 난간에서 솔이 종이배를 흔듦 |
| 무료 게스트 → 난간 → 종료 | 20,000, 종이배 0개, 난간에 갈매기가 옴. 같은 노드 ID에서 두 이야기가 다르게 끝남 |
| 서울→부산→서울 순서로 임시 게시 / 서버 재시작 | 첫 서울 세션은 서울에, 중간 부산 세션은 부산의 아이템·대사에 복원됐다. 새 세션은 마지막에 게시한 서울로 시작했다 |
| 모바일 터치로 시작 → 부산 두 장면 → 새로고침 → 여권 → 엔딩 | 부산의 화면 제목과 엽서 선택을 확인했다. 여권의 종이배와 절차 종료까지 유지됐다 |

실행한 명령은 `node --test tests/city-pack.test.js` (HTTP 1/1), `node --test --test-name-pattern="another city" tests/browser.test.js` (Edge 1/1)다. 이 결과는 단순 로컬 도시의 분기·영한 데이터·보상·복원을 다룬다. 메인 표지는 HTML의 “INCHEON → SEOUL”과 탑승구 문구를 사용하며, 레지스트리는 전역 current 한 건이고 초기 발행은 서울 파일명을 고정한다. 여행자는 동시에 활성화된 여러 도시 중 시작점을 선택할 수 없다. 검증기는 GAME_KRW 및 영어/한국어 쌍, 최대 3박 선택·Day 2 전이 규칙을 갖고 있으며 일정 엔진에는 공항 표지판·약속·짐 등 서울 첫날 전제가 남아 있다. 다음 도시 출시 전 표지·카탈로그·도시 간 경로와 해당 팩의 게임·미디어·지리·권리를 개별 검증한다.
