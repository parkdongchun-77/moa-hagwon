# 체크리스트 — 원장님 프리미엄 노출을 App Store·Google Play 결제로 전환

목표: 원장센터 프리미엄 노출 결제를 웹은 토스, 앱(iOS·Android)은 스토어 인앱결제로 둘 다 받는다.
상품 4개(1·3·6·12개월). 학부모 결제는 웹/앱에서 하지 않는다(학원 ↔ PG사 직접 계약).

## 0단계 — 결정 (사용자 승인 필요)
- [x] 가격 확정(2026-10-31 사용자): 1개월 33,000 / 3개월 88,000 / 6개월 165,000 / 12개월 295,000 (부가세 포함, 웹·앱 같은 가격)
- [x] 웹·앱 둘 다 결제 (2026-10-31 사용자 결정) — 웹 브라우저는 토스, 앱은 스토어
- [x] 앱 안에서는 웹 결제를 안내하거나 링크하지 않는다 (Apple·Google 규정). 지금 앱의 "moahagwon.com 에서 결제해 주세요" 문구 제거

## 1단계 — DB (운영 DB 적용은 사용자 승인 뒤)
- [x] (작성·검사 끝, 운영 적용 대기) premium_plans 에 1·3·6·12개월 4개 (code = 스토어 상품 ID 와 같게: premium_1m·premium_3m·premium_6m·premium_12m), 기존 30일·90일 active=false
- [x] (작성·검사 끝) payment_transactions 에 store_tx_id(유일), platform 열 — 같은 영수증 두 번 적립 방지
- [x] (작성·검사 끝) 노출 기간 연장 규칙 — extend_premium(academy, days), 서비스 키만 실행: 노출 중에 사면 premium_until 에서 이어 붙인다 (지금은 오늘부터 다시 계산해 남은 기간이 사라진다)
      → verify: 테스트 SQL — 신규/연장/만료 뒤 재시작/중복 영수증/권한 ALL PASS (한 트랜잭션 rollback, 운영 DB 변화 없음 확인)
      파일: C:\\Users\\user\\moa-fn\\sql\\2026-10-31-premium-store-iap.sql (+ _test.sql)
- [x] 운영 DB 적용 (2026-10-31 19:43, 사용자 승인) — 백업 /root/moa-backups/db-20261031-premium-iap/premium_tables.sql, 상품 4개 활성·30·90일 비활성, extend_premium 서비스 키만 실행 확인

## 2단계 — 영수증 확인 함수 (KBizV verify-credit-purchase 재사용)
- [x] (배포 2026-10-31) functions/verify-premium-purchase: {platform, sku, transactionId, academy_id} → Apple·Google 서버 조회 → 학원 소유자 확인 → 기간 적용
- [x] (사용자 10/31 20:31) 비밀값 넣기 — moa-repo/tools/set-iap-keys.ps1 실행. compose 연결·APPLE_BUNDLE_ID·ANDROID_PACKAGE_NAME 은 완료. 비밀값: APPLE_IAP_KEY_ID·ISSUER_ID·PRIVATE_KEY·BUNDLE_ID, PLAY_SERVICE_ACCOUNT, ANDROID_PACKAGE_NAME (사용자가 직접 입력)
      → verify: 키 없는 지금 가짜 영수증 → server_error(정상), 옛 상품 → unknown_product, 노출 기간 변화 없음. 키 넣은 뒤 가짜 영수증 → android·ios 모두 verification_failed 확인(스토어 인증 정상)

## 3단계 — 앱 화면 (index.html + capacitor)
- [x] @capgo/native-purchases 8.9.6 추가, native.js MoaNative.iapBuy (번들 빌드 확인)
- [x] 원장센터 요금제 버튼: 앱이면 스토어 결제 → 영수증 확인 함수, 웹 브라우저면 지금 토스 결제(tossPay) 그대로
- [x] iOS 앱에서 홍보·결제를 숨기던 분기(6곳)(renderPromoDash 의 isIosApp) 해제
- [x] 결제 중 버튼 중복 차단(_once), 실패 알림에 실제 오류 문구, 실패 알림에 실제 오류 문구 (KBizV 에서 겪은 문제)
- [x] 앱에서 웹 결제로 보내는 안내 문구 제거 (tossPay 의 "moahagwon.com 에서 결제해 주세요")
- [ ] 학부모용 토스 결제 코드(payTuition·지역화폐)는 쓰지 않으면 정리 — 원장 프리미엄 웹 결제는 유지
- [x] (배포) toss-payment: test 키면 프리미엄 판매 막음(web_payment_not_ready), 판매 중 상품만, 확정도 남은 기간에 이어 붙이도록 같은 규칙으로 고침
      → verify: 인라인 스크립트 문법 4개 OK, deno check OK. 앱 화면은 TestFlight·내부 테스트에서 확인

## 4단계 — 스토어 상품 등록 (사용자가 확인 버튼)
- [x] App Store Connect: 비갱신형 구독 4개 생성(현지화 ko, 판매 국가 한국, 1·3·6개월 가격). 12개월은 Apple 가격대에 297,000 이 없어 웹·앱 모두 295,000 으로 통일(사용자 결정, DB·Apple 반영). 남은 것: 심사 스크린샷 (기간제 이용권), 현지화 ko, 가격, 심사 스크린샷
- [x] Google Play: 일회성 상품 4개 생성(10/31 20:2x, 한국·원화, 12개월 295,000) — 4개 활성화 완료(사용자 요청, API, ACTIVE 확인), 가격, 활성화
- [ ] 라이선스 테스터·샌드박스 계정

## 5단계 — 빌드·테스트
- [ ] Android 1.1.3(13) AAB(Codemagic android-capacitor) → 내부 테스트 트랙, iOS 1.0.6 → Codemagic → TestFlight — iOS 1.0.6(21) TestFlight 업로드 완료, Android 1.1.3(13) 내부 테스트 트랙 업로드 완료(10/31 20:2x, play_internal_moa.py)
- [x] iOS 실제 테스트 결제로 premium_until·결제 내역 확인 (신규) — 10/31 20:42 성공. [ ] 연장·Android 는 남음

## 6단계 — 안내 문서
- [x] pricing.html: 4개 상품, 결제 수단을 "웹: 신용카드·계좌이체 / 앱: App Store·Google Play 인앱결제"로
- [x] refund.html: 웹 결제는 지금 규칙(일할 환불), 앱 결제는 Apple·Google 환불 정책. "1회 최고 88,000원" → 297,000원
- [ ] 토스 상점관리자에 최고 결제 금액 변경 알림이 필요한지 확인 (사용자)
- [x] terms.html 결제 조항 확인 — 바꿀 것 없음
- [ ] 첫 인앱 상품은 새 앱 버전과 함께 심사 제출 (iOS)


# 체크리스트 — 프리미엄 노출 자동 갱신 구독 전환 + 원장센터 프리미엄 카드 + 할인 배지 (2026-10-31 사용자 승인)

목표: 앱 결제를 기간제 이용권에서 자동 갱신 구독(1·3·6·12개월)으로 바꾸고, 원장센터 맨 위에 항상 보이는 프리미엄 카드(상태·연장/구독 관리·할인 배지)를 둔다.
웹(토스) 자동 결제는 토스 계약 뒤. 메인 화면 프리미엄 버튼은 제거 완료(2648fc9).

## A. 스토어 상품
- [x] (10/31) Apple: 구독 그룹 "프리미엄 노출"(22531599) + 자동 갱신 구독 4개(premium_sub_1m·3m·6m·12m, ONE_MONTH·THREE_MONTHS·SIX_MONTHS·ONE_YEAR), 현지화 ko, KOR 가격 33,000·88,000·165,000·295,000, 판매 국가 한국
- [x] (10/31) Google: 구독 premium_sub + 기본 요금제 m1·m3·m6·m12(자동 갱신), KR 원화 가격, 활성화
- [x] 오늘 만든 기간제 상품(premium_1m 등)은 판매 중단(Google INACTIVE, Apple 은 제출 안 함) — 구매자는 테스트 1건뿐
      → verify: Apple 4개 201·가격 KOR, Google m1·m3·m6·m12 ACTIVE 33,000·88,000·165,000·295,000

## B. DB (운영 적용은 승인 뒤)
- [x] (운영 적용 20:54, 백업 /root/moa-backups/db-20261031-premium-sub) premium_plans: 구독 상품 4개(code = Apple 상품 ID, google_base_plan 열 추가), 기간제 4개 active=false
- [x] payment_transactions: expires_at, original_tx_id, auto_renew 열 — 구독 한 건을 계속 추적
- [x] set_premium_until(academy, until) + cron moa-premium-sub-sync(20:20 UTC): 스토어가 알려 준 만료일까지 노출(지금 값보다 짧게 줄이지 않음), 서비스 키만
      → verify: rollback 테스트 ALL PASS 후 적용

## C. 서버 함수
- [x] (배포) verify-premium-purchase: 구독이면 Apple expiresDate·originalTransactionId / Google subscriptionsv2 expiryTime 으로 만료일 적용, 구독 승인(acknowledge)
- [x] (배포) premium-sub-sync(매일 cron): 활성 구독을 스토어에 다시 물어 갱신되면 만료일 연장, 해지·환불이면 그대로 만료되게 둔다 — 알림 서버(Pub/Sub) 없이 처리
      → verify: deno check OK, 가짜 구독 영수증 android·ios verification_failed, sync 키 없으면 forbidden·있으면 ok

## D. 앱·웹 화면
- [x] 원장센터 맨 위 "⭐ 프리미엄 노출" 카드: 노출 전 = 요금제 4개 + ⚡할인 배지(3개월 11%·6개월 17% 추천·12개월 26%), 노출 중 = "노출 중 · D-n" + 구독 관리/연장
- [x] 구독 안내 문구(자동 갱신·해지 방법), 이용약관·개인정보처리방침 링크, 구매 복원 버튼 (Apple 3.1.2)
- [x] 앱 결제 호출: productType subs, Android planIdentifier
      → verify: 인라인 스크립트 4개 OK, 번들 빌드 OK. TestFlight 화면은 남음

## E. 안내 문서
- [x] pricing.html·refund.html: 앱 결제는 자동 갱신 구독, 해지 방법(App Store·Google Play 구독 관리), 웹은 준비 중
- [x] App Store 설명에 이용약관(EULA) 링크 — 1.0.6 버전을 ASC 에 만들 때 넣는다 (11/05)

## F. 빌드·테스트·심사
- [ ] iOS 1.0.6 새 빌드(아직 심사 전), Android 1.1.4(14) 내부 트랙 — iOS 1.0.6(22) TestFlight 업로드, Android 1.1.4(14) 내부 트랙 업로드 완료(10/31 21:2x)
- [ ] (21:3x 실패 — 샌드박스 반영 대기 후 재시험) 샌드박스 구독 결제 → 노출 켜짐, 샌드박스 자동 갱신(5분 주기) 반영 확인 → 테스트 노출 되돌림
- [ ] 구독 심사 스크린샷(4개 업로드 완료 10/31) → 1.0.6 과 함께 심사 제출


## AdSense 가치 낮은 콘텐츠 대응 (2026-11-01)
- [x] 학원 페이지 a/*.html 3,692개(시군구 목록·허브 포함)에 noindex, follow 추가, tools/gen_pages.py 에도 반영
- [x] 지역/*.html 234개(허브 포함) noindex, follow 추가
- [x] robots.txt 에서 sitemap-a.xml 참조 제거, sitemap.xml 에서 /a/·/지역/ URL 제거
- [ ] 정보성 칼럼 25~30편 작성(목차 승인 후 5편씩)
- [ ] 칼럼 목록을 메뉴 앞쪽에 배치
- [ ] 새 글 색인 확인 후 AdSense 재검토 신청(2~4주 뒤)

## AdSense 칼럼 30편 (2026-11-01 사용자 승인 목차)

- [x] 1. 초등 저학년 첫 학원, 언제 무엇부터 보내야 할까
- [x] 2. 초등 고학년 수학학원, 진도형·심화형·문제풀이형 차이
- [x] 3. 중1 첫 시험 전에 학원을 바꿔야 할까: 판단 기준 5가지
- [x] 4. 고등 내신 학원과 수능 학원은 무엇이 다른가
- [x] 5. 영어학원 레벨테스트 결과 읽는 법
- [x] 6. 대형 학원과 소수정예 학원, 우리 아이에게 맞는 쪽은
- [x] 7. 학원 시범 수업(체험) 때 꼭 봐야 할 것
- [x] 8. 학원비는 누가 정할까: 교습비 등록과 게시 의무
- [x] 9. 학원 환불 기준 총정리
- [x] 10. 교재비·모의고사비·차량비, 학원비에 포함돼야 할까
- [x] 11. 학원비 연말정산: 교육비 세액공제
- [x] 12. 학원비 카드 결제와 현금영수증
- [x] 13. 형제 할인·장기 등록 할인, 계약 전에 확인할 것
- [x] 14. 우리 집 사교육비, 전국 평균과 비교하는 법
- [x] 15. 겨울방학 특강, 신청 전에 따져볼 4가지
- [x] 16. 여름방학 학원 스케줄 짜는 법
- [x] 17. 예비 중1 겨울방학 로드맵
- [x] 18. 예비 고1 겨울방학 로드맵
- [x] 19. 시험 4주 전 학원과 집공부 비율 정하기
- [x] 20. 이사 가기 전 새 동네 학원 알아보는 순서
- [x] 21. 학원 차량 안전 기준과 확인할 것
- [x] 22. 늦은 하원 귀갓길, 부모가 정해둘 약속 5가지
- [x] 23. 학원 수업 시간 제한: 지역별 교습 시간 규정
- [x] 24. 학원 끝나고 공부 습관, 숙제 관리하는 법
- [x] 25. 아이가 학원 가기 싫다고 할 때 확인할 신호
- [x] 26. 학원 설립과 교습소 개설 절차 한눈에 보기
- [x] 27. 학부모 상담 잘하는 학원의 공통점
- [x] 28. 학원 출결·수납 관리, 엑셀에서 벗어나는 법
- [x] 29. 학원 블로그·SNS 홍보, 할 것과 하지 말 것
- [x] 30. 개인정보 보호: 학원이 학생 정보를 다룰 때 지킬 것

- [x] (11/05) 구독 4개 174개 지역 가격 보완, iOS 1.0.6(22)+premium_sub_1m·12m 심사 제출
- [ ] 1.0.6 승인 뒤 premium_sub_3m·6m 심사 제출

---

# 원장님 프리미엄 노출 1개월 무료 체험 (2026-11-06 사용자 승인: 웹·앱 둘 다, 웹은 배너도)

목표: 처음 쓰는 원장님이 1개월 동안 무료로 프리미엄 노출을 써 보게 해서 원장 가입을 늘린다.
- 웹: 서버가 학원·원장마다 한 번 1개월(30일) 노출을 켠다(결제 없음). 검색 화면 배너 + 원장센터 버튼.
- 앱: 스토어의 첫 1개월 무료 체험(신규 구독자만). 앱 안에서는 웹 체험 버튼을 보이지 않는다(스토어 규정).

1. [x] 서버: 체험으로 시작한 스토어 구독은 결제 기록을 0원·meta.trial=true 로 남긴다 → verify: 함수 부팅·익명 401, 코드 검사
2. [x] DB: premium_trials(학원 1회·원장 1회) + start_premium_trial RPC → verify: 롤백 테스트(정상/중복/남의 학원/노출 중)
3. [x] 웹: 검색 화면 체험 배너(앱에선 숨김, 닫기 기억) + 원장센터 '1개월 무료 체험 시작' 버튼 → verify: 헤드리스로 화면 확인
4. [x] 학원별 페이지(/a/) 원장 안내 줄에 체험 문구
5. [x] Play: premium_sub 4개 요금제에 '1개월 무료 체험' 오퍼(신규 구독자) → verify: API 조회 ACTIVE
6. [x] Android 1.1.6: 결제 플러그인이 체험 오퍼를 먼저 고르게 + 앱 안내 문구 → verify: Codemagic 빌드, 내부 테스트
7. [x] iOS: 1.0.7 승인 뒤 구독 4개에 1개월 무료 체험 도입 오퍼(KOR)
8. [x] 원장님 전체 체험 안내 푸시 (5~7 뒤) → verify: 발송 결과

## 2026-12-28 폰 상태바·하단 버튼과 겹침 (사용자: "메인화면 위,아래가 핸드폰 키와 겹쳐져 있어서 클릭이 안돼")
- [x] 원인: viewport-fit=cover + Capacitor 8(targetSdk 36). WebView 140+ 에서는 화면이 시스템 바 밑까지 그려지는데 헤더·하단 바에 안전 영역 여백이 없었다.
- [x] index.html 에 --sat/--sab(Capacitor --safe-area-inset-* → env() 순) 로 header 위, botbar·body·봇 버튼·토스트 아래 여백. 브라우저에서 40/48px 넣었을 때 반영, 없을 때 0 확인. 커밋 8f3d9b0e.
- [ ] 스토어 앱은 Capacitor 가 www 를 묶어 가므로 android-capacitor·iOS 새 빌드가 있어야 반영. iOS(contentInset always)에서 위 여백이 두 번 생기지 않는지 실기기 확인.

## 2026-12-30 Play 위치 권한 선언 (기한 2027-01-28)
- 콘솔 앱 콘텐츠에 '위치 정보 액세스 권한' 선언이 주의 필요로 떠 있다. 기한이 지나면 선언할 때까지 업데이트를 출시할 수 없다.
- 근거 기능: 자녀 안심 위치 공유(30초마다 갱신) → '실시간 추적', 긴급 현재 위치 전송 → '일회성 위치 공유'.
- [x] 선언을 영어로 작성해 12/30 구글 검토로 전송(실시간 추적·일회성 위치 공유). 검토는 보통 7일 이내
- [ ] 검토 결과 확인

## 2027-01-01 iOS 1.0.10
- [x] Codemagic 1.0.10(28) 빌드 성공(3.2분), TestFlight 업로드 단계 성공
- [ ] TestFlight 실기기 확인(위 여백) → 심사 제출(사용자 확인 후)
