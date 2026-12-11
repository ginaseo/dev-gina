# CHANGELOG

## 2026-12-11 — 조회 성능 문구 정정, DevTicket·PassFlow·KRX Brief 문구 교체 (KO/EN)

### 핵심역량 (skills.li2-li4, skills.li2__backend, skills.li3__backend, skills.li4__ai)

**변경 전**
```
캐시·scale-out으로 조회 p95 1,455ms → 26ms
backend li3: 측정 기반 성능 개선 (k6 병목 분석)
```

**변경 후**
```
캐시·팀 서버 증설로 목록 조회 1.5초 → 0.03초
backend li3: 조회 속도 개선 (부하 테스트 후)
중복 이벤트 → 중복 메시지, AI 생성 코드 검증·통합
```

**변경 이유**
비개발자도 읽을 수 있게 단위를 초로 바꿈. 서버 증설은 팀 작업이라 "팀"을 명시. 근거 수치는 list p95 1,455ms → 26ms(VU 100, 캐시와 replica 2 동시 적용) 그대로.

### 프로젝트 (projects.p1.li3, p3.*, p4.li2, p5.*)

**변경 후**
```
p1.li3 추가: KRX·OpenDART 데이터 기반 영업일 주식 브리핑 자동 생성
p3: 조회 속도를 첫 줄로 이동, 결제 알림 전환 대상 명시
p4.li2: 회원 모듈 및 주문 상태 전이 구현
p5.quote: 합격까지 이끌어낸 → 합격까지 사용한
p5: 코드는 공개, 문제 데이터는 비공개 저장소로 분리 / 학습 모드·시험 모드 구현, 서버에서 채점 / 풀이 기록 브라우저 저장 및 백업·복원
```

**변경 이유**
사용자 요청. 앱 덕분에 합격했다는 근거가 없어 "사용한"으로 바꾸고, 채점 구조 대신 저장소 분리를 앞세움. EN careers.c1.li3의 "operating system"은 운영체제로 읽혀 "live systems"로 정정. `i18n.js` 버전 쿼리를 올림.

### 상단 제목·BCIT 표기 (header.tagline*, education.e4/e5)

**변경 후**
```
측정 기반 성능 개선 → 조회 속도 개선 (EN: Faster Queries, 3개 variant)
BCIT: 2012.12 취득, 명지전문대학 연계 국제 과정 (공동·복수학위, 버나비 캠퍼스, 2009 – 2013 삭제)
EN 명지전문대 학위명: Associate Degree of Engineering, Information Technology and Communication
```

**변경 이유**
BCIT 졸업장(2012년 12월 수여, International: South Korea - Myongji College)과 명지전문대 영문 졸업증명서 표기에 맞춤.

### 백엔드 소개글 (header.pitch__backend)

**변경 전**
```
같은 목표를 향해, 예측 가능한 결과를 만들어 가는 백엔드 개발자입니다.
5년의 CAD 경력과 백엔드 실무 1년 4개월의 경험으로 계획을 완성합니다.
```

**변경 후**
```
예측 가능한 결과를 만들어 가는 백엔드 개발자입니다.
CAD 경력과 백엔드 실무 경험을 바탕으로 일정과 품질이 예측 가능한 개발을 지향합니다.
```

**변경 이유**
사용자 요청 문구. 경력증명서(제도, CAD Operator)와 맞도록 "설계"는 뺌. 기간은 경력·기타 항목에 있어 소개글에서 뺌. 강조는 "백엔드 개발자", "CAD 경력과 백엔드 실무 경험을 바탕", "예측 가능한 개발을 지향" 3곳. EN은 3줄로 나눔.

---

## 2026-12-08 — 핵심역량 variant별 재배치·포트폴리오 싱크, PassFlow 추가 (KO/EN)

### 핵심역량 (skills.li1-li4, skills.*__backend, skills.*__ai, skills.note)

**변경 전**
```
master·backend: 동일 문구 (도메인 구현 / 이벤트·동시성 / 성능 / AI·자동화), 괄호 부연 포함
ai: li3__ai(흩어진 지식 정리) + li2 2개
```

**변경 후**
```
master(기본 키): 개발 2 : 자동화·AI 2
backend: 개발 3 : AI 1
ai: 자동화·AI 3 : 개발 1
개조식 한 줄, 괄호 제거, 하단에 "상세 내용은 포트폴리오를 참고해 주세요." 추가
```

**변경 이유**
variant 간 구분이 없었고 문구가 길었음. 포트폴리오(A4) 기준으로 사실관계 맞춤: Outbox·Kafka 전환, 결제 실패 재고 복구·중복 이벤트 1회 처리. 1,000 VU 동시성 테스트는 실행 주체가 불확실하고 포트폴리오에 없어 제외. replica 병행 사실은 "캐시·scale-out으로"로 표기. 화면에 안 나오던 `__master` 키 삭제.

### 프로젝트 (projects.p3.li1/li4, projects.p5.*)

**변경 전**
```
p3.li1: REST 호출을 Kafka 이벤트 발행 구조로 전환
p3.li4: 결제 실패 보상 로직 구현
PassFlow 없음
```

**변경 후**
```
p3.li1: REST 호출을 Outbox·Kafka 이벤트 발행으로 전환
p3.li4: 결제 실패 재고 복구, 중복 이벤트 1회 처리
p5 PassFlow 추가 (master·ai만 노출)
```

**변경 이유**
포트폴리오 표현과 일치시키고, 포트폴리오에 있는 PassFlow를 이력서에도 반영. backend는 Java 중심이라 제외. `i18n.js` 버전 쿼리를 올림.


### 포트폴리오 안내 문구 삭제·PassFlow 문구 (skills.note, projects.p5.quote/li1-li3)

**변경 후**
```
skills.note 삭제
p5.quote: 정보처리기사 필기 대비를 위해 개발하고 합격까지 이끌어낸 CBT 웹 서비스
p5: 서버 기반 채점 구조 설계 / 학습모드/시험모드 구현 / IndexedDB 기반 로컬 풀이 저장 및 백업/복원
p5를 backend에도 노출 (3개 variant 모두)
```

**변경 이유**
사용자 요청 문구로 교체. 핵심역량 하단 안내 문구는 불필요해 제거.

---

## 2026-11-25 — p4 EN 문구를 KO에 맞춤 (EN)

### BookEcommerce (projects.p4.li1/li2)

**변경 전**
```
li1: Project operations — shipped on time with a redefined MVP, co-1st place<ul><li>Narrowed scope to membership, orders, and payments, and coordinated priorities and schedule as the backend developer acting as PO</li></ul>
li2: Built membership auth and ordering features<ul><li>Owned the membership module and built the JWT auth server</li><li>Built cart and order-creation APIs</li></ul>
```

**변경 후**
```
li1: Project operations — re-selected core features and shipped on time, co-1st place<ul><li>Selected core features from the requirements and adjusted scope</li><li>Coordinated priorities and schedule alongside backend development (PO)</li></ul>
li2: Built membership and order modules<ul><li>Implemented user authentication, authorization, and a token blacklist policy</li><li>Designed the order lifecycle and implemented its state transitions</li></ul>
```

**변경 이유**
2026-09-22에 KO만 바뀌어 EN이 이전 내용으로 남아 있었음. 인증·권한·블랙리스트는 본인 PR #18·#19, 주문 생성·상태 전이는 본인 PR #40·#41·#50으로 확인. 블랙리스트는 실제 구현이 토큰 블랙리스트이므로 EN에 명시. 캐시 갱신을 위해 `i18n.js` 버전 쿼리를 올림.

---

## 2026-11-23 — 성능 수치·자동화·MCP 표현 보수화 (KO/EN)

### list p95 (skills.li1, skills.li3__backend/__master, projects.p3.quote/li3/r1)

**변경 전**
```
list p95 1,455ms → 26ms(-98%, replica 2 병행) / list 조회 p95 98% 단축 / 응답 시간 98% 개선
```

**변경 후**
```
list 조회 p95 1,455ms → 26ms (캐시·replica 2 함께 적용)
```

**변경 이유**
26ms는 캐시(본인)와 gateway replica 2(인프라 협업)를 함께 적용한 결과라 효과를 분리할 수 없음. 퍼센트를 빼고 측정값과 적용 조건만 남김. "응답 시간"을 실제 측정 지표인 "list 조회 p95"로 좁힘.

### KRX Brief·Hermes "무인 운영" (skills.note, skills.note__backend, projects.p1.r1, EN p1.quote/li2/li2__*)

**변경 전**
```
수집부터 브리핑까지 무인 운영 / 전 과정 무인 운영 체계 확립 / unattended
```

**변경 후**
```
매 영업일 자동 실행 / 매 영업일 08:05 GitHub Actions로 자동 실행, 브리핑 88회 생성 (2026.11 기준)
```

**변경 이유**
PC가 꺼지거나 로그인 오류가 난 날은 수동으로 실행했으므로 "무인"은 사실과 다름. 88회는 `HermesVault/krx_brief/` 안의 브리핑 파일 수(2026-07-17 ~ 11-23).

### MCP 서버 (skills.li3, stack.li4, header.pitch__ai, EN p1.li1__*)

**변경 전**
```
MCP 서버 (직접) 구현 / built the MCP server myself
```

**변경 후**
```
MCP 서버 설계 / designed the MCP server
```

**변경 이유**
코드는 LLM이 생성했고 본인은 기획·설계를 맡음. "직접 구현"은 면접에서 방어할 수 없음.

### 동시성 (skills.li2, KO)

**변경 전**
```
동시 주문 1,000명 부하 검증 — 재고 오류 0건, 결제 → 주문 처리 100%
```

**변경 후**
```
Kafka Outbox·Consumer 멱등성 적용, 재고 차감 동시성 테스트 작성 — k6 1,000 VU에서 재고 오류 0건
```

**변경 이유**
1,000은 실제 사용자 수가 아니라 k6 가상 사용자(VU) 수. EN 문구와 범위를 맞추고, EN에 없고 근거도 확인되지 않은 "결제 → 주문 처리 100%"는 뺌.

### 보상 트랜잭션 (projects.p3.li4, KO 신규)

EN에만 있던 `projects.p3.li4`를 KO로 옮겨 KO/EN 키 세트를 맞추고, `app.js` `PROJECT_META.p3.bullets`에 `li4`를 추가해 화면·인쇄판에 노출.

**첫 줄 변경 전**
```
실패 보상 처리 — 결제 실패·주문 만료·강제 취소 시 재고를 되돌리는 보상 트랜잭션
```

**첫 줄 변경 후**
```
결제 실패 보상 처리 — 결제 실패 시 재고 복구, 환불 정합성 버그 수정
```

**변경 이유**
`프로젝트별기여도.md` 기준 본인 몫은 `payment.failed` 재고 복구(`StockRestoreService` 93%)와 환불 정합성 버그 수정 3건. 환불 재고 복구는 팀원 설계라 세 경로 전체를 담당한 것처럼 읽히는 표현을 좁힘.

---

## 2026-11-12 — 담당 범위·측정 지표·시스템 수 정정 (KO/EN)

### 시스템 수 (skills.li4, header.pitch__backend, careers.c1.meta)

**변경 전**
```
공공·연구기관 웹 시스템 8개
```

**변경 후**
```
공공·연구기관 웹 시스템 4개
```

**변경 이유**
증명서 기준 4개 시스템으로 맞춤.

### 성능 개선 (skills.li1, skills.li3__backend/__master; skills.li1은 KO만)

**변경 전**
```
담당 구간 응답 1,455ms → 26ms(-98%) / API 응답 시간 98% 단축
```

**변경 후**
```
list p95 1,455ms → 26ms(-98%, replica 2 병행) / list 조회 p95 98% 단축
```

**변경 이유**
확인된 범위인 list p95로 지표를 명시. 이후 2026-11-23에 퍼센트를 빼는 방향으로 다시 수정됨.

### 부하 테스트·팀 역할 (projects.p3.li3, projects.p3.meta)

**변경 전**
```
k6 1,000 VU 시나리오 설계·검증 / Backend · Kafka 담당 · 6인 팀
```

**변경 후**
```
k6 1,000 VU 시나리오 스크립트 작성·검증 / Backend · 6인 팀
```

**변경 이유**
확인된 범위(k6 스크립트)에 맞춤. EN도 동일하게 수정.

### 자동화·MCP (skills.note, projects.p1.r1/r2)

**변경 전**
```
100% 무인 운영 / 지식베이스를 실시간 조회·활용하는 MCP 연동 완료
```

**변경 후**
```
무인 운영 / 지식베이스를 조회하는 MCP 연동 완료
```

**변경 이유**
"100%", "실시간", "활용" 표현을 빼 범위를 좁힘. "무인 운영"은 2026-11-23에 다시 수정됨.

### 핵심역량 (skills.li1/li2__backend, __master)

**변경 전**
```
회원·주문·결제 등 핵심 모듈 설계·구현
Kafka 기반 이벤트 처리 및 분산락을 통한 데이터 정합성 확보
```

**변경 후**
```
회원·주문 모듈 설계·구현, 결제 구간 Kafka 전환
3개 모듈 Outbox 정책 통일, 재고 동시성 검증
```

**변경 이유**
확인된 담당 범위로 좁힘.

### 경력 (careers.c1.li1-li3)

**변경 전**
```
li1: 회원관리·자료실 등 7개 모듈 구현 (통계 그래프, 엑셀 다운로드, 공통코드 표준화)
li2: 정부 공개 포털·관리자 시스템 등 8개 시스템 운영 / 보안성 검토 지적 취약점 수정 후 운영 반영
li3: 공통 검색 기능 컴포넌트화 — 2개 시스템에 적용, 중복 코드 제거 및 유지보수 일관성 확보
```

**변경 후**
```
li1: 관리자 모듈 5개 구현 (통계 그래프, 엑셀 다운로드)
li2: 운영 모니터링, 오류 수정·기능 개선 반영 (2개 시스템)
li3: 공통 검색 기능 확장 — 공통 VO에 라디오버튼 검색 추가, 2개 시스템 적용
```

**변경 이유**
확인된 담당 범위로 좁힘.

---

## 2026-11-04 — DB 문구 교체 (KO/EN)

### PostgreSQL / MariaDB (stack.li2)

**변경 전**
```
스키마 설계, 인덱스·쿼리 튜닝으로 응답 시간 개선 경험
```

**변경 후**
```
ERD·테이블 정의서 등 DB 설계 산출물 작성 (공공 SI · BookEcommerce)
```

**변경 이유**
근거가 없는 DB 튜닝 표현을 설계 산출물로 교체.

---

## 2026-11-03 — p4 프로젝트명 표기 변경 (KO/EN)

- `projects.p4.title`의 `Book Ecommerce`를 `BookEcommerce`로 변경.

---

## 2026-09-22 — 핵심역량·경력·기술스택 재구성 (KO/EN, 2차)

### 헤더·핵심역량 (header.tagline, header.tagline__ai, skills.*__backend, skills.*__master)

- `e1735c3`: 오타 `AI 활용 수정`을 `AI 활용`으로 바로잡음 (아래 1차 항목의 문구). backend 핵심역량을 `백엔드 도메인 설계` / `이벤트·동시성 처리` / `성능 개선·업무 자동화` 3줄로 재구성.
- `e019560`: master에 `__master` 키를 추가해 핵심역량·p1 문구를 backend와 통일. master 프로젝트 순서를 `p3 → p4 → p1`로 변경하고, master·backend 모두 `skillsNote` 노출 제거.
- `bdfa601`: backend도 `성능 개선`과 `AI·업무 자동화`를 나눠 4줄로 master와 동기화.

**태그라인 변경 전 → 후**
```
master: 이벤트 기반 시스템 설계 · AI 활용 → AI 활용 업무 자동화 · 측정 기반 성능 개선
ai:     측정 기반 자동화 파이프라인 구축 · 이벤트 기반 백엔드 설계 → LLM 자동화 파이프라인 구축 · 측정 기반 성능 개선
```
(`bdfa601`, `f8f89de`)

### 경력 (careers.c1.meta, careers.c1.li1-li3)

- `c69bd3e`: li1 4개 → 2개 하위 항목, li3 2개 → 1개로 압축하고 KO/EN 문구 통일.
- `906db23`: meta의 `재직 중 총 8개 시스템 담당`을 `8개 구축·운영`으로 단순화.

### p4·기타 문구 (projects.p4.quote, etc.c1.li1/li2, certs)

**p4.quote 변경 전**
```
팀원 이탈로 개발 인력이 6명 → 3명으로 줄어든 상황에서 핵심 기능을 다시 추려 기한 내 완성한 도서 판매 서비스
```

**p4.quote 변경 후**
```
팀원이 반으로 줄어든 상황에서 범위를 재조정해 기한 내 완성한 도서 판매 서비스 (팀 공동 1위)
```

- 기타 경력 li1/li2 문구 축약, 자격증 표기를 `정보처리기사(필기)`로 변경 (`f844859`).

### 기술스택·섹션 순서 (stack.li1-4, projects.p3/p4.meta, education.e1, certs)

- 기술스택을 나열형에서 "기술 + 할 수 있는 일" 서술형으로 변경. 이때 들어간 `stack.li2`의 DB 튜닝 표현은 2026-11-04에, `stack.li4`의 `MCP 서버 직접 구현`은 2026-11-23에 다시 수정됨.
- p3/p4 meta에서 팀 이름 제거.
- 기타 섹션을 자격증 뒤로 이동, 자격증은 정보처리기사(필기)를 첫 번째로 배치.
- 데브코스 교육 항목에 커리큘럼·팀 프로젝트 문구 추가 (`ff4074a`).

**변경 이유**
오타 수정과 KO/EN·variant 통일은 커밋 메시지 기준. 나머지 세부 이유는 커밋에 기록 없음.

---

## 2026-09-22 — AI 활용 문구 수정

- `AI 활용 자동화` 표현을 `AI 활용 수정`으로 변경.
- 헤더 태그라인과 스킬 노트의 강조 문구를 동일하게 맞춤.
- 로컬/브라우저 캐시가 이전 `i18n.js`를 재사용하지 않도록 스크립트 URL에 버전 쿼리 추가.
- KRX Brief 문구에서 `코스피200`/`KOSPI200` 표현 제거.
- DevTicket 핵심 구현 문구를 주문·결제 이벤트 처리, 액션 로그, 부하 테스트 성과 중심으로 압축.

**추가 기록 (`9544ec0`, `63a4878`)**

- `projects.p4.title`을 `BookCommerce | 도서 이커머스 플랫폼`에서 `Book Ecommerce | 도서 판매 플랫폼`으로 변경.
- p4는 `li3`(주문 상태 자동화 스케줄러)를 제거하고 2개 항목만 노출, `li2`는 JWT·장바구니 문구에서 인증·권한·블랙리스트·주문 생명주기 문구로 교체. p3은 `li3`을 추가로 노출.
- p1(Hermes·KRX Brief), 핵심역량, `header.pitch__ai` 문구를 쉬운 표현으로 변경.
- backend 핵심역량에 `li3`(결제 실패 시 재고 복구)을 노출.
- DevTicket EN 문구를 후속 커밋에서 동기화.

---

## 2026-09-21 — backend 핵심역량 3키워드 정리

- `skills.li2__backend`: `이벤트 신뢰성·동시성 검증` → `이벤트 신뢰성 정책 설계` (채널 분리, 구매 이벤트 선별 보호).
- `skills.li3__backend`: `AI 활용 자동화` → `분산 트랜잭션 보상 설계`.
- `skills.li1__backend`: `안전 운영 구간`을 `해당 테스트 환경 기준 측정상 한계`로 변경.
- 공용 키도 함께 변경: `projects.p3.quote`(`1,000 VU 동시 주문 환경` → `k6 1,000 VU 주문 시나리오`), `projects.p3.li1`(Outbox는 발행 유실, 멱등성은 중복 소비 방지로 구분), `careers.c1.li2`(보안성 검토 결과에 따른 취약점 수정).

**변경 이유**
확정한 3키워드에 맞춤. 1,000 VU 실행 주체가 불확실해 동시성 수치는 핵심역량에서 제외하고 프로젝트 블록에만 유지. 커밋 메시지에는 "`__backend` 키만 수정"이라고 되어 있으나 실제 diff에는 위 공용 키 변경이 포함됨.

---

## 2026-09-10 — 락 구현과 테스트 작성 주체 구분 (KO/EN)

### 동시성 (skills.li2, skills.li2__backend, projects.p3.li1)

**변경 전** (projects.p3.li1 첫 하위 항목)
```
재고 중복 차감·데드락 방지를 위해 비관적 락 + event_id 정렬 IN 락 적용 — 데드락 0건, 재고 불변식 위반 0건
```

**변경 후**
```
팀이 적용한 비관적 락 + event_id 정렬 IN 락에 대해 재고 차감 동시성 테스트를 작성하고, k6 1,000 VU 부하로 검증 — 데드락 0건, 재고 불변식 위반 0건
```

**변경 이유**
락 설계를 단독으로 한 것처럼 읽히지 않도록 팀 구현과 본인이 작성한 테스트를 구분 (`ef2e566`, `d6d40f3`).

### 그 외

- `projects.p3.li3`: k6 15단계 시나리오의 검증 기준 설계를 명시.
- `projects.p1/p3/p4.tech`: 실제로 쓰지 않은 스택 제거 (PowerShell, CodeRabbit, JPA, Docker, k3s, AWS EC2, MSA, Eureka).
- `certs.c2`: `정보처리기사 — 필기 합격`, `실기 준비 중`으로 갱신.
- 이스케이프되지 않은 작은따옴표로 인쇄판이 빈 페이지가 되던 JS 문법 오류 수정 (`ef2e566`).

---

## 2026-09-09 — AI 항목 축소, backend 문구 재작성 (KO/EN)

- master 핵심역량을 2개로 줄이고 AI 항목은 각주(`skills.note`)로 이동, `100% 무인 운영` 문구 추가. `header.pitch`는 이전 문구로 복원 (`dbb4a23`).
- `certs.c2`에 정보처리기사(필기, 2026.09) 추가 — 결과가 나와 다시 게재 (`dbb4a23`).
- `header.tagline__ai`에 `측정 기반` 표현 복원 (`dbb4a23`).
- backend·ai의 `header.pitch`를 두 줄로 축약, 인쇄판 라벨 열 폭 130px → 180px (`333cc53`).
- 소개·핵심역량·p1·p3·p4·경력 문구를 문제-행동-결과 순서로 재작성하고 `정합성은 코드로 100% 보장` 같은 단정 표현 제거. `skills.li1/li2__backend` 추가, 기술스택에 MSA·Docker·k3s 추가 (`a190d2a`).
- backend 소개를 경험 서술로 바꾸고, p4.li1의 중복된 PO 문장 통합 (`0344395`).

**변경 이유**
비개발 채용 담당자도 읽을 수 있게 하고, 과장·단정 표현을 측정·검증 표현으로 대체. 인쇄 3페이지 유지.

---

## 2026-09-05 — variant별 헤더·핵심역량 재배치, 과장 표현 정리 (KO/EN)

- 태그라인 변경: master `이벤트 기반 시스템 설계 · AI 활용 자동화`, backend `대규모 트래픽·이벤트 기반 시스템 설계` → `이벤트 기반 시스템 설계 · 측정 기반 성능 개선`, ai `LLM·MCP 자동화 파이프라인 구축 · 이벤트 기반 백엔드 설계`. 세 variant의 pitch도 확인 가능한 사실 중심으로 재작성.
- 핵심역량 노출 변경: master `li1, li2, li3` + 각주, backend `li1, li2` + 각주, ai `li3, li2`.
- backend용 p1 축약 키(`projects.p1.li1/li2__backend`) 추가.
- 팀 프로젝트·경력의 `단독`, `전담` 제거: `projects.p3.li3`, `projects.p4.li2`, `careers.c1.li1`.
- `projects.p3.quote`: `대량 트래픽 유입 상황` → `1,000 VU 동시 주문 상황`.
- 결과가 없는 정보처리기사 항목 제거 (2026-09-09에 다시 게재).

**변경 이유**
모호한 규모 표현을 측정 조건으로 바꾸고 과장된 표현을 제거 (`a1176a8`).

---

## 2026-09-04 — DevTicket 수치 재구성, 경력·자격증 정리 (KO/EN)

- `projects.p3.li1/li2`: 동시성·정합성 / 조회 성능 2트랙으로 재구성.
- `skills.li1`, `projects.p3.li2/r1`: list p95를 본인 담당 구간 기준 `1,455ms → 26ms (-98%, replica 2 동시 적용)`로 통일.
- `careers.c1.li2`: `진단`, `단독` 표현 제거.
- `stack.li4`: `LLM API · MCP`만 유지.
- `header.tagline`: `Backend Engineer` → `백엔드 개발자`.
- SQLD 항목 제거, 기타(CAD) 섹션을 경력 바로 아래로 이동.

**변경 이유**
핵심역량과 DevTicket 블록의 수치 모순을 없애고 과장 표현을 정리 (`0ef73fe`).

---

## 2026-09-03 — 헤드라인·핵심역량·기술스택·자격증 문구 수정 (KO/EN)

### list p95 (skills.li1, projects.p3.li2/r1)

같은 날 수치가 두 번 바뀜.

```
4cb6834: skills.li1에 2,050ms → 26ms (98.7%) 명시
7c51cf2: 1,455ms → 26ms (98%)로 정정
75590b5: 2,050ms → 26ms (98.7%)로 되돌아감 (커밋 메시지에는 언급 없음)
```
2026-09-04에 1,455ms → 26ms로 다시 정정됨.

### 그 외

- `header.tagline`: `백엔드 개발자 | AI를 활용한 업무 자동화` → `Backend Engineer | AI 활용 개발·업무 자동화` (`4cb6834`).
- 기술스택 6항목 → 5항목(`4cb6834`) → Backend / DB / Infra & Tools / AI 4항목(`8fd04b8`). `Spring Data JPA`를 `JPA`로 줄이고 `Spring Cloud Gateway` 인쇄 줄바꿈 방지(`75590b5`).
- `certs.c2/c3`: SQLD·정보처리기사 응시 일정 갱신 (`4cb6834`).
- `projects.p4.meta`: `PO · Backend` → `Backend · PO` (`4cb6834`).
- `projects.p1.date`: `2026.06 – 진행중` → `2026.06 – 07`, meta의 `(기획·설계)` 제거 (`ba5197e`).
- variant 경로 정규식이 `/backend/index.html`, `/ai/index.html`도 인식하도록 수정, 모바일 hero 영역 넘침 수정 (`ce7f028`).

**변경 이유**
세부 이유는 커밋에 기록 없음.

---

## 2026-07-23 — 포지션별 경로(`/backend`, `/ai`) 및 문구 조정

- `?v=` 쿼리 파라미터 대신 `/dev-gina/backend/`, `/dev-gina/ai/` 경로로도 접근 가능하도록 추가 (주소창이 쿼리 형태로 안 바뀌게 리다이렉트 대신 동일 페이지 복사본으로 처리).
- ai 포지션 태그라인을 "AI Agent 엔지니어 | LLM·에이전트 기반 자동화 파이프라인 설계"로 조정 (기존 "백엔드 개발자" 접두 제거).
- ai variant의 프로젝트/역량 노출 순서를 master와 동일하게 통일.
- backend/ai 태그라인 문구가 길어져 줄바꿈되던 문제 수정 (헤더 영역 폭 유연화).

---

## 2026-07-23 — 포지션별 프로젝트/역량 노출 순서 (`?v=` variant)

- Projects·핵심역량 항목을 `index.html` 하드코딩 대신 `app.js`의 `PROJECT_ORDER`/`SKILLS_ORDER` 배열로 렌더링하도록 변경.
- URL에 `?v=backend` / `?v=ai`를 붙이면 해당 포지션에 맞춘 순서로 노출 (기본값은 `master`, 기존 순서와 동일).
- 화면판·인쇄판이 같은 데이터로 렌더링되어 항상 순서가 일치.

---

## 2026-07-22 — 출력 이력서 학력/Tech 정렬 보정

- 명지전문대학 학력 설명에 BCIT 연계 복수 디플로마를 추가.
  - `정보통신과 (3년제) · BCIT 연계 복수 디플로마: Diploma of Technology, Computer Systems Technology`
  - 영문도 `Dual diploma with BCIT: Diploma of Technology, Computer Systems Technology`로 동기화.
- 출력 전용 이력서의 `Tech`/`Link` 행을 라벨 칸과 본문 칸으로 분리.
  - `Tech`, `Link` 라벨만 오른쪽 정렬.
  - 본문은 왼쪽 정렬되어 줄바꿈 시 `Java`와 `Docker` 시작 위치가 같은 칸에 맞도록 조정.

---

## 2026-07-20 — 기술스택 재배치 · AI/Search 항목 실증 교체

### 배치 순서 (stack.li1-9)

**변경 전**
```
1 Backend  2 Messaging  3 AI · Search  4 Database
5 Infra    6 Performance 7 Security
8 Tools
```

**변경 후**
```
1 Backend      2 Messaging   3 Performance  4 Security
5 AI · Search  6 Database    7 Infra        8 Tools
9 AI Engineering (신규)
```

**변경 이유**
사용자 요청 문구 순서(Backend→Messaging→Performance→Security→AI/Search→Database→Infra)에 맞춰 재배치. `Tools`는 요청 목록에 없어 그대로 유지, 맨 뒤 유지.

### AI · Search (stack.li5)

**변경 전**
```
AI · Search — Spring AI · Elasticsearch
· 추천 로그 수집 파이프라인 구현
· Spring AI 기반 기능 개발 경험
· 벡터 합성은 AI팀 협업
```

**변경 후**
```
AI · Search — Elasticsearch
· 유저 행동 벡터(선호·장바구니·최근) 가중합·코사인 유사도 기반 추천 로직 구현
· Elasticsearch kNN 검색 연동, 콜드스타트 정책 설계
· 임베딩 생성은 AI팀 협업
```

**변경 이유**
"Spring AI 기반 기능 개발 경험" 문구에 근거 없음. `beadv5_1_HeadbuttingDinosaur_BE_ai` 모듈 코드(`RecommendationService.java`, `VectorService.java`) 직접 검토 결과 Spring AI 의존성 자체가 없고, 실제 구현은 Elasticsearch kNN + 자체 가중치 벡터합·코사인 유사도 로직 + 콜드스타트 정책. 근거 있는 실제 코드로 교체.

### AI Engineering (stack.li9, 신규)

**변경 후**
```
AI Engineering — Python · MCP · LLM
· Slack·Claude Code 로그 자동 요약→엔티티화, MCP 서버로 실시간 지식 조회 (Hermes)
· KOSPI/KOSDAQ 시세·공시 자동 수집→스크리닝→Slack 브리핑 자동화 (KRX 모닝 브리핑)
· 증분 처리·LLM 응답 캐싱으로 API 비용·처리 시간 최소화
```

**변경 이유**
Projects 섹션에 이미 있던 Hermes Knowledge Engine·KRX 모닝 브리핑 개인 프로젝트의 LLM/MCP 실무 경험이 기술스택에 반영 안 돼 있었음. 신규 카테고리로 분리 추가.

---

## 2026-07-20 — 기술스택 · 핵심역량 재구성

### 핵심역량 (skills.li1-4)

**변경 전**
```
list 조회 p95 98.7% 개선 (2,050ms → 26ms) — k6 기반 성능 측정·캐싱 설계로 검증
Kafka 기반 이벤트 정합성 설계 — Outbox·Consumer 멱등성, 정합성·처리량 요구를 분리한 별도 파이프라인
AI 레버리지 — 설계·검증은 직접 수행하고 구현·테스트 자동화에 AI를 활용해 개발 생산성을 높입니다
운영 시스템 개발·유지보수 경력 1년 5개월, 두 프로젝트 설계 문서 원저자로 지목 (문서 기반 협업)
```

**변경 후**
```
list 조회 p95 98.7% 개선 (2,050ms → 26ms)
— k6 기반 성능 측정과 캐싱 설계로 검증

Kafka 이벤트 정합성 설계
— Outbox · Consumer 멱등성, 정합성·처리량 요구를 분리한 이벤트 채널

운영 시스템 개발 및 유지보수 (1년 5개월)
— 공공·연구기관 시스템 7종 개발 및 운영

AI를 활용한 구현·테스트 자동화
— 설계와 검증은 직접 수행, 구현 생산성 향상
```

**변경 이유**
한 줄에 성과와 근거가 뒤섞여 있어 스캔 속도가 느렸음. 성과(굵게) 1줄 + 근거 1줄로 분리하고 문장 길이를 통일해, 채용담당자가 5~15초 안에 대표 성과를 파악하도록 함. 4개 항목을 성과 크기 순으로 재배열.

### 기술스택 (stack.li1-8)

**변경 전**
```
Backend — Java, Spring Boot, JPA, REST API
Messaging — Apache Kafka (Outbox · Consumer 멱등성 · acks=0 fire-and-forget)
AI · Search — Spring AI, Caffeine Cache, Elasticsearch (kNN 추천은 AI팀 협업)
Database — PostgreSQL, MariaDB, MyBatis
Infra — Docker, k3s, AWS EC2, Spring Cloud Gateway, Eureka, MSA, Hexagonal
Performance — k6 기반 부하 테스트·병목 분석
Security — JWT, Refresh Token Rotation, Internal API 가드
Tools — Git/GitHub, eGovFrame
```

**변경 후**
```
Backend — Java, Spring Boot, JPA, REST API
  · Spring Boot 기반 REST API 개발
  · 공공 SI 실무 1년 5개월
  · MSA 기반 프로젝트 2건 수행

Messaging — Apache Kafka
  · Outbox 패턴 적용
  · Consumer 멱등성 구현
  · 정합성과 처리량 요구를 분리한 이벤트 채널 설계

AI · Search — Elasticsearch
  · 추천 로그 수집 파이프라인 단독 설계·구현
  · 벡터 합성·kNN 추천은 AI팀 협업

Database — PostgreSQL, MariaDB, MyBatis
  · 공공 SI 운영 (MariaDB)
  · MSA 프로젝트 데이터 모델링 (PostgreSQL)

Infra — Docker, k3s, AWS EC2, Spring Cloud Gateway, Eureka
  · 프로젝트 배포·운영 환경 구성 및 활용 경험

Performance — Caffeine Cache, k6
  · list/detail 캐싱 확장, EventCacheEvictor로 캐시 정합성 사이클 구현
  · k6 부하 테스트 인프라 1인 구축 (VU 400 / 약 370 RPS 무중단)
  · list 조회 p95 2,050ms → 26ms (98.7% 개선)

Security — JWT
  · Refresh Token Rotation 구현
  · 탈취 감지
  · Gateway 단일 검증

Tools — Git/GitHub, eGovFrame
  · 정부 표준프레임워크(eGovFrame) 기반 공공 SI 개발
```

**변경 이유**
"기술 나열"에서 "기술영역 → 사용 기술 → 실제 구현/설계/운영 경험" 구조로 전환. 숙련도(상/중/하, "가능", "익숙" 등 추상 표현) 전면 배제, 프로젝트·실무에서 확인 가능한 경험만 하위 불릿으로 명시. `Spring AI`는 실제 프로젝트에서 구현 범위를 특정할 근거가 부족해 항목에서 제외(AI · Search는 Elasticsearch 기반 추천 로그 파이프라인으로 한정). EN 번역본(i18n.js `en` 블록)도 동일 구조로 동기화. 프린트 레이아웃(`style.css` `.pr-stack`, `.pr-skills`)에 중첩 리스트·서브텍스트 스타일 규칙 추가해 PDF 출력 시 깨지지 않도록 보정.
