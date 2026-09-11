# Android 앱 Google Play 출시 준비 현황

> 대표님, 계정 소유자, 개발팀이 같은 체크리스트로 출시를 준비하기 위한 운영 문서입니다.
> 실제 비밀번호, 인증서, 서명키, 심사 계정 정보는 이 Wiki에 기록하지 않습니다.

- 최종 재확인: **2026-09-11 KST**
- 앱 이름: **팀밋**
- 운영 패키지: **`kr.co.teameet`**
- Alpha 패키지: **`kr.co.teameet.alpha`**
- 최소 Android: **Android 8 / API 26**
- 대상 Android: **Android 16 / API 36**
- 기준 브랜치: 개발 **`dev`**, 운영 **`main`**

## 1. 결론부터 보기

Android 앱과 푸시 알림의 코드 기반, Alpha 빌드, Play 등록용 문구·아이콘·정책 초안은 준비되어 있습니다. 현재는 **개발 초기 단계가 아니라 외부 계정과 운영 배포를 연결하고, Play가 서명한 앱을 실제 기기에서 검증한 뒤 심사를 요청하는 단계**입니다.

아직 Google Play에 제출할 수 있는 프로덕션 AAB는 없습니다. 가장 먼저 확인할 것은 Play Console 계정과 앱 소유권입니다.

### 현재 상태판

| 구분 | 상태 | 확인된 사실 | 다음 완료 조건 |
| --- | --- | --- | --- |
| Android 앱 기본 기능 | 🟢 완료 | WebView 셸, 로그인, 파일, 지도, 뒤로가기, 키보드, 오류 복구 구현 | Play 서명 빌드에서 재검증 |
| Android 알림 코드 | 🟢 구현 완료 | FCM HTTP v1 발송, 등록·해제, 설정 통합, 딥링크 구현 | 실제 기기 수신·탭 전체 검증 |
| Alpha Firebase/CI | 🟢 준비 | Alpha 공개 Firebase 변수 등록, 2026-09-11 CI 성공 | 최신 APK로 실기기 FCM 검증 |
| Play 등록 자료 | 🟡 일부 완료 | 아이콘, 기능 그래픽, 한국어 문구, 정책·심사 초안 있음 | 실제 앱 스크린샷과 대표 승인 |
| 실기기 QA | 🟡 일부 완료 | Samsung 일부 항목과 Pixel 에뮬레이터 검증 | FCM·업데이트·OEM 전체 매트릭스 |
| Play Console 계정/앱 | ⚪ 확인 필요 | 이 계정에는 Play Console 상태를 조회할 권한이 없음 | 계정 유형, 생성일, 앱 생성 여부 기록 |
| 운영 Firebase/서명 | 🔴 미등록 | GitHub `production` 환경에 Android 입력 없음 | 운영 Firebase와 업로드 키 등록 |
| 운영 `main` 반영 | 🔴 미완료 | 출시 준비 코드는 `dev`에 있고 `main`에는 없음 | 승인된 변경을 `main`으로 승격 |
| 운영 공개 URL | 🔴 일부 미배포 | 개인정보 URL 200, 계정 삭제·App Links URL 404 | 운영 배포 후 모두 정상 응답 |
| 서명된 AAB/Play 테스트 | 🔴 미시작 | 프로덕션 워크플로는 `dev`에만 존재 | `main`에서 AAB 생성 후 내부 테스트 업로드 |
| Play 심사/출시 | 🔴 미시작 | 내부 테스트와 정책 제출 전 | 모든 게이트 통과 후 심사 제출 |

### 지금 바로 할 일 6개

1. **대표님/계정 소유자:** Play Console 계정 유형, 생성일, 신원 인증 상태를 확인합니다.
2. **대표님/계정 소유자:** Play Console에 `kr.co.teameet` 앱이 있는지 확인하거나 생성합니다.
3. **대표님 + 개발팀:** 운영 Firebase 프로젝트와 접근 권한을 확정합니다.
4. **개발팀:** 업로드 키를 만들고 GitHub `production` 환경에 Firebase·서명 입력을 등록합니다.
5. **Play 계정 소유자 + 개발팀:** Play App Signing을 등록하고 앱 서명 SHA-256을 확보합니다.
6. **개발팀:** `dev → main` 승인·배포 후 AAB를 만들어 Play 내부 테스트를 시작합니다.

## 2. 대표님께 필요한 정보

아래 표를 먼저 채우면 개발팀이 중간에 계정 정보 때문에 멈추지 않고 진행할 수 있습니다. 민감한 실제 값은 Wiki가 아니라 해당 서비스와 회사의 비밀관리 수단에만 저장합니다.

| 필요한 정보/결정 | 어디에서 확인·준비 | 담당 권장 | Wiki에 남길 내용 | 완료 증거 |
| --- | --- | --- | --- | --- |
| Play 계정 유형 | Play Console → 개발자 계정 → 계정 세부정보/About you | 대표님/계정 소유자 | 조직/개인, 확인일 | 인증 완료 화면 또는 내부 기록 링크 |
| Play 계정 생성일 | Play Console 계정·결제 내역 | 계정 소유자 | 날짜만 | 확인자와 확인일 |
| Play 계정 소유자 | Play Console → 사용자 및 권한 | 대표님 | 담당자 이름/역할만 | Owner와 백업 관리자 지정 |
| D-U-N-S 번호 | Dun & Bradstreet 및 회사 서류 | 대표님/경영지원 | 보유/신청/불필요 상태만 | 조직 계정 검증 완료 |
| 법인 정보 | 사업자·법인 서류, Google Payments | 경영지원 | 승인 여부만 | 법인명·주소가 D&B/Payments와 일치 |
| 회사 웹사이트 | Play 개발자 프로필 | 대표님/개발팀 | `https://teameet.co.kr` | 소유권 검증 완료 |
| 공개 개발자명 | Play 개발자 프로필 | 대표님 | 최종 표시명 | 대표 승인 |
| 공개 고객지원 이메일/전화 | Play 개발자 프로필·스토어 등록정보 | 대표님/CS | 주소 자체는 공개 예정인 경우만 | 이메일·전화 OTP 검증 완료 |
| Google 연락용 이메일/전화 | Play 개발자 계정 | 계정 소유자 | 담당자만 | OTP 검증 완료 |
| 앱 무료/유료 정책 | Play 앱 생성 화면 | 대표님 | 무료/유료 | 앱 설정 저장 |
| 개인정보·Data safety 승인자 | 회사 내부 | 대표님/법무·개인정보 담당 | 담당자와 승인 상태 | 최종 체크리스트 승인 |
| 심사용 계정 담당자 | Play Console → App access | 운영/CS | 담당자와 유효기간만 | Google이 로그인 가능한 계정 등록 |
| 내부 테스트 참여자 | Play Console 테스트 트랙 | QA/운영 | 인원과 그룹명 | 초대·설치 확인 |
| 비공개 테스트 참여자 | Play Console 비공개 테스트 | 운영 | 인원과 시작일 | 적용 대상이면 12명 연속 14일 충족 |
| 첫 출시 범위 | 내부 출시 회의 | 대표님/제품 | 국가, 출시율, 목표일 | 서면 승인 |
| 출시 모니터링 담당자 | 내부 운영 | 대표님/개발/CS | 주·보조 담당자 | 연락망과 대응 시간 확정 |

### 계정 유형에 따른 일정 차이

- **조직 계정:** D-U-N-S 번호가 필요합니다. 없다면 발급에 최대 30일이 걸릴 수 있으므로 가장 먼저 확인합니다.
- **2023-11-13 이후 생성된 개인 계정:** 프로덕션 접근 신청 전에 테스터 최소 12명이 14일 연속 참여하는 비공개 테스트가 필요합니다.
- 계정 유형이나 생성일을 확인하기 전에는 출시일을 확정하지 않습니다.

## 3. 어디에 어떤 정보를 넣는가

Google과 GitHub 메뉴 이름은 개편될 수 있습니다. 메뉴가 다르면 아래의 **굵은 검색어**를 Play Console 검색에서 찾습니다.

### 3.1 Google Play Console

접속: [Google Play Console](https://play.google.com/console/)

| 위치 | 입력하거나 확인할 정보 | 누가 준비 | 보안/주의사항 |
| --- | --- | --- | --- |
| 개발자 계정 → About you/계정 세부정보 | 계정 유형, 법적 이름·주소, 연락처, 웹사이트, D-U-N-S | 대표님/계정 소유자 | D&B, Google Payments, 회사 서류의 이름·주소가 같아야 함 |
| 개발자 계정 → 사용자 및 권한 | Owner, 관리자, 개발자, 재무/CS 접근 | 계정 소유자 | 개인 계정 공유 금지, 사람별 권한 부여 |
| Home → Create app | 기본 언어, 앱 이름 `팀밋`, 앱/게임, 무료/유료, 지원 이메일 | 계정 소유자 | 패키지명은 첫 AAB 업로드 시 `kr.co.teameet`로 고정됨 |
| 앱 → **Main store listing** | 앱 이름, 짧은 설명, 상세 설명, 아이콘, 기능 그래픽, 스크린샷 | 제품/디자인/개발 | 구현되지 않은 기능, 순위, 과장 문구 금지 |
| 앱 → **App content → Privacy policy** | `https://teameet.co.kr/terms?document=privacy` | 개인정보 담당/개발 | 로그인 없이 열려야 함 |
| 앱 → **App content → Data safety** | 수집·공유 데이터, 목적, 필수/선택, 암호화, 삭제 | 개인정보 담당 + 개발 | 실제 AAB와 서버·SDK 기준으로 답변 |
| 앱 → **App content → Data deletion** | 앱 내 삭제 경로와 웹 삭제 URL | 개인정보 담당/개발 | 앱 `/my/settings/withdrawal`, 웹 `/account-deletion` |
| 앱 → **App content → App access** | 심사용 로그인 계정과 단계별 접근 설명 | 운영/CS | 비밀번호는 Play Console에만 입력 |
| 앱 → **App content → Ads** | 광고 포함 여부 | 대표님/제품 | 실제 런타임과 일치해야 함 |
| 앱 → **App content → Target audience** | 대상 연령과 아동 대상 여부 | 대표님/법무 | 현재 약관의 만 14세 미만 제한과 가입 동작 일치 확인 |
| 앱 → **App content → Content rating** | 커뮤니티, 채팅, 사용자 콘텐츠 등 설문 | 제품/법무 | 실제 노출 기능 기준으로 답변 |
| 앱 → App content의 기타 선언 | 뉴스, 정부기관, 금융 기능, 권한 등 해당 여부 | 제품/법무/개발 | 콘솔에 보이는 모든 미완료 항목 처리 |
| 앱 → **App integrity / Play App Signing** | 앱 서명키 정책, 업로드 인증서, Play 앱 서명 SHA-256 | 계정 소유자 + 개발 | 업로드 키와 Play 앱 서명키를 구분 |
| 앱 → **Internal testing** | AAB, 출시 노트, 테스터 그룹 | QA/개발 | 프로덕션 공개 전 먼저 사용 |
| 앱 → **Closed testing** | 테스터 그룹, 참여 링크, 피드백 | 운영/QA | 개인 신규 계정이면 12명·14일 조건 추적 |
| 앱 → **Pre-launch report / Android vitals** | 충돌, ANR, 호환성, 접근성 결과 | 개발/QA | 차단 문제를 해결한 뒤 심사 제출 |
| 앱 → **Production** | 국가, 출시율, 변경사항, 심사 제출 | 계정 소유자 | 최종 승인 전 실행 금지 |

### 3.2 Firebase Console과 Google Cloud

접속: [Firebase Console](https://console.firebase.google.com/)

운영과 Alpha는 반드시 별도 Firebase 프로젝트를 사용합니다.

| 위치 | 필요한 작업/정보 | 저장 위치 | 담당 |
| --- | --- | --- | --- |
| Firebase → Project settings → General | 운영 프로젝트 ID 확정 | GitHub Variable + 서버 Secret | 개발 |
| Firebase → Project settings → Your apps | Android 앱 `kr.co.teameet` 등록 | Firebase | 개발 |
| Firebase Android 앱 설정 | App ID, Web API Key, Sender ID | GitHub `production` Variables | 개발 |
| Google Cloud → APIs & Services | Firebase Cloud Messaging API 활성화 | Google Cloud | 개발 |
| Firebase/Google Cloud → Service accounts | FCM 전송 권한의 서비스 계정 생성 | GitHub `production` Secrets | 보안 관리자/개발 |
| IAM | 서비스 계정 최소 권한과 소유자 확인 | Google Cloud | 보안 관리자 |

Firebase의 프로젝트 ID·앱 ID·API Key·Sender ID는 앱 빌드용 공개 식별자입니다. 서비스 계정 이메일과 private key는 서버 발송용 비밀정보이며 Android 앱이나 Wiki에 넣지 않습니다.

### 3.3 GitHub 저장소

저장소: [kim-song-jun/matchup-sports-platform](https://github.com/kim-song-jun/matchup-sports-platform)

#### `production` 환경 Variables

위치: `Repository Settings → Environments → production → Environment variables`

| 이름 | 어디서 얻는가 | 용도 | 현재 상태 |
| --- | --- | --- | --- |
| `ANDROID_PRODUCTION_FIREBASE_PROJECT_ID` | Firebase Project settings | 앱의 운영 Firebase 프로젝트 | 미등록 |
| `ANDROID_PRODUCTION_FIREBASE_APP_ID` | Firebase Android app settings | 운영 Android 앱 식별 | 미등록 |
| `ANDROID_PRODUCTION_FIREBASE_API_KEY` | Firebase Android app settings | Firebase 클라이언트 설정 | 미등록 |
| `ANDROID_PRODUCTION_FIREBASE_SENDER_ID` | Firebase Project settings | FCM sender 식별 | 미등록 |
| `ANDROID_APP_LINKS_SHA256_CERT_FINGERPRINTS` | Play App Signing 화면 | 운영 도메인과 앱 연결 | 미등록 |

#### `production` 환경 Secrets

위치: `Repository Settings → Environments → production → Environment secrets`

| 이름 | 어디서 얻는가 | 용도 | 현재 상태 |
| --- | --- | --- | --- |
| `ANDROID_RELEASE_KEYSTORE_BASE64` | 개발팀이 만든 업로드 keystore | AAB 업로드 서명 | 미등록 |
| `ANDROID_RELEASE_KEYSTORE_PASSWORD` | 업로드 keystore 생성 시 | keystore 해제 | 미등록 |
| `ANDROID_RELEASE_KEY_ALIAS` | 업로드 keystore 생성 시 | 서명 key alias | 미등록 |
| `ANDROID_RELEASE_KEY_PASSWORD` | 업로드 key 생성 시 | signing key 해제 | 미등록 |
| `FIREBASE_PROJECT_ID` | 운영 Firebase | API의 FCM 전송 대상 | 미등록 |
| `FIREBASE_CLIENT_EMAIL` | FCM 서비스 계정 | OAuth/FCM 인증 | 미등록 |
| `FIREBASE_PRIVATE_KEY` | FCM 서비스 계정 | OAuth 서명 | 미등록 |

주의:

- 실제 secret 값, JSON 키, keystore, 비밀번호는 Wiki·이슈·PR·채팅에 붙이지 않습니다.
- 업로드 keystore 원본은 GitHub 밖의 접근 통제된 장소 두 곳에 백업하고 복구 책임자를 정합니다.
- GitHub `production` 환경에는 required reviewer를 두어 AAB 생성과 운영 배포를 승인 후 실행합니다.

#### Actions에서 실행할 워크플로

| 위치 | 언제 실행 | 결과물 |
| --- | --- | --- |
| Actions → Android Alpha | `dev` 변경 검증 | 테스트와 Alpha APK |
| Actions → Android Production Bundle → Run workflow | 출시 후보가 `main`에 있고 입력이 모두 등록된 뒤 | 서명된 AAB와 SHA-256 |
| Actions → Production Deploy | `main` 승격 및 운영 승인 후 | 운영 웹/API와 공개 URL 배포 |

`Android Production Bundle`은 안전상 `main` 이외 브랜치에서는 실패하고 Play Console에 자동 업로드하지 않습니다. 사람이 결과를 검증한 뒤 Play 내부 테스트에 올립니다.

### 3.4 운영 도메인

| URL | Play에서 쓰는 곳 | 2026-09-11 상태 | 필요한 조치 |
| --- | --- | --- | --- |
| `https://teameet.co.kr/terms?document=privacy` | Privacy policy, Data safety | 🟢 HTTP 200 | 내용 최종 법무 확인 |
| `https://teameet.co.kr/account-deletion` | Data deletion | 🔴 HTTP 404 | Android 준비 변경을 `main` 배포 |
| `https://teameet.co.kr/.well-known/assetlinks.json` | Verified App Links | 🔴 HTTP 404 | Play 서명 SHA-256 등록 후 `main` 배포 |

App Links 응답은 HTTPS 200, `application/json`, 정확한 패키지명과 Play 앱 서명 SHA-256을 포함해야 하며 검증을 깨는 redirect가 없어야 합니다.

### 3.5 회사 내부에서만 관리할 정보

다음 값은 GitHub Wiki에 쓰지 않습니다.

- Play Console Owner 계정의 비밀번호와 복구 코드
- Google 심사용 계정의 이메일·비밀번호
- 서비스 계정 JSON과 private key
- 업로드 keystore 원본과 모든 비밀번호
- 테스터 개인 이메일 목록
- 신분증, 사업자·법인 증빙 원본
- D-U-N-S 전체 번호가 내부 보안정보로 분류된 경우 그 실제 값

Wiki에는 담당자, 상태, 확인일, 비밀관리 문서의 내부 링크만 남깁니다.

## 4. 준비된 Play 등록 자료

개발 저장소 `dev` 브랜치에 아래 초안이 있습니다.

| 항목 | 현재 내용/위치 | 상태 | 남은 확인 |
| --- | --- | --- | --- |
| 앱 이름 | `팀밋` | 🟢 초안 완료 | 대표 승인 |
| 짧은 설명 | `내 주변 스포츠 매치, 팀, 대회, 레슨과 시설을 한곳에서 찾아보세요.` | 🟢 초안 완료 | 대표·마케팅 승인 |
| 상세 설명 | `apps/v1_android/play/listing/ko-KR/full-description.txt` | 🟢 초안 완료 | 실제 기능과 최종 대조 |
| 출시 노트 | `apps/v1_android/play/listing/ko-KR/release-notes.txt` | 🟢 초안 완료 | 최종 AAB 기준 갱신 |
| Play 아이콘 | 512×512 PNG | 🟢 파일 준비 | 기기 마스크/대표 승인 |
| 기능 그래픽 | 1024×500 PNG | 🟢 파일 준비 | 대표 승인 |
| Data safety | `apps/v1_android/play/data-safety.md` | 🟡 구현 감사 초안 | 법무·제품·SDK 최종 확인 |
| 심사 접근 안내 | `apps/v1_android/play/reviewer-access.md` | 🟡 절차 초안 | 실제 심사 계정 입력 |
| 실제 앱 스크린샷 | 아직 없음 | 🔴 필요 | Play 서명 또는 동등한 빌드에서 촬영 |

권장 스크린샷은 개인정보와 테스트 흔적이 없는 실제 앱 화면으로 준비합니다.

1. 홈과 추천 매치
2. 매치 또는 대회 상세와 신청 흐름
3. 팀/커뮤니티 흐름
4. 채팅과 알림 설정

## 5. 지금까지 진행한 내용

### 진행 타임라인

| 날짜 | 완료 내용 | 남긴 결과 |
| --- | --- | --- |
| 2026-08-28 | Android 전용 WebView 셸과 FCM 기반 구축 | 앱 ID·환경 분리, API 36, 알림 등록/해제, Alpha CI |
| 2026-08-29 | Samsung 실기기 일부 점검과 인셋·재진입·알림 진단 보강 | Pretendard 통과, 하단 UI·재진입 문제 수정, 개인정보 안전 로그 |
| 2026-08-31 | Play 출시 준비 기능 구현 | 서명 AAB 워크플로, App Links, 계정 삭제, 개인정보 v1.2, Play 자산·체크리스트 |
| 2026-09-01~02 | 앱 안정성·브랜드·한국어 UX 보강 | 파일 선택, renderer 복구, 지도 allowlist, 아이콘·테마·Kakao 로그인 정리 |
| 2026-09-03 | Play 정책 항목 2~6 강화 | 탈퇴 시 push 정리, Data safety 문구, 정책 자동 검사 |
| 2026-09-09 | Android 알림 설정 통합 | 중복 안내 제거, 설정 복구, 실제 카테고리 4개와 서버 동작 통일 |
| 2026-09-11 | 서버 FCM 전송을 HTTP v1로 정리 | OAuth 토큰·실패 분류·환경 차단 구현, API 테스트 44개 통과, Alpha CI 성공 |

### 검증된 범위

- Android Alpha 테스트·빌드가 GitHub Actions에서 성공했습니다.
- 최신 확인 CI: [Android Alpha run 34565292770](https://github.com/kim-song-jun/matchup-sports-platform/actions/runs/34565292770)
- Alpha Firebase 공개 식별자 4종은 GitHub repository variables에 등록돼 있습니다.
- Android 16/API 36과 16 KB page alignment 검사 계약이 있습니다.
- Pixel API 33/API 36 에뮬레이터에서 UI, 회전, 키보드, 권한 기본 상태, 명시적 딥링크 일부를 검증했습니다.
- Samsung SM-A325N Android 13에서 일부 UI와 폰트 항목을 검증했습니다.
- 개인정보 처리방침, 계정 삭제 흐름, push identifier 정리와 정책 검사 코드가 있습니다.

### 아직 검증 완료로 보면 안 되는 범위

- 실제 Alpha 계정으로 foreground/background/완전 종료 FCM 수신
- 알림 탭 후 정확한 문의·매치 화면 이동
- token refresh, 로그아웃 revoke, 재로그인 등록
- 두 기기 동시 발송과 Alpha/운영 분리
- Play에서 서명된 앱의 신규 설치와 업데이트 보존
- Samsung 외 추가 제조사, foldable, multi-window
- Play 사전 출시 보고서

## 6. 앞으로의 단계별 실행 계획

### Phase 1 — 계정과 소유권 확정

| 작업 | 위치 | 담당 | 완료 증거 | 상태 |
| --- | --- | --- | --- | --- |
| Play 계정 유형·생성일 확인 | Play Console 개발자 계정 | 계정 소유자 | 확인일 기록 | 확인 필요 |
| 조직 정보/D-U-N-S/Payments 검증 | D&B, Google Payments, Play | 대표님/경영지원 | Play 인증 완료 | 확인 필요 |
| `kr.co.teameet` 앱 생성 | Play Console | 계정 소유자 | 앱 Dashboard URL | 확인 필요 |
| 개발·QA 사용자 권한 부여 | Play 사용자 및 권한 | 계정 소유자 | 역할별 접근 확인 | 확인 필요 |

### Phase 2 — 운영 Firebase와 서명 준비

| 작업 | 위치 | 담당 | 완료 증거 | 상태 |
| --- | --- | --- | --- | --- |
| 운영 Firebase 프로젝트 생성 | Firebase Console | 개발 | 프로젝트 ID 기록 | 미완료 |
| `kr.co.teameet` Firebase 앱 등록 | Firebase Console | 개발 | 앱 설정 확인 | 미완료 |
| FCM HTTP v1 서비스 계정 준비 | Google Cloud | 개발/보안 | 권한과 send smoke | 미완료 |
| 업로드 keystore 생성·2중 백업 | 보안 저장소 | 개발/보안 | 백업 소유자 기록 | 미완료 |
| Play App Signing 등록 | Play App integrity | 계정 소유자/개발 | Play 앱 서명 SHA-256 | 미완료 |
| GitHub production 입력 등록 | GitHub Environment | 개발/보안 | 이름 기준 등록 확인 | 미완료 |

### Phase 3 — 운영 반영과 첫 AAB

| 작업 | 위치 | 담당 | 완료 증거 | 상태 |
| --- | --- | --- | --- | --- |
| 출시 후보와 버전 확정 | `dev`, release record | 제품/개발 | 승인된 commit, versionCode/name | 미완료 |
| Android 준비 변경을 `main` 승격 | GitHub PR | 대표 승인/개발 | merge commit | 미완료 |
| 운영 웹/API 배포 | Production Deploy | 개발/승인자 | 배포 run과 commit SHA | 미완료 |
| 개인정보·삭제·App Links URL 점검 | 운영 도메인 | 개발/QA | HTTP·본문 검사 기록 | 미완료 |
| 프로덕션 AAB 생성 | Android Production Bundle | 개발/승인자 | AAB SHA-256과 Actions URL | 미완료 |
| AAB 서명·권한·기기 지원 검사 | bundletool/Play | 개발/QA | 검사 결과 | 미완료 |

### Phase 4 — Play 내부 테스트와 실기기 QA

| 작업 | 위치 | 담당 | 완료 증거 | 상태 |
| --- | --- | --- | --- | --- |
| AAB 내부 테스트 업로드 | Play Internal testing | 개발/QA | release/build ID | 미완료 |
| Samsung·기본 Android 설치 | Play 참여 링크 | QA | 기기·OS·빌드 기록 | 미완료 |
| 필수 QA 매트릭스 실행 | 실제 기기 | QA/개발 | 처리 M/N과 결과 | 미완료 |
| Play 사전 출시 보고서 확인 | Play Console | QA/개발 | 차단 이슈 0 | 미완료 |
| 실제 화면 스크린샷 촬영 | 테스트 빌드 | 디자인/QA | 승인된 이미지 세트 | 미완료 |

### Phase 5 — 정책·스토어 등록정보 완료

| 작업 | 위치 | 담당 | 완료 증거 | 상태 |
| --- | --- | --- | --- | --- |
| 스토어 문구·그래픽 승인 | Main store listing | 대표님/제품 | 최종 미리보기 승인 | 일부 완료 |
| Privacy policy 등록 | App content | 개인정보 담당 | URL 검증 | 일부 완료 |
| Data safety 작성 | App content | 개인정보 담당/개발 | 제출본 export/확인 | 미완료 |
| Data deletion 작성 | App content | 개인정보 담당/개발 | 앱/웹 경로 검증 | 미완료 |
| App access 등록 | App content | 운영/CS | 로그인 검증 | 미완료 |
| 연령·광고·등급·기타 설문 | App content | 제품/법무 | 미완료 항목 0 | 미완료 |

### Phase 6 — 비공개 테스트 또는 프로덕션 심사

| 조건/작업 | 위치 | 담당 | 완료 증거 | 상태 |
| --- | --- | --- | --- | --- |
| 개인 신규 계정이면 12명·14일 비공개 테스트 | Closed testing | 운영/QA | 연속 참여 조건 충족 | 계정 확인 후 결정 |
| 프로덕션 접근 신청 | Play Dashboard | 계정 소유자 | 승인 | 조건부 |
| 최종 출시 승인 | 회사 release record | 대표님/제품/법무/QA/개발 | 승인자 기록 | 미완료 |
| 심사 제출 | Play Production | 계정 소유자 | 제출 시간·버전 | 미완료 |
| 점진 출시 | Play Production | 계정 소유자 | 출시율·모니터링 담당 | 미완료 |

## 7. 실기기 필수 QA 체크리스트

| 영역 | 확인 시나리오 | 최소 기기 | 완료 기준 |
| --- | --- | --- | --- |
| 설치/업데이트 | 신규 설치, Play 업데이트, 재설치 | Samsung + 기본 Android | 로그인·앱 데이터·알림 동의 보존 여부 기록 |
| 알림 권한 | 최초 허용, 거부, 설정에서 재허용 | Android 13+ | 거부해도 앱 사용 가능, 재허용 후 등록 |
| FCM 수신 | foreground, background, 완전 종료 | 2개 기기 | 각 상태에서 실제 수신 증거 |
| 딥링크 | 문의·매치 등 알림 탭 | 2개 기기 | 정확한 canonical 화면 열림 |
| 토큰 수명주기 | 갱신, 로그아웃, 재로그인, opt-out | 2개 기기 | 서버 등록/해제와 로컬 동의 일치 |
| 환경 분리 | Alpha token에 운영 발송 시도 | Alpha + 운영 | 교차 발송 0 |
| 파일 | 사진 선택, 다중 선택, 다운로드, 열기 | Samsung + 기본 Android | 권한 과다 요청 없이 성공 |
| 지도 | Kakao/Naver/TMAP 설치·미설치 | Samsung | 올바른 앱/스토어 fallback |
| WebView | 뒤로가기, 재실행, process recreate, 오류 복구 | 2개 기기 | 현재 경로와 안전 경계 보존 |
| 화면 | 세로/가로, 키보드, 3-button/gesture nav | 2개 기기 | 겹침·잘림·입력 손실 없음 |
| 호환성 | Samsung, stock Android, 가능하면 foldable/multi-window | 최소 2종 | 차단 문제 없음 또는 예외 승인 기록 |

## 8. 출시 완료 기준

아래가 모두 충족돼야 “Android 배포 준비 완료”입니다.

- [ ] Play 개발자 계정 유형·생성일·신원 인증 확인
- [ ] `kr.co.teameet` Play 앱과 소유자 확인
- [ ] 운영 Firebase·FCM 서비스 계정 연결
- [ ] 업로드 키 백업과 Play App Signing 완료
- [ ] GitHub `production` Variables/Secrets 등록
- [ ] Android 출시 코드가 `main`에 있고 운영 배포 완료
- [ ] 개인정보, 계정 삭제, App Links URL 정상
- [ ] 서명된 AAB와 checksum 생성
- [ ] Play 내부 테스트 업로드
- [ ] 실기기 필수 매트릭스 통과
- [ ] 스크린샷·스토어 등록정보 승인
- [ ] Data safety, 삭제, App access, 연령·광고·등급 설문 완료
- [ ] 사전 출시 보고서에 차단 문제 없음
- [ ] 필요한 경우 12명·14일 비공개 테스트와 production access 승인
- [ ] 대표·제품·개인정보·보안·QA·개발 최종 승인
- [ ] 출시율과 모니터링·장애 대응 담당자 확정

## 9. 출시 후 운영

첫 출시 후 최소 다음 항목을 모니터링합니다.

- Play Android vitals의 crash·ANR
- 인증과 WebView navigation 실패
- FCM 성공/실패, invalid token 해제
- 계정 삭제와 개인정보 문의
- 사용자 리뷰와 고객지원 문의량
- 첫 24시간, 72시간, 7일 상태 확인

문제가 생기면 이전 `versionCode`로 되돌려 업로드할 수 없습니다. 마지막 정상 코드에서 **더 높은 versionCode의 새 AAB**를 만들어 긴급 업데이트합니다.

## 10. 공식 자료와 개발 근거

### Google 공식 자료

- [Google Play 대상 API 수준 요구사항](https://developer.android.com/google/play/requirements/target-sdk?hl=ko)
- [Play Console 앱 생성 및 설정](https://support.google.com/googleplay/android-developer/answer/9859152?hl=ko)
- [개발자 계정 유형 선택](https://support.google.com/googleplay/android-developer/answer/13634885?hl=ko)
- [개발자 계정 생성에 필요한 정보](https://support.google.com/googleplay/android-developer/answer/13628312?hl=ko)
- [신규 개인 계정 테스트 요구사항](https://support.google.com/googleplay/android-developer/answer/14151465?hl=ko)
- [Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756?hl=ko)
- [Data safety 작성 안내](https://support.google.com/googleplay/android-developer/answer/10787469?hl=ko)
- [앱 계정 삭제 요구사항](https://support.google.com/googleplay/android-developer/answer/13327111?hl=ko)
- [스토어 미리보기 자산 요구사항](https://support.google.com/googleplay/android-developer/answer/9866151?hl=ko)
- [앱 출시 준비와 배포](https://support.google.com/googleplay/android-developer/answer/9859348?hl=ko)

### 저장소 근거

- [Android Play Console 상세 체크리스트](https://github.com/kim-song-jun/matchup-sports-platform/blob/dev/docs/ops/android-play-console-checklist.md)
- [Android 릴리스 운영 절차](https://github.com/kim-song-jun/matchup-sports-platform/blob/dev/docs/ops/android-release.md)
- [Android + FCM 설정](https://github.com/kim-song-jun/matchup-sports-platform/blob/dev/docs/ops/android-fcm-setup.md)
- [Task 156 Android 앱/FCM](https://github.com/kim-song-jun/matchup-sports-platform/blob/dev/.github/tasks/156-android-app-fcm-foundation.md)
- [Task 169 알림 설정 통합](https://github.com/kim-song-jun/matchup-sports-platform/blob/dev/.github/tasks/169-android-notification-control-unification.md)

---

## 문서 갱신 규칙

다음 상태가 바뀔 때 이 문서의 날짜, 상태판, 관련 체크박스를 함께 갱신합니다.

- Play 계정·앱 생성 또는 신원 인증
- Firebase·GitHub production 입력 등록
- `main` 승격과 운영 배포
- AAB 생성과 Play 업로드
- 테스트 시작·종료와 심사 결과
- 출시율 변경 또는 긴급 업데이트

실제 값 대신 **상태, 담당자, 확인일, 증거 링크**를 남기는 것을 원칙으로 합니다.
