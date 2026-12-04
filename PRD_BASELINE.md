# 최초 Master PRD 발췌

버전 관리 중인 원 기획에서 제품·성장, 장소 조사, 사운드·미디어 운영, UI, 수익·마케팅, KPI와 단계별 수용 기준(§1~4·6·8~11·13~16·18)을 발췌했다. 아래 수치와 프롬프트는 **원 기획의 목표**다. 전체 요구사항과 실행 결과는 [요구사항 추적표](TRACEABILITY.md), 기술 구조·DB는 [화면·데이터 감사](SCREEN_AND_DATA.md)에 있다.

## 1. 제품 비전과 차별점 (P-01)

태그라인: Every journey becomes your story. / Your ticket to a life in Korea.

사용자는 해외에서 한국을 여행하고 싶은 사람이다. 비행기 탑승을 시작으로 스스로 여행을 계획하고, 낯선 도시에서 친구를 만나고, 예상 밖 사건을 겪고, 사진을 찍고, 여행 경비를 벌고, 원한다면 여행을 연장한다. 여행을 마치면 자신의 선택을 담은 여권·사진·일기·하이라이트 영상이 남는다. 관광정보를 읽는 데 그치지 않고 실제 여행 같은 감정을 주는 것이 목표다.

### 핵심 가치
- 대리만족: 여행을 아직 못 가는 사람도 한국의 공간·소리·음식·사람을 느낀다.
- 자율성: 어디로 이동하고 얼마나 머물고 누구와 시간을 보낼지 선택한다.
- 서사: 도시를 방문하면 사건이 시작되고 인물이 도시를 넘어 다시 등장한다.
- 성장: 능력, 경험, 여행 자금, 친밀도, 추억이 누적된다.
- 소유: 여행의 결과가 개인 소장·공유 가능한 앨범과 영상이 된다.
- 현실 연결: 실제로 한국 여행을 원할 때 공식 관광정보나 제휴 체험으로 이동할 수 있다.

### 참고 방향 (복제 금지)
80 Days의 이동 전략·분기, Road 96의 여행 중 인연, Episode의 선택형 스토리·판매, 생활형 게임의 수집·성장, 여행 브이로그의 1인칭 몰입, 실제 관광 플랫폼의 예약 전환. 캐릭터, UI, 문구, 음악, 소스코드는 독자 창작한다.

### 고객군/가설
| 고객 | 원하는 감정 | 검증할 구매 이유 |
|---|---|---|
| 한국 여행 희망자 | 지금 한국에 있는 느낌 | 도시 이야기·여행 기록 |
| 한류/드라마 팬 | 내가 주인공인 이야기 | NPC 특별 에피소드 |
| 음식/문화 팬 | 처음 먹고 배우는 즐거움 | 체험·수집 확장 |
| 힐링 게임 팬 | 편안한 탈출과 나만의 공간 | 계절·숙소·꾸미기 |
| 스토리 RPG 팬 | 결과와 성장의 발견 | 확장팩·다회차 |
| 실제 여행 예정자 | 방문 준비와 기대 | 제휴 체험·정보 |

초기 광고는 영어권 미국·영국 및 영어 사용자가 많은 필리핀 등 소수 시장을 가설로 선정하고 국가별 설치/시작/결제 데이터를 비교한다. 관광객 수는 게임 구매 의향을 보장하지 않는다. 경쟁·수요 증거는 docs/RESEARCH.md에 URL, 날짜, 국가, 표본, 해석 한계를 기록한다.

## 2. 범위와 우선순위

| 단계 | 완료 범위 | 금지/제외 |
|---|---|---|
| Phase 0 | 저장소 조사, 설계, 스키마, 콘텐츠/미디어 계약, 테스트 환경 | 실제 결제·클라우드 지출 |
| Phase 1 vertical slice | 출국→인천→서울 첫날→다음날 재개, 20~35 노드, 3개 의미 있는 분기, 1개 미니게임, 무료 엔딩, mock 상품 | 도시 전역, 실제 결제, 멀티플레이 |
| Phase 2 서울 베타 | 서울 8~10 장소, 80~120 장면, NPC 5명, 20~30 퀘스트, 1~3박, 45~90분 첫 회차, 2개 유료 후보 에피소드 | 완전한 3D, 실시간 영상 생성 |
| Phase 3 유료 출시 | 글로벌 결제 계약, 권한·환불, 품질 승인 자산, 분석, 공유, 약관, 제한 베타 | 검증되지 않은 광고 대량 집행 |
| Phase 4 도시 확장 | 부산 먼저, 도시 이동, 제주/경주/전주/강릉 순서 검증 | 수요 무관한 전 도시 동시 개발 |
| Phase 5 생활·글로벌 | 장기 체류, 공간 꾸미기, 커뮤니티, 추가 언어·국가 | 무제한 AI 대화, 현금화 |

P0 = Phase 1~3 필수, P1 = 베타 이후 검증 우선, P2 = 장기 후보. 모든 수량은 목표이며 품질이 낮으면 범위를 줄인다. 웹 우선은 개발·배포 속도 가설이며 네이티브/Steam 버전은 구매 수요가 확인될 때 별도 검토.

## 3. 핵심 게임 루프와 감정 곡선 (G-01)

시작 → 계획(도시/숙박/일정) → 이동(시네마틱/사건) → 장소 탐험 → 선택/미니게임 → 비용·시간·관계 변화 → 퀘스트/수집 보상 → 일기/여행 앨범 → 휴식 → 다음날/다른 도시/귀국.

짧은 접속 5~15분, 첫 회차 45~90분 가설. 한 장소는 2~5분 기본 체험과 선택적인 심화 스토리 5~10분. 매 접속 시작 시 마지막 장면/다음 목표를 짧게 보여준다. 시간 압박 없이 일시 정지 가능.

첫 60초에는 가입 폼보다 비행기 창밖, 한국 도착에 대한 짧은 선택, 음향을 제시한다. 3분 내 첫 의미 있는 선택, 8~12분 내 첫 도시 경험·보상, 첫날 종료 시 NPC의 후속 메시지와 다음 일정 선택을 제공한다. 자동으로 하루를 끝내지 말고 사용자가 결정한다. 무료 엔딩이 완결되어야 한다.

### 모드
- Story Journey: 메인 사건과 관계 중심.
- Free Explore: 일정을 자유롭게 구성하고 수집·미니게임.
- Relaxed: 시간/체력 제약 완화, 동일한 기본 서사 접근.
- New Journey+: 이전 수집품의 계정 보존 여부를 선택하고 새로운 여행 세이브로 다른 결과 탐색. 유료 권한은 계정에 귀속.

## 4. 여행 시뮬레이션과 상태 모델 (G-02~G-09)

### G-02 프로필·출발
이름, 대명사(선택), 아바타(프리셋), 출발 지역, 여행 목적, 기간(1/2/3/7/14/30박), 여행 성향(Explorer/Foodie/Creator/Dreamer/Connector/Culturalist) 선택. 기본 서울 진입이지만 장기적으로 부산/제주 공항 및 도시 직접 도착을 데이터로 지원. 게스트는 익명 세션으로 시작, 계정 연결은 저장/구매 전에 안내. 성향은 시작 보너스일 뿐 이후 자유 성장.

### G-03 시간/날씨/일정
게임 시계는 분 단위 정수, 오전/오후/저녁/심야 슬롯. 모든 행동은 예상 소요 시간과 비용을 확인 가능. 숙소 취침 시 다음날로 진행, 실제 시간을 기다릴 필요 없음. 기상/계절은 시나리오 seed 기반으로 재현 가능하게 선택. 비·눈에 따른 대체 이벤트 제공. 고정 시간 퀘스트를 놓치면 대체 경로/다음날 기회. 외부 실시간 날씨와 혼동하지 않도록 게임 날짜 명시.

### G-04 여행 지도/경로
도시→지역→장소 계층, 방문/미방문, 접근 가능, 소요시간, 비용, 퀘스트 표시. 출발지/도착지 route ID로 교통수단 선택. 인천공항→서울: 철도/버스/택시; 서울→부산: KTX/버스/가능한 항공 경로; 부산→제주: 항공 등 실제 이동 가능성을 확인한 후 게임 데이터 작성. 게임 비용은 실제 요금과 별개. 향후 실제 여행 정보는 공식 링크와 확인 날짜 제공. 이동 애니메이션은 5~15초, 다시 보기/건너뛰기 가능. KTX는 창밖·안내방송, 버스는 휴게소, 렌터카는 해안도로, 지하철은 노선/환승, 여객선은 파도/항구. 첫 이동 이후 반복 연출을 짧게 줄이고 무작위 만남·시간대·동행에 따라 변화.

### G-05 숙소
게스트하우스(저렴, 만남), 호텔(휴식, 조망), 한옥(문화·다도), 감성 독채(장기 생활). 가격 예시 25k/180k/80k/120k 게임 원. 숙박 기간을 선택하고 연장/체크아웃, 예약 일수와 게임 날짜를 검증. 무료 휴식 경로 존재. 비싼 숙소가 모든 이벤트에서 우월하지 않게 설계. 추후 개인 방과 장식, 장기 체류 확장.

### G-06 스탯/성장
| 상태 | 범위/초기값 | 영향 |
|---|---|---|
| wallet | 정수 KRW 500000 | 교통/식사/숙박/게임 아이템 |
| energy | 0~100, 100 | 행동 선택, 휴식 |
| happiness | 0~100, 65 | 일기·감성 이벤트, 실패 페널티 최소화 |
| xp / level | 0 / 1 | 능력·장소·의뢰 해금 |
| korean/photo/cooking | 0~100, 0 | 대화·사진·요리 선택지 |
| fame/followers | 0 이상 | 가상 크리에이터 의뢰 |
| npc_affinity | NPC별 0~100 | 관계·동행 스토리 |
| flags/collectibles | 집합 | 사건·수집·엔딩 |

레벨 예시 임계값 0/100/250/450/700 누적 XP, 밸런스 데이터로 수정. 스탯 변화는 clamp, 돈은 정수이며 마이너스 금지. 이름·성향에 따른 혜택을 과도하게 유료화하지 않는다. 실패에도 새로운 경험/대체 선택을 주고 진행 불능 상태 방지.

### G-07 퀘스트와 보상
메인/서브/일상/관계/수집. 상태 locked→available→active→completed→claimed, abandoned는 재수락 정책 명시. 목표는 장소 방문, 대화, 사진, 아이템, 선택 플래그, 미니게임 성공. 보상은 XP·게임머니·스탬프·사진·레시피·스토리 해금. 일회성/반복성/일일 한도 분리. 완료와 지급의 트랜잭션 및 유일 키 필수.

### G-08 경제활동과 미니게임
| 활동 | 입력/판정 | 예시 수입(가상 원) |
|---|---|---:|
| 사진 촬영 | 프레이밍, 초점, 타이밍; 접근성 대체 | 10000~50000 |
| 음식 주문 | 메뉴/한국어 표현 매칭 | XP/수집 |
| 요리/카페 | 재료·순서·타이밍 | 15000~40000 |
| 편의점 | 음식 조합 퍼즐 | 레시피/저가 회복 |
| 영상 편집 | 기존 컷 배열·테마 | 20000~80000 |
| 한국어/길찾기 | 간판·노선 읽기 | XP/이동 혜택 |
| 버스킹 | 리듬 입력, 무음 대체 | 10000~50000 |
| 가상 브랜드 협찬 | 명성·퀘스트 조건 | 50000~200000 |

모든 경제활동은 가상이며 실제 외국인 취업/비자 정보를 의미하지 않는다. 서버는 정답/세션/시간/중복을 검증하되 클라이언트 플레이 결과를 무조건 신뢰하지 않는다. 초기 데모는 사진 1개, 베타는 음식 주문/편의점 추가. 가상 SNS는 실제 플랫폼이 아니며 개인 정보를 게시하지 않는다. 장소+구도+날씨+수집 조합으로 크리에이터 XP와 가상 조회수 증가. 신규 의뢰는 스킬과 명성으로 해금. 활동 반복만으로 무한 재화를 벌 수 없도록 일일 한도, diminishing returns, 비용 싱크(숙박/교통/식사)를 설정. 초기 1~3일 무료 플레이 시뮬레이션을 자동 테스트로 실행하고 돈/체력 고갈에도 무료 회복·의뢰로 진행 가능해야 한다.

### G-09 수집/앨범/엔딩
도시 스탬프, 음식 도감, 계절별 사진, NPC 편지, 음악/기념품, 일기. 계정 collection과 여행 save를 분리한다. 사진에는 실제 플레이 선택, 날짜, 도시, 장면 ID를 기록. 엔딩은 Explorer, Foodie, Creator, Friendship, Healing, Hidden Story 등 여러 경로; romance는 선택 동의에 기반한 선택적 성인 NPC 분기이며 기본 우정 경로도 완결. 모든 엔딩 보상을 구매로만 해금하지 않는다. 다음 도시 예고, 여행 이어가기, 귀국/회차 종료를 제공.

## 6. 콘텐츠 조사·사실 검수·운영 CMS (C-01~C-05)

### C-01 조사 프로세스
공식 관광청/지자체/관광지 사이트 → TourAPI → 허용된 공개 트렌드 조사 → 실제 여행 동선 확인 → 가상 퀘스트 재구성. VISITKOREA, 한국관광 데이터랩, Visit Seoul, Visit Busan, Visit Jeju를 기본 출처로 한다. 블로그·Instagram·TikTok·YouTube·Reddit에서 공개적으로 검색 가능한 콘텐츠를 참고해 장소별 반복 경험, 외국인 어려움, 추천 시간대, 인기 음식, 촬영 구도를 정리한다. 플랫폼 약관 및 접근 제한을 준수하고 대량 스크래핑, 원문/사진/음원 무단 복제, 개인 식별정보 수집을 금지한다. 현재 문서의 지역 리스트는 후보이며 SNS 전수조사 결과가 아니다.

도시별 리서치 최소 목표: 공식 출처 5개 이상, 장소별 공식 확인 1개 이상, 독립적인 여행 후기 2~3개(접근 가능한 범위), 언어권별 관심사/질문 10개, 활동 아이디어 20개. 출처가 없으면 사실로 등록하지 않는다. 출처별 source_url, fetched_at, license, permitted_use, summary, reviewer, expires_at, status 기록. 실제 장소는 stable external ID와 내부 fictional instance를 분리한다.

### C-02 데이터 가져오기
TourAPI 영문 EngService2와 국문 서비스의 실제 명세 확인 후 지역/분류/장소/이미지/행사 동기화. 운영 키는 서버 Secret Manager. 호출 한도와 캐싱, 재시도, 원본 데이터 및 변경 내역 저장. 대량 API 데이터를 곧바로 게임에 공개하지 않는다. 편집자가 큐에서 선택/요약/검수. 공공누리 1유형·3유형 및 개별 제한 기록. 변경금지 이미지의 생성 참조·가공은 권리자 허락 없이 금지. 링크/이용시간은 별도 갱신하며 게임 상태에 영향 주지 않음.

### C-03 CMS
역할 author, reviewer, publisher, admin 분리. 도시/장소/경로/NPC/노드/선택/퀘스트/상품/자산/현지화/출처 관리. draft→review→approved→published→archived; 리뷰 없이 게시 금지. 그래프 뷰어에서 미연결 노드·순환·무료 엔딩 경로·유료 권한 검사, 노드별 게임 상태 미리보기. JSON import/export, batch upload, 검색, 자산 preview, 변경 diff, 예약 게시, 롤백. 버전 불변 스냅샷, 진행 중 save는 동일 버전 유지, 마이그레이션 정책. 모든 관리 변경 audit log. 초기에는 Git 기반 콘텐츠와 검증 CLI로 시작하고 Phase 2에 CMS 구축.

### C-04 도시 확장 팩 계약
city.json, locations.json, routes.json, accommodations.json, npcs.json, story_graph.json, quests.json, items.json, economy.json, products.json, asset_manifest.json, locales/{en,ko}.json, sources.json, tests.json을 표준으로 한다. 신규 도시 팩 import 시 기존 도시와 호환, 언어/자산/권한/가격/보상/참조 무결성 검사 후 발행. 콘텐츠 ID는 `kr.seoul.gwangjang.node.001` 같이 안정적이며 출시 후 재사용 금지. `schemaVersion`, `contentVersion`, `minEngineVersion` 명시. 신규 도시 추가 시 엔진 변경이 필요한 이유를 기록하고 일반화 가능하면 공통 모듈로만 추가.

### C-05 출시 후 콘텐츠 일정
매주 짧은 무료 사건/수집 후보, 매월 1~2개 특별 에피소드 후보, 분기별 도시/계절 이벤트 후보. 이는 생산 능력 및 수익 확인 후 확정한다. 유저 투표·완주율·요청·결제·제작비로 백로그 순위를 계산. 신규 팩 우선순위 점수 = 수요 30% + 재방문/결제 잠재력 30% + 콘텐츠 차별성 20% + 제작/라이선스 용이성 20%. 이전 도시 재방문 사건과 NPC 교차 등장 포함.

## 8. 사운드 디자인과 음성 연출 (A-01~A-04)

### A-01 오디오가 여행감을 만든다
BGM / ambient / SFX / dialogue 4개 버스와 master volume. BGM은 도시 감정, ambient는 공간의 사실성, SFX는 실제 행동, dialogue는 관계를 표현. 음성 중 BGM/ambient 6~12dB ducking 후보, 장면 전환 0.3~1초 fade/crossfade. 소리는 갑자기 크게 튀지 않게 normalize. 웹은 사용자 첫 입력 후 audio context resume, 기본 음소거/재생 선택, 자막 항상 가능. 앱 background/visibility change 시 pause 또는 감쇠, 복귀 시 복원. 헤드폰/스피커/저사양 모바일 테스트.

| 공간 | 배경음 | 환경음/효과 |
|---|---|---|
| 공항·비행기 | 기대감 있는 미니멀 피아노/ambient | 캐리어 바퀴, 안내, 엔진, 안전벨트 |
| 서울 지하철/도시 | 잔잔한 K-indie 느낌 오리지널 instrumental | 열차, 발걸음, 교통, 신호음 |
| 광장시장 | 따뜻한 어쿠스틱 | 철판, 군중, 접시, 주문 |
| 한옥/경복궁 | 가야금/피아노 등 오리지널 조합 | 바람, 목재, 발걸음, 새 |
| 홍대 | 오리지널 인디/리듬 | 버스킹, 박수, 거리 |
| 한강 | 감성 피아노/기타 | 강바람, 자전거, 물소리 |
| 부산/제주 | 재즈·기타 / 앰비언트 피아노 | 파도, 갈매기, 바람, 항구 |

실제 공항/지하철 안내 멜로디나 유명 OST를 무단 복제하지 않는다. 실제 기관/항공사 사칭 없이 가상의 안내 대사와 오리지널 징글 제작. 실제 현장 녹음은 사적인 대화/개인정보/공연 음악이 들어가지 않도록 검수.

### A-02 캐릭터 음성
NPC마다 허가된 voice ID, 언어, 발음 사전, 나이대(성인), 말투, 감정 지시, 속도 범위, sample line을 등록. 동일 NPC의 감정 변화를 목소리 교체가 아닌 delivery로 표현. 한국어 원어민 검수, 영어 자막 번역. 주요 대사 전체 더빙 목표, 일반 선택지는 텍스트/짧은 반응음. 중요 장면은 여러 테이크 중 선택하고 숨소리·말끝·감정 과장을 점검. 실제 배우/연예인 음성 복제 금지; 직접 녹음한 배우는 계약/동의/사용범위 보관.

예시 TTS 대사: `지우: 한국은 처음이에요? ... 그럼, 오늘은 제가 좋아하는 골목을 보여드릴게요.` 감정 지시: warm, slightly shy, natural Korean conversational pacing, short pause after first question, avoid announcer tone. 실제 provider의 감정 태그 문법은 공식 문서 확인 후 adapter에 정의.

### A-03 음악·효과음 프롬프트
- 서울 비 오는 골목 OST: `Original instrumental, intimate warm felt piano and soft acoustic guitar, 72 BPM, restrained emotion, no vocals, seamless 60-second loop, clear space for spoken dialogue, no imitation of existing songs or artists.`
- 여행 출발 테마: `Original cinematic instrumental, soft piano motif gradually joined by strings, feeling of anticipation and freedom, no lyrics, 25-second arc with gentle ending suitable for game transition.`
- 시장 SFX: `Realistic close perspective of a pancake sizzling on a hot griddle, steady subtle oil crackle, 6 seconds, isolated sound, no music, no intelligible voices, clean fade.`
- 한강 ambient: `Gentle evening river wind, distant bicycle wheel and city murmur, no intelligible speech, consistent loopable 25-second field recording style, no music.`

### A-04 제작/품질 규격
WAV PCM 48kHz 24-bit 마스터, mono dialogue/SFX 적합, stereo BGM/ambient. 웹용 AAC/Opus 등 브라우저 호환 출력. 음성 기준 -16 LUFS 근처, 영상/음악 믹스 -16~-18 LUFS 후보, true peak -1 dBTP 이하 목표; 최종 실제 청취 기준으로 조절(게임 오디오에 절대 표준인 것은 아님). loop boundary 클릭/무음 없음, crossfade 테스트. 소리만 켜도 공간을 상상할 수 있는지 테스트. 미디어 판매/공유에 사용되는 사운드는 게임/광고/사용자 영상 배포 권리 별도 체크. 단독 음악·샘플 다운로드 상품은 권리 확인 전 금지.

## 9. 미디어 성능·비용·자산 운영 (M-06)

| 매체 | 마스터 | 배포 목표 |
|---|---|---|
| 풍경/캐릭터 | 원본 최대 품질 PNG/JPEG | AVIF/WebP, 480/768/1080/1440px 변형, 일반 100~400KB 목표 |
| 영상 | 1080p 이상 가능 시 고품질 원본 | H.264 MP4 480p/720p/1080p, 필요시 HLS, poster/자막 VTT, 5~10초 1~4MB 목표 |
| 음성 | WAV | AAC/Opus, 48~96kbps 후보 |
| 음악/환경 | WAV/stems | 96~160kbps 후보, loop metadata |
| 공유 | 1080x1920 및 1080x1350 마스터 | 압축 MP4/JPEG, 유저 선택 기반 |

모바일 360/390/430px와 데스크톱 16:9, 9:16 안전 영역 별도 구성. 과한 크롭 방지 focal point 메타데이터. 정지 이미지 위 parallax는 WebGL/CSS 선택적, reduced motion에서 끔. 긴 시네마틱 스킵 가능, 자막·텍스트 fallback. 초기 첫 플레이 critical image/poster 우선 로드, 다음 1~2 노드만 prefetch, 저속 네트워크/data saver에서는 영상 자동 다운로드 금지. 무료/유료 콘텐츠 CDN 분리 또는 짧은 만료 signed URL/쿠키로 보호; 클라이언트에서 유료 그래프/자산 전체를 선다운로드 금지. 완전한 DRM을 약속하지 않는다.

Phase 1 데모: 승인된 이미지 25~40, 영상 5~8, 음성 25~40줄, BGM 3~5, 환경/SFX 12~20. 서울 베타 목표: 이미지 100~150, 영상 15~25, BGM/환경/SFX 30~50, 주요 대사 100~250줄. 전체 실제 제작량은 스토리 승인 후 확정. 30노드라고 30개 영상을 생성하지 않는다.

### 제작비 가설 (USD, 세금/인건비 별도)
- 월 구독 조합 A: 이미지 $30 + 영상 $35 + 음악 $10 + 음성 $20~50 가정 = $95~125/월. 해당 음성 가격은 예산 배정이지 공식 요금 인용이 아님. 필요한 크레딧·계약 범위 먼저 확인.
- API 조합 B: 20개 x 6초 영상 x 평균 3회 시도 x $0.20/초 가정 = $72. 고품질 모델 $0.40 가정이면 $144. 이미지 120개 x 3회 x $0.08 가정 = $28.80. 검수·편집·음향·재생성 예산 별도. 이는 단가 비교용 산식이지 확정 견적 아님.
- Phase 1 미디어 현금 지출 상한 $150~300 제안, 서울 베타 누적 $300~1000 제안. 상한 초과 전 승인. 실패율과 승인 자산당 비용이 높으면 비디오보다 사진+환경음을 강화. 작업시간도 기록해 실질 COGS 산정.
- 비용 ledger: provider, model, job_id, input_units, output_units, quoted_cost, actual_cost, retries, approval_id, asset_id, timestamp. 일/월 hard limit을 자체 job queue에 적용. 클라우드 budget alert는 자동 차단이 아님.

## 10. UX/UI 및 접근성 (U-01~U-04)

| 화면 | 요구사항 | 우선순위 |
|---|---|---|
| Landing | 10~20초 게임 실제 플레이 트레일러, Play Free CTA, 언어, 명확한 AI/게임 표시 | P0 |
| Character/Departure | 게스트, 여행 성향, 출발, 기간; 3~4 단계 이내 | P0 |
| Story Player | 이미지/영상, 대사, 자막, 2~4 선택, 비용, 진행, skip/replay | P0 |
| Map/City | 도시/지역/장소, 이동 가능, 시간, 퀘스트, 탐험 | P0 |
| Day Planner | 슬롯, 숙박, 체력, 일정 취소/변경 | P0 |
| Wallet/Quest | 자금 이력, 무료 회복, 목표/보상 | P0 |
| Passport/Album | 스탬프, 음식, 사진, 여행 일기, 공유 | P0 |
| Accommodation | 예약 박수, 체크아웃/휴식, NPC | P0 |
| NPC/Creator | 친밀도, 가상 SNS, 의뢰, 성장 | P1 |
| Mini-game | 사진·음식·한국어, 터치/키보드 대체 | P0/P1 |
| Shop/Checkout | 실제 통화, 세금/환불 안내, 구매 권한 복원 | P0 |
| Real Korea | 선택적 공식 정보/외부 제휴, 실제/가상 구분 | P1 |
| Room/Long Stay | 가상 숙소, 소품, 장기 생활 | P2 |
| Settings | 자막, 언어, 음량, reduced motion, 데이터 절약, 개인정보 | P0 |
| Admin | CMS, asset QA, 게시, 상품, analytics, 운영 로그 | P0/P1 |

레이아웃: story view는 거의 전체 화면 미디어, 상단 날짜/자금/체력, 하단 최대 4개 선택지와 작은 내비게이션. 메뉴 Journey / Map / Passport / Life / Shop. UI는 럭셔리 여행 다이어리와 영화 자막의 느낌, 높은 대비, 44px 이상 터치 영역 목표, 키보드와 screen reader 지원, 색만으로 상태 구별 금지. 가격·통화와 게임머니는 색 외 텍스트로 구분. 텍스트 확대 200%에서 잘리지 않도록 확인. 모바일 화면 가로/세로, safe-area, 긴 독일어 등 현지화 테스트. 로딩·오프라인·잘못된 선택·잔액 부족·구매 복원·미디어 오류별 화면. 가짜 버튼/작동하지 않는 탭을 완료로 처리하지 않는다.

## 11. 비즈니스 모델·결제·가격 가설 (B-01~B-05)

게임 유료 매출 우선, 여행 제휴 보조. 무료 기본 여행은 완결되고, 프리미엄은 더 깊은 이야기/표현/소유로 가치를 준다. 게임머니를 직접 현금으로 교환하지 않는다. 초기에는 게임머니 현금 판매도 하지 않고 직접 상품 구매를 우선한다. 랜덤 유료 상자/뽑기, 결제하지 않으면 손해라는 강압, 강제 광고, 부당한 시간 잠금 금지.

| SKU 후보 | 상품 | 가설 가격 USD | 실제 제공 범위 |
|---|---|---:|---|
| first_journey | 첫 여행 스토리팩 | 2.99 | 추가 에피소드, 코스튬, 앨범 스킨 |
| seoul_night | 특별한 밤 | 1.99 | 완결된 추가 스토리·기념 사진 |
| busan_story | 부산 확장 | 4.99 | 무료 부산 입장과 별개 10+ 추가 장면/서사 |
| jeju_life | 제주 생활 확장 | 6.99 | 장기 숙소/요리/카페 이야기 |
| outfit_camera | 코스튬/장비 | 0.99~3.99 | 구매 내용 명시, 외형/편의 중심 |
| travel_film | 개인 하이라이트 | 2.99~4.99 | 30~60초 기존 컷 조합 및 앨범 |
| season_bundle | 계절 이벤트 팩 | 3.99~6.99 | 계절 스토리와 수집, 기간/보유 권한 공개 |
| explorer_pass | 구독 | 6.99/월 | 정기 콘텐츠 공급 능력 검증 이후만 |

Phase 1은 mock entitlement. Phase 2 베타는 실제 결제 전 상세 구매 관심 CTA를 투명하게 표시(출시 예정, 결제 없음). Phase 3 실제 상품 1~2개로 시작. 무료 루트를 끝낸 후 에피소드 preview, 구매 혜택/가격, 무료 계속 버튼. 동일 팝업 반복 제한. 구매 시점에는 콘텐츠의 분량·포함 범위·만료 여부 명확히 표시. 이미 구매한 아이템 다시 결제 금지. 영구/기간 권한 분리, 구매 복원, 환불/차지백 시 관련 권한 정책, 기존 무료 진행은 보존.

### B-02 결제 구현
한국 사업자 및 서비스 업종 지원 여부, 해외 카드/통화/정산, VAT/sales tax, 디지털 게임 허용 여부를 결제사와 공식 확인. 국내 PG의 해외 카드 옵션 또는 글로벌 MoR 후보 비교; 특정 결제사 지원 단정 금지. MoR의 판매자 역할과 약관/환불 책임 비교. 카드정보 저장하지 않고 hosted checkout. 서버가 SKU/price/currency 검증, idempotency key, provider webhook raw-body signature 검증, 이벤트 중복 방지, 주문 상태 pending/paid/refunded/disputed, 권한 부여 원자성. return URL의 성공 표시를 결제 확정으로 간주 금지. sandbox 테스트. 상품 공급 및 라이선스/등급 검토 완료 전 실제 결제 비활성. 향후 앱 결제는 지역별 Apple/Google 정책과 예외 검토.

### B-03 실제 여행 제휴
Klook/Viator 등 승인형 프로그램 가입 후 공식 발급 링크 사용. 가상 경복궁 한복 경험→실제 대여, 시장→쿠킹클래스, 공항→eSIM/교통, 부산→체험, 제주→숙박/렌터카. 별도 Real Korea 버튼 또는 앨범에서 사용자가 요청할 때만 표시. 외부 판매자, 제휴 수수료 관계, 가격/시간 변경 가능성 표시. 딥링크 allowlist, 출처/최종확인/만료/캠페인 ID 관리. 클릭/승인된 전환/취소를 분리하고 개인 여행 정보를 무단 전달하지 않는다. 수수료는 실제 계약·여행 완료 조건에 따라 다름. 예약·환불 지원은 외부 판매자 안내. 자체 패키지 예약이나 여행업 행위는 법률 검토 전 제외.

### B-04 개인 여행 필름
무료 결과 카드와 기본 10~15초 영상, 유료 30~60초 하이라이트/고해상도/추가 테마 가설. 플레이 장면·여행 순서·닉네임(선택)·선택한 음악으로 사전 제작 컷을 FFmpeg/템플릿으로 합성. 새로운 AI 영상 생성은 기본 없음. async job, preview, queue limit, retry, export status, 다운로드 만료, 삭제, 라이선스 확인. 공유 영상은 실제 여행이 아닌 게임 장면/AI 연출임을 표기, 실제 인물 사칭 금지. 실제 공유/다운로드 성공률 측정. 사용자가 공개 여부 선택.

### B-05 손익 모델과 실험
월 게임매출 = MAU × 월 결제율 × ARPPU. 제휴 = MAU × 클릭율 × 수수료 인정 전환율 × 평균 거래금액 × 계약 수수료율. 광고 = MAU × 광고 이용률 × 시청 횟수 × eCPM/1000. 비용 = 결제 수수료/환불/세금 + CDN/컴퓨트/DB + AI 생성/콘텐츠 인건비 + 마케팅 + 고객지원.
예시 MAU 100k, 결제율 3%, ARPPU $9 → $27,000. 제휴 5% 클릭 × 3% 인정 예약 × $80 × 8% = $960, 보상 광고 20% × 4회 × $4 eCPM = $320, 총 $28,280. 결제 수수료 15%, 운영비 $4,000, 광고 $5,000 가정의 단순 차감액 $15,230(세금/인건비/환불 등 미반영). 실제 예측 아님. 10k MAU일 때 동일 가정 $2,828. 광고 없이도 게임매출 기여도가 충분한지 검증.
90일 LTV는 사용자 유입 코호트별 90일 누적 순기여이익/유입수, CAC는 집행액/신규 활성 플레이어. LTV/CAC 1 미만이면 확대 중지. 3 이상은 장기 지향 목표, 작은 표본이면 보류. ROAS만으로 판단 금지. 결제율, 상품 attach rate, refund rate, CDN per user, 승인 자산당 비용 추적. 광고 SDK/보상형 광고는 지역·브라우저/개인정보 정책과 네트워크 적격성 확인 후 P1; 광고 없이도 정상 플레이.

## 13. 홍보·마케팅 실행계획 (K-01~K-06)

### K-01 출시 전에 시장 검증
개발과 동시에 브랜드 가칭·도메인·상표/스토어 이름 확인, 모바일 랜딩페이지와 20~30초 실제 플레이 teaser(미구현 영상은 concept 표시), 영어/한국어 소개, 이메일 opt-in 또는 무료 데모. 서로 다른 랜딩 메시지로 테스트: (A) travel escape, (B) your own K-drama, (C) cozy Korean life, (D) travel creator RPG. 유입 국가/기기/광고 소재별 game start·첫날 완료·재방문·구매 관심을 측정. 이메일 수집 시 동의/해지/최소 수집. 이미지 광고만 좋아하고 실제 플레이가 재미없는 문제를 피하기 위해 데모 진입을 1차 전환으로 삼음.

### K-02 채널과 콘텐츠
| 채널 | 구체 실행 | 측정 |
|---|---|---|
| TikTok / Reels | 15~25초 POV 출발, 시장, KTX, 한국어 선택; 마지막 선택 질문 | 3s/완주, CTR, 신규 활성 플레이어 |
| YouTube Shorts | 게임 속 24시간 한국 여행, 음식 ASMR, NPC 선택 결과 | 시청→데모 시작 |
| YouTube long | 실제 플레이 5~10분, 개발 로그, 도시 제작 비하인드 | 유입/체류 |
| Reddit / Discord | 인디게임·한국여행 커뮤니티 규칙 확인, 피드백/AMA/투표 | 참여, 리텐션 |
| Pinterest | 시즌 이미지·여행 여권·캐릭터 취향 카드 | 저장, 클릭 |
| SEO | Korea travel game, virtual trip to Korea, Korean life simulator, 각 도시 소개 페이지 | 유기적 시작 |
| 마이크로 크리에이터 | K-travel/K-drama/cozy game 크리에이터 5~10명 후보, 개인화 연락 | 코드/UTM, 실제 활성/CAC |
| 커뮤니티 | Discord 뉴스/버그/도시 투표, 이메일 시즌 안내 | 재활성, 피드백 |

실제 후원/광고 표시, 유료 협업 계약, 사용권, 영상 재사용 범위 확인. 구매한 팔로워/가짜 리뷰/무단 커뮤니티 홍보 금지. 공식 게임 화면과 AI concept 영상의 차이를 숨기지 않는다. 모든 영상의 음원 권리는 유료 광고까지 포함해야 함.

### K-03 광고 소재 6종 및 대본
1. Dream Trip: 0~3s 비행기 창 `You've always dreamed of Korea.` → 3~8s 서울 도착/시장 → 8~15s 실제 선택 UI → 15~20s 앨범 → `Play your first trip for free.`
2. Choice: `You just landed in Seoul. Train, bus, or taxi?` 3가지 선택과 각각 다른 NPC/사진 장면, 댓글 질문.
3. K-food: 시장의 음식 증기/철판 ASMR→메뉴 선택→도감 획득. `What would you try first?`
4. Cozy: 비 오는 한옥/카페/창밖, ambient와 선택. `Spend a rainy afternoon in Seoul.`
5. Character: 지우가 오래된 사진을 건넴→한강/익선동→미스터리 선택. `Every choice changes your story.`
6. Creator: 사진 촬영→가상 조회수/보상→부산 예고. `Turn your journey into your own travel story.`

9:16 세로, 1080x1920, 15~25초, 첫 2초 hook, 무음 자막, UI 실제 캡처, 마지막 CTA. 각 소재 2종(게임성/감성) 테스트. 랜딩과 광고 약속 일치. 재사용용 컷·자막·voiceover·UTM ID를 marketing asset manifest로 관리. 실제 게임으로 바로 열리는 deep link, 회원가입 없이 시작.

### K-04 4주 검증 캠페인 (가설 일정, 실제 집행 승인 필요)
| 주 | 작업 | 판정 |
|---|---|---|
| 1 | 랜딩/대기자, 6개 숏폼, 10~20명 관찰 플레이 | 여행 몰입감·다음 선택 욕구, 큰 UX 문제 |
| 2 | 영어 소규모 국가/소재별 유기적 홍보, 광고 소액 | CTR보다 game start/첫 10분 완료 |
| 3 | 플레이어 인터뷰, 크리에이터 5~10명 연락, 구매 관심 테스트 | D1/D7, 상품별 관심, 공유 |
| 4 | 좋은 소재 반복, 이탈 구간 수정, 베타 재검증 | cohort 단위 CAC와 LTV 가설 |

초기 100만원 예산 가설: TikTok 30, Instagram 30, 크리에이터 30, 재검증 10만원. 국가×소재를 너무 잘게 쪼개지 않고 우선 2~3개 셀만 비교. 실제 광고 최소 예산/결제 조건 확인. 활성 플레이어당 CAC, D7, 유료 구매 후 환불을 기준으로 광고 확대. 손실 상한/정지 조건 사전 승인. 최소 200명 이상 활성 플레이어의 방향성 탐색을 목표로 하되 통계 유의성을 보장하지 않음. 비율 비교 시 표본·기간·신뢰구간 기록. 미성년자 타깃/개인정보/광고정책 검토.

### K-05 공유와 유입의 제품 기능
무료 여행 결과 카드, `Which Korean traveler are you?` 취향 카드, 음식 스탬프, 비교 가능한 친구 초대 링크, 15초 게임 여행 영상, 도시별 완주 배지. 플레이어 선택과 공개 여부에 따라 생성. SNS 자동 게시 금지, 다운로드/share API fallback, 게임/AI 표시 및 링크. 초대 보상은 게임 내 소액·한도, 스팸/다중 계정 방지. 공유율만 아니라 초대 유입의 활성/재방문율 측정.

### K-06 출시 이후 운영
영어권 우선 현지화 후 스페인어·일본어·인도네시아어 등 실제 유입/구매/번역비 근거로 선정. 지역별 가격 테스트는 실제 세금/스토어/결제 정책 준수. 콘텐츠 릴리스 캘린더, 월 1회 지표·비용·리뷰 분석, 이탈 상위 노드 개선, 계절 테마 및 NPC 재방문. 이메일/푸시 알림은 opt-in, 빈도 제한, 해지 제공. 리타게팅은 동의 및 플랫폼 정책 준수. 사용자 문의 대응 SLA 가설 2영업일, 환불/버그 안내 준비.

## 14. 분석 이벤트 및 KPI (K-07)

공통 event_id, anonymous/user pseudonymous ID, session_id, journey_id, content_version, locale, device_class, timestamp, experiment variant, consent_state. 민감 정보/대사 원문/사용자 일기/결제정보는 분석 로그에 저장 금지. 데이터 사전과 중복/late event 처리. 핵심 구매/권한은 서버 이벤트를 기준으로 집계.

| 이벤트 | 핵심 props |
|---|---|
| landing_view / game_started | campaign, referrer, creative, locale |
| character_created / flight_departed / airport_arrived | archetype, duration |
| city_entered / location_visited | city/location/route id |
| story_node_viewed / story_choice_selected | node, choice, latency, content version |
| quest_completed / reward_claimed | quest, occurrence, reward type |
| minigame_started / completed | type, result, duration |
| travel_day_completed / journey_ended | day, ending, duration |
| premium_offer_viewed / purchase_interest | SKU, context, offer variant |
| checkout_started / purchase_completed / refund_completed | order id, SKU, value, currency |
| travel_album_shared / film_rendered | template, render time, error |
| affiliate_link_clicked / conversion_reported | provider, link id, status |
| media_error / playback_started / skipped | asset, variant, buffer time |

| 지표 | 정의 및 내부 가설 목표 |
|---|---|
| 시작율 | game_started / unique landing ≥40% |
| 프롤로그 완료율 | airport_arrived / game_started ≥70% |
| 첫날 완료율 | day1_completed / game_started ≥50% |
| 평균 세션 | 유효 플레이 세션 평균 ≥10분; 방치 제외 |
| D1/D7/D30 | 신규 시작 코호트의 해당 일 활성 비율 ≥35/15/5% |
| 월 결제율 | unique monthly payers / MAU 2~4% |
| ARPPU | 월 게임 매출 / 월 결제자 $7~12 |
| 공유율 | unique sharers / 완주 사용자 ≥5% |
| 제휴 클릭율 | unique link clickers / MAU 3~5% |
| 90일 LTV/CAC | 순기여이익 기준 >1 검증 후 확대, 장기 ≥3 지향 |
| 미디어 오류율 | 실패 재생/재생 시도 <1% 목표 |

숫자는 업계 평균이 아니라 제품 검증 가설. D7은 최소 7일 관찰된 코호트만 분모 사용. 나라/유입/기기/언어/성향/콘텐츠 버전별 funnel. 이벤트 QA 및 결제 매출 reconciliation. 실제 매출·환불 데이터 부족 시 예상/실적 명시. A/B 테스트는 사전 가설, 랜덤 배정, primary metric, 최소 표본/기간, 중단 기준. 결제율만 높이고 만족도/환불을 악화시키는 실험 금지.

## 15. 품질·테스트·수용 기준 (Q-01~Q-06)

### Q-01 자동 테스트
Unit: 조건/효과, 돈/스탯 clamp, 시간/날짜, 숙박, quest once, inventory, deterministic seed, entitlement. Property-based: 음수 wallet 금지, 재화 보존 ledger, invalid graph, 동일 request replay, 무료 엔딩. Integration: DB migration, guest/account merge, concurrent choices/claims, webhook signature/replay/refund, unauthorized save access, signed media. E2E(Playwright): mobile/desktop 첫날 완주, 3개 교통 경로, 숙소 선택, 미니게임, refresh/relogin 복원, 1박 종료/연장, 무료 대체 경로, mock 구매/복원, media failure fallback, 언어/음량/키보드. Load: 단계별 동시 접속, p95 API, DB connections, CDN cache. 보안: dependency scan, secrets scan, authz/IDOR, admin 권한, rate limits. 운영: backup restore, rollback, content version compatibility.

### Q-02 최초 데모 필수 acceptance (실행 결과로 확인)
- AC-01 신규 사용자가 회원가입 없이 출발→인천 도착→서울 첫날→무료 엔딩/다음날까지 진행 가능.
- AC-02 교통 3종이 서로 다른 비용, 체력, 스토리/수집 결과 제공. 500000원 초기값, 철도 선택 495000원/94 energy (교통 직후 다른 효과 전).
- AC-03 숙소 3종 및 첫날 2개 이상의 탐험 경로. 잔액 부족 시 무료 대체 경로 제공.
- AC-04 사진 또는 음식 미니게임 1개 동작, 중복 보상 없음.
- AC-05 20~35개의 검증된 연결 노드; 미디어 경로/현지화/다음 노드 유효. 30개 seed 표 기준으로 실제 데이터 제공.
- AC-06 새로고침/재접속/서버 재시작 후 DB 저장 상태 복구, 동일 요청 중복 실행 시 결과 동일.
- AC-07 유료 mock 권한 없이는 유료 노드/자산 접근 불가, 무료 기본 엔딩 완결.
- AC-08 모바일에서 이미지/영상/음향/자막/스킵/저속 fallback 실제 동작; 권리 미확인 자산은 출시용으로 금지.
- AC-09 `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm build` 및 E2E 실행 결과 제출(실제 scripts에 맞춰 README 갱신). 미실행/실패 테스트 명시.
- AC-10 콘텐츠 한 노드 추가/미디어 교체 시 UI/엔진 코드를 수정하지 않고 검증/게시 가능.

### Q-03 미디어 human QA
장소 정확성, 인물 정체성, 조명/시간/날씨, 해부학/문자/영상 artifact, 편집·자막, 음성 발음/감정, 음향 loop/mix, 라이선스, 모바일 성능. 각 항목 1~5점, 핵심 품질 4 이상 및 평균 4 이상 목표. 장소/권리/개인정보/연속성 오류는 점수와 무관한 차단. 실제 한국 경험자와 목표 언어 사용자에게 검수 요청. 내부 AI 검수만으로 승인하지 않는다.

### Q-04 사용자 검증
5~10명의 목표 사용자를 대상으로 안내 없이 관찰. 질문: 실제 한국에 있는 느낌이 들었는가(1~5), 다음날을 보고 싶은가, 어떤 장면/인물을 기억하는가, 선택이 결과를 바꿨다고 느꼈는가, 어떤 상품에 왜 돈을 낼 것인가, 불편/지루한 지점. 목표: 몰입 평균 4/5, 과반이 다음날 플레이 의향, 구매 의향은 실제 구매와 별개 기록. 피드백에 따라 스토리/미디어/게임성 개선. 데이터/녹화 동의.

### Q-05 출시 차단 조건
미확인 상업 라이선스, 결제·환불 미검증, 무료 진행 불능, 저장 유실, 권한 우회, 실제 지리/문화의 중대한 오류, 비용 상한 미설정, 약관/개인정보/등급 검토 미완료, 핵심 E2E 실패. 소규모 베타는 사용자가 허용한 테스트 환경/비결제 범위로 한정.

### Q-06 QA 결과 템플릿
requirement_id / test_case / expected / actual / status / commit / environment / evidence / blocker / owner. 실패 시 재현 절차와 fix priority. 임시 자산, 미연결 외부 키, 미검증 provider, 계약 미체결을 명시.

## 16. 확장 및 고도화 로드맵

Phase 0: 저장소/스택 조사, ADR, requirements trace, Docker local, seed schemas, content validator. Exit: 최소 구조 및 테스트 계획, 비용 승인 없음.
Phase 1: 1~2주 목표 가설(제작 능력 따라 변경). 위 AC-01~10의 플레이 가능한 vertical slice, first-day story, assets placeholder fallback 및 승인된 소수 hero media. 실제 게임 데모 영상 촬영. Exit: 주요 E2E 통과/관찰 플레이.
Phase 2: 3~9주 가설. 서울 8~10 장소, 1~3박, 5 NPC, story/creator/collection, 2~3 미니게임, CMS, 80~120 노드, 미디어 품질/권리 검수. Exit: 무료 완결, retention/구매 관심 검증.
Phase 3: 10~16주 가설. sandbox→승인 후 실제 결제, 여행 필름/공유, 영어 베타, analytics, 정책/등급/세금 검토, 소규모 광고. Exit: 실제 결제/환불 성공, 비용/리텐션 기준 충족. 기간은 작업 추정이지 확정 일정이 아니다.
Phase 4: 부산 확장과 KTX 이동, 두 도시 간 연결 인물/사건, 서울 재방문. 이후 제주/경주/전주/강릉 및 추가 도시. 도시당 공통 pack + 신규 특색 콘텐츠. 운영자 승인 없이 라이브 데이터 발행 금지.
Phase 5: 한 달 살기, 숙소 인테리어, 카페/게스트하우스 운영, 가상 창작자 의뢰, 계절 축제/여행 동행, 개인화 앨범. 구독은 지속 콘텐츠 공급·유료 반복구매 검증 후. 유저 간 공유/친구는 신고·차단·개인정보·모더레이션 이후. 비동기 경쟁/협동 먼저, 실시간 멀티플레이 별도 타당성 검토.
Phase 6: 일본·대만·유럽 등 국가 확장, country/region/currency/locale/timezone/문화 팩 분리. 공통 story/economy/travel 엔진 유지, 해당 지역 전문가 검수. PWA→앱/Steam은 플랫폼 수수료·정책·사용자 유입 데이터로 결정.

고도화 후보: 제한적 AI NPC 대화(정해진 세계관·안전·비용 한도, 게임 상태는 서버 엔진만 변경), 개인화 여행 일기(선택적 동의), 360도/공간형 탐험(라이선스 및 모바일 성능 검증), 오디오 공간화, 다국어 더빙, 오프라인 무료 콘텐츠. 실시간 AI 생성과 3D는 코어 수익화 검증 전 우선순위 낮춤.

## 18. Codex 실행 순서와 단계별 프롬프트

### Step 0 — 프로젝트 기반
`AGENTS.md와 docs/MASTER_PRD.md를 읽고 현재 저장소 및 실행 환경을 검사하라. P0 요구사항 매핑표, ADR, 폴더 구조, 데이터/콘텐츠 스키마와 테스트 계획을 작성하라. 이미 구현된 코드는 유지한다. 외부 API/비용 없이 로컬에서 실행 가능한 기반을 만들고 README에 명령을 기록하라. Phase 0 완료 기준을 실제 실행으로 검증하라.`

### Step 1 — 공통 RPG 엔진
`story-engine/economy-engine/content-schema를 우선 구현하라. §4, §12의 상태·조건·효과·시간·원자성 계약을 따른다. 서버가 현재 노드와 잔액을 검증하며 request ID로 중복 처리를 방지한다. 순수 함수 단위 테스트와 DB 통합 테스트를 먼저 작성하고 실제 통과 여부를 기록하라.`

### Step 2 — 최초 실제 게임
`§5.3의 30개 노드를 seed 데이터로 만들어 출발→인천→서울 첫날을 완성하라. 공항철도/버스/택시와 숙소 3종, 광장시장/편의점, 사진 미니게임, 무료 엔딩과 재개를 구현하라. UI에 스토리를 하드코딩하지 말고 §10의 실사형 모바일 화면을 적용한다. media 오류 시 fallback. AC-01~10을 실행하라.`

### Step 3 — 미디어 제작 도구
`§7~9에 맞게 asset manifest schema, shot list, prompt templates, provider adapter, dry-run cost estimator, import pipeline, FFmpeg variant 생성, QA 및 publish workflow를 구축하라. 실제 유료 API는 호출하지 않는다. 샘플 10개 이미지/3개 영상/3개 음성/3개 효과/2개 OST의 생성용 prompt와 예상 비용을 출력하라. 사용자가 승인한 실제 자산만 승인 상태로 게시한다.`

### Step 4 — 서울 베타 및 CMS
`서울 8~10 장소, Day 2~3, NPC 5명, 퀘스트/수집/관계, 사진 및 음식 미니게임을 데이터 기반으로 추가하라. CMS에서 draft/review/approve/publish/version rollback을 지원하라. 신규 도시 pack fixture를 사용해 엔진 수정 없는 확장을 검증하라.`

### Step 5 — 수익화와 검증
`§11에 따라 무료/유료 분리, product/purchase/entitlement, mock→sandbox 결제 흐름과 webhook 검증, 환불, 복원, 여행 영상 job 및 비용 추적을 구현하라. 실제 결제 계약 및 권리 확인을 blocker로 관리하라. 구매 전환 및 환불 테스트를 수행하라.`

### Step 6 — 출시·마케팅
`§13~14에 따라 landing, UTM, 이벤트, 공유 카드, 실제 게임 데모 캡처 route, 6종 광고 소재 script, 국가/소재별 실험표, KPI query를 작성하라. GCP staging 인프라와 비용 추정, 운영 체크리스트를 준비하라. 실제 광고/배포/결제는 승인 후에만 실행한다.`

### Step 7 — 부산 이후 확장
`서울 성과를 기준으로 부산 pack proposal을 작성하고 도시 간 이동 및 NPC 연속성을 검증하라. 사용자 지표/제작비/권리 상태에 따라 추가 지역 순위를 갱신한다. 공통 엔진을 재사용하고 변경 필요 시 ADR 작성. 새 팩 게시 전 모든 기존 도시 regression tests를 통과시킨다.`
