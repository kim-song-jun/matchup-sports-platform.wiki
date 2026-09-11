# Android 앱 Google Play 출시 준비 현황

- 최종 확인: **2026-09-11**
- 대상 앱: **팀밋(Teameet)**
- 패키지명: **`kr.co.teameet`**

## 한눈에 보는 현재 상태

Android 앱의 기본 개발과 Play 출시용 코드 기반은 대부분 준비됐습니다. 다만 **Google Play에 실제로 올릴 수 있는 프로덕션 서명 앱은 아직 만들어지지 않았고**, Play Console 계정·앱 생성, 프로덕션 Firebase와 서명 정보, 실기기 테스트 등 외부 작업이 남아 있습니다.

현재는 “개발 시작 전” 단계가 아니라 **계정과 배포 환경을 연결하고 실제 기기에서 검증한 뒤 스토어 심사를 요청하는 단계**입니다.

해야 할 핵심 순서는 다음과 같습니다.

`Play Console 계정·앱 확정 → Play App Signing·Firebase·업로드 키 연결 → 프로덕션 배포 → 서명된 AAB 생성 → 내부 테스트 → 실기기/정책 검증 → 스토어 심사·점진 출시`

## 완료된 준비

- [x] Android 전용 앱 셸 구현
- [x] 운영 앱 ID `kr.co.teameet`, Alpha 앱 ID `kr.co.teameet.alpha` 분리
- [x] Android 16 / API 36 대응
- [x] Android 13 이상 알림 권한 처리
- [x] Firebase Cloud Messaging(FCM) 알림 등록·해제·딥링크 기반 구현
- [x] 웹 알림과 Android 알림을 함께 지원하는 서버 기반 구현
- [x] 로그인, 파일 선택·다운로드, 지도 앱 연결, 뒤로가기, 키보드 대응
- [x] 앱 아이콘, 기능 그래픽, 한국어 소개 문구, 출시 노트 초안
- [x] 개인정보 처리방침 Android/FCM 내용 보강
- [x] 계정 삭제 안내 페이지 구현
- [x] 프로덕션 AAB를 생성하는 GitHub Actions 워크플로 구현
- [x] Alpha Android CI 최근 실행 성공 확인(2026-09-09)

## 대표님 또는 계정 소유자가 준비할 것

### 1. Google Play Console 계정 확정

- [ ] 회사 명의라면 **조직 계정**으로 사용할지 확정
- [ ] 조직 계정에 필요한 **D-U-N-S 번호** 준비
- [ ] 법인명, 법인 주소, 대표 연락처, 개발자 공개 이메일·전화번호 확정
- [ ] Play Console 개발자 신원 인증과 결제 프로필 완료
- [ ] Play Console에서 팀밋 앱 생성 및 패키지명 `kr.co.teameet` 사용 가능 여부 확인
- [ ] 계정 유형과 생성일 기록

개인 계정이면서 2023-11-13 이후 만들어진 계정이면, 프로덕션 출시 권한을 받기 전에 **테스터 12명 이상이 14일 동안 계속 참여하는 비공개 테스트**가 필요할 수 있습니다. 조직 계정은 D-U-N-S 확인에 시간이 걸릴 수 있으므로 계정 준비를 가장 먼저 시작하는 편이 안전합니다.

### 2. 앱 정보와 정책 승인

- [ ] 스토어에 표시할 개발자명과 고객지원 연락처 승인
- [ ] 앱 이름, 짧은 소개, 상세 소개, 아이콘, 기능 그래픽 최종 승인
- [ ] 실제 앱 화면 스크린샷 4장 내외 최종 승인
- [ ] 개인정보 처리방침과 Data safety 답변을 제품·법무 관점에서 승인
- [ ] 이용 연령, 광고 포함 여부, 콘텐츠 등급, 금융 기능 여부 등 Play Console 질문 답변
- [ ] Google 심사용 로그인 계정 또는 안전한 검토 방법 지정

심사용 계정 비밀번호, 서명키 비밀번호 같은 비밀정보는 이 위키에 적지 않습니다.

### 3. 출시 의사결정

- [ ] 내부 테스트 참여자 지정
- [ ] 비공개 테스트가 필요하면 최소 12명 이상의 안정적인 테스터 모집
- [ ] 첫 출시 범위와 출시일 결정
- [ ] 한 번에 전체 공개할지, 일부 사용자부터 점진적으로 공개할지 결정
- [ ] 출시 후 장애·문의 모니터링 담당자 지정

## 개발팀이 남은 작업

### A. 프로덕션 계정과 서명 연결

- [ ] 운영 전용 Firebase 프로젝트와 Android 앱 생성
- [ ] 운영 Firebase 공개 식별자와 서버 인증정보 등록
- [ ] 업로드 키 생성 및 별도 보안 백업 2개 보관
- [ ] GitHub `production` 환경에 Android Firebase·서명 변수와 secret 등록
- [ ] Play App Signing 등록
- [ ] Play에서 발급된 앱 서명 인증서 SHA-256 기록

2026-09-11 확인 기준으로 GitHub `production` 환경에는 Android 프로덕션 빌드에 필요한 변수와 secret이 아직 등록되지 않았습니다.

### B. 프로덕션 코드와 도메인 준비

- [ ] Android 출시 준비 변경을 `dev`에서 검증 후 `main`으로 승격
- [ ] `https://teameet.co.kr/account-deletion` 공개 배포
- [ ] Play 앱 서명 인증서를 사용해 `https://teameet.co.kr/.well-known/assetlinks.json` 공개
- [ ] 개인정보 처리방침 URL과 계정 삭제 URL을 로그인 없이 재검증

2026-09-11 실측 결과:

- 개인정보 처리방침: 운영 URL 응답 정상
- 운영 계정 삭제 페이지: `404` — 아직 운영 배포 필요
- 운영 App Links 파일: `404` — Play App Signing 연결 후 배포 필요
- Alpha 계정 삭제 페이지: 응답 정상
- Alpha App Links 파일: `503` — 안정적인 서명 지문이 없을 때 닫히도록 설계된 현재 예상 상태

### C. 첫 Play 빌드와 테스트

- [ ] 출시 후보의 `versionCode`와 `versionName` 확정
- [ ] `main`에서 서명된 프로덕션 AAB 생성
- [ ] AAB 파일 체크섬과 빌드 커밋 기록
- [ ] Play Console 내부 테스트 트랙에 최초 업로드
- [ ] Play가 서명한 앱을 실제 Samsung 기기와 기본 Android 기기에 설치
- [ ] Play 사전 출시 보고서의 충돌, ANR, 접근성, 보안 문제 확인
- [ ] 최종 APK의 16 KB 페이지 정렬과 지원 기기 확인

### D. 실기기 필수 검증

- [ ] 새 설치에서 알림 허용·거부
- [ ] 앱 실행 중, 백그라운드, 완전 종료 상태의 FCM 수신
- [ ] 알림을 눌렀을 때 정확한 화면 이동
- [ ] 로그아웃 시 알림 토큰 해제
- [ ] 토큰 갱신과 여러 기기 동시 알림
- [ ] Alpha 기기가 운영 알림 대상에 섞이지 않는지 확인
- [ ] 파일 업로드·다운로드 및 열기
- [ ] 지도 앱 설치·미설치 흐름
- [ ] 화면 회전, 키보드, 뒤로가기, 앱 재실행
- [ ] Samsung과 기본 Android 기기 조합
- [ ] Play 업데이트 시 로그인·설치 식별자·알림 설정 보존

## Google Play 등록 순서

1. Play Console 개발자 계정과 앱을 생성합니다.
2. Play App Signing을 켜고 팀밋 앱 서명 인증서를 확보합니다.
3. 운영 Firebase와 GitHub 보호 환경에 필요한 값을 등록합니다.
4. 앱 서명 인증서로 App Links를 운영 도메인에 배포합니다.
5. Android 출시 변경을 검증하여 `main`에 반영합니다.
6. GitHub Actions에서 서명된 AAB를 생성합니다.
7. Play 내부 테스트에 업로드하고 실제 기기 검증을 완료합니다.
8. 스토어 문구, 그래픽, 스크린샷, Data safety, 콘텐츠 설문을 완료합니다.
9. 필요한 경우 12명·14일 비공개 테스트를 수행합니다.
10. 사전 출시 보고서와 최종 승인 후 심사를 요청합니다.
11. 승인 후 점진 출시하고 오류와 고객 문의를 모니터링합니다.

## 예상 일정에 영향을 주는 항목

정확한 출시일은 아래 항목을 확인하기 전에는 확정하기 어렵습니다.

- 조직 계정용 D-U-N-S 번호와 개발자 신원 인증 완료 여부
- 개인 계정의 12명·14일 비공개 테스트 적용 여부
- Google Play 앱 심사 기간
- Firebase·서명키 준비 시점
- 실기기 테스트에서 발견되는 문제 수
- 개인정보·Data safety 답변 승인 속도

계정과 D-U-N-S가 이미 준비되어 있고 비공개 테스트 의무가 없다면, 내부 준비와 검증을 먼저 마친 뒤 심사를 요청할 수 있습니다. 신규 개인 계정의 테스트 의무가 적용되면 **최소 14일의 테스트 기간**이 일정에 추가됩니다.

## 출시 완료 기준

아래 항목이 모두 충족되어야 “배포 준비 완료”로 봅니다.

- [ ] Play Console 계정·앱·신원 인증 완료
- [ ] 운영 Firebase와 업로드 키·Play App Signing 연결 완료
- [ ] 운영 계정 삭제·개인정보·App Links URL 정상
- [ ] 서명된 프로덕션 AAB 내부 테스트 업로드 완료
- [ ] 필수 실기기 시나리오 통과
- [ ] 스토어 정보와 정책 설문 완료
- [ ] 사전 출시 보고서의 차단 문제 없음
- [ ] 제품·개인정보·보안·QA·계정 소유자 최종 승인
- [ ] 출시 및 모니터링 담당자 확정

## 참고 자료

- [Google Play 대상 API 수준 요구사항](https://developer.android.com/google/play/requirements/target-sdk?hl=ko)
- [Play Console 앱 생성 및 설정](https://support.google.com/googleplay/android-developer/answer/9859152?hl=ko)
- [개발자 계정 유형 선택](https://support.google.com/googleplay/android-developer/answer/13634885?hl=ko)
- [개발자 계정 생성에 필요한 정보](https://support.google.com/googleplay/android-developer/answer/13628312?hl=ko)
- [신규 개인 계정 테스트 요구사항](https://support.google.com/googleplay/android-developer/answer/14151465?hl=ko)
- [앱 출시 준비와 배포](https://support.google.com/googleplay/android-developer/answer/9859348?hl=ko)
- [저장소의 상세 Play Console 체크리스트](https://github.com/kim-song-jun/matchup-sports-platform/blob/dev/docs/ops/android-play-console-checklist.md)
- [저장소의 Android 릴리스 운영 절차](https://github.com/kim-song-jun/matchup-sports-platform/blob/dev/docs/ops/android-release.md)

---

문서 갱신 원칙: 계정 생성, 서명된 AAB 생성, 내부 테스트 시작, 심사 제출 결과처럼 상태가 바뀔 때마다 날짜와 체크박스를 함께 갱신합니다.
