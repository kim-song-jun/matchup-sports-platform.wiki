# Android 앱 배포 기술 부록

> **2026-09-19 후속 안내:** 우선순위·담당·완료 기준은 [최신 출시 실행계획](Android-Google-Play-출시-실행계획)을 따릅니다. 아래 미등록·미배포·HTTP 상태는 2026-09-11 기준이며 실제 작업 전에 재확인하세요.

> 이 문서는 개발팀과 실제 배포 담당자를 위한 세부 정보입니다.
> 대표님은 [Google Play 출시 준비 현황](Android-App-Google-Play-출시-준비-현황)만 보셔도 됩니다.

- 마지막 확인: **2026-09-11**
- 운영 패키지: **`kr.co.teameet`**
- Alpha 패키지: **`kr.co.teameet.alpha`**
- Android 범위: **min SDK 26, target/compile SDK 36**
- 버전 기준: **versionCode 1, versionName 0.1.0**
- 개발 브랜치: **`dev`**
- 운영 브랜치: **`main`**

## 1. 기술 상태

| 항목 | 확인 결과 |
| --- | --- |
| 최신 Android 알림 변경 | 2026-09-11 FCM HTTP v1 발송 구현 |
| Alpha CI | [run 34565292770 성공](https://github.com/kim-song-jun/matchup-sports-platform/actions/runs/34565292770) |
| Alpha Firebase 공개 설정 | GitHub repository variables 4종 등록 |
| Android 출시 코드 | `dev` 포함, `main` 미포함 |
| Production AAB workflow | `dev` 포함, `main` 미포함 |
| GitHub production Android 입력 | 미등록 |
| Production AAB | 미생성 |
| Play-distributed build | 없음 |
| 전체 실기기 FCM 매트릭스 | 미완료 |

## 2. Play Console 입력 위치

메뉴 이름이 바뀌면 굵게 표시된 용어로 Console 검색을 사용합니다.

| 위치 | 입력/확인 | 담당 | 완료 증거 |
| --- | --- | --- | --- |
| Developer account → About you | 계정 유형, 법적 이름·주소, 연락처, 웹사이트, D-U-N-S | 계정 소유자/경영지원 | 인증 완료 화면 |
| Users and permissions | Owner, 개발, QA, 재무/CS 권한 | 계정 소유자 | 개인별 접근 확인 |
| Home → Create app | 언어, 팀밋, 앱/게임, 무료/유료, 지원 이메일 | 계정 소유자 | 앱 Dashboard URL |
| **Main store listing** | 앱 이름, 설명, 아이콘, 기능 그래픽, 스크린샷 | 제품/디자인 | 미리보기 승인 |
| **App content → Privacy policy** | `https://teameet.co.kr/terms?document=privacy` | 개인정보/개발 | 공개 URL 확인 |
| **App content → Data safety** | 수집·공유 데이터, 목적, 필수/선택, 암호화, 삭제 | 개인정보/개발 | 제출본 export |
| **App content → Data deletion** | 앱 내 삭제와 웹 삭제 경로 | 개인정보/개발 | 양쪽 경로 검증 |
| **App content → App access** | 심사용 계정과 접근 절차 | 운영/CS | 로그인 재검증 |
| App content → Ads | 광고 포함 여부 | 제품 | 런타임과 일치 |
| App content → Target audience | 대상 연령, 아동 대상 여부 | 제품/법무 | 약관·가입 동작 일치 |
| App content → Content rating | 커뮤니티, 채팅, 사용자 콘텐츠 설문 | 제품/법무 | 등급 발급 |
| App content 기타 항목 | 뉴스, 정부기관, 금융 기능, 권한 등 | 제품/법무/개발 | 미완료 항목 0 |
| **App integrity / Play App Signing** | 업로드 인증서, Play 앱 서명 SHA-256 | 계정 소유자/개발 | fingerprint 기록 |
| Internal testing | AAB, 출시 노트, 테스터 | 개발/QA | release/build ID |
| Closed testing | 테스터, 참여 링크, 피드백 | 운영/QA | 적용 시 12명·14일 |
| Pre-launch report / Android vitals | crash, ANR, 호환성, 접근성 | 개발/QA | 차단 이슈 0 |
| Production | 국가, 출시율, 심사 제출 | 계정 소유자 | 승인·출시 기록 |

## 3. Firebase와 Google Cloud

Alpha와 production은 반드시 별도 Firebase 프로젝트를 사용합니다.

| 위치 | 작업 | 보관 위치 |
| --- | --- | --- |
| Firebase → Project settings → General | 운영 project ID 확정 | GitHub Variable + server Secret |
| Firebase → Project settings → Your apps | `kr.co.teameet` Android 앱 등록 | Firebase |
| Android app settings | App ID, Web API Key, Sender ID 확인 | GitHub production Variables |
| Google Cloud → APIs & Services | Firebase Cloud Messaging API 활성화 | Google Cloud |
| Firebase/Google Cloud → Service accounts | FCM 전송용 서비스 계정 생성 | GitHub production Secrets |
| Google Cloud IAM | 최소 전송 권한과 관리 책임자 확인 | Google Cloud |

공개 식별자와 서버 비밀정보를 구분합니다.

- 공개 식별자: Project ID, App ID, API Key, Sender ID
- 비밀정보: service-account private key, upload keystore, 모든 비밀번호

## 4. GitHub production 환경

위치: `Repository Settings → Environments → production`

### Environment variables

| 이름 | 출처 | 용도 | 상태 |
| --- | --- | --- | --- |
| `ANDROID_PRODUCTION_FIREBASE_PROJECT_ID` | Firebase | 운영 Firebase project | 미등록 |
| `ANDROID_PRODUCTION_FIREBASE_APP_ID` | Firebase Android app | 앱 식별 | 미등록 |
| `ANDROID_PRODUCTION_FIREBASE_API_KEY` | Firebase Android app | 클라이언트 설정 | 미등록 |
| `ANDROID_PRODUCTION_FIREBASE_SENDER_ID` | Firebase | sender 식별 | 미등록 |
| `ANDROID_APP_LINKS_SHA256_CERT_FINGERPRINTS` | Play App Signing | domain/app 검증 | 미등록 |

### Environment secrets

| 이름 | 출처 | 용도 | 상태 |
| --- | --- | --- | --- |
| `ANDROID_RELEASE_KEYSTORE_BASE64` | upload keystore | AAB 업로드 서명 | 미등록 |
| `ANDROID_RELEASE_KEYSTORE_PASSWORD` | keystore 생성 | keystore 해제 | 미등록 |
| `ANDROID_RELEASE_KEY_ALIAS` | keystore 생성 | signing alias | 미등록 |
| `ANDROID_RELEASE_KEY_PASSWORD` | key 생성 | signing key 해제 | 미등록 |
| `FIREBASE_PROJECT_ID` | production Firebase | API FCM 대상 | 미등록 |
| `FIREBASE_CLIENT_EMAIL` | FCM service account | OAuth/FCM 인증 | 미등록 |
| `FIREBASE_PRIVATE_KEY` | FCM service account | OAuth 서명 | 미등록 |

운영 환경에는 required reviewer를 설정합니다. 업로드 keystore는 GitHub 밖의 접근 통제된 두 장소에 백업하고 복구 책임자를 기록합니다.

## 5. Actions와 배포 순서

| Workflow | 실행 조건 | 결과 |
| --- | --- | --- |
| Android Alpha | `dev` 검증 | tests + Alpha APK |
| Production Deploy | Android 변경이 `main`에 있고 운영 승인 완료 | production web/API 배포 |
| Android Production Bundle | `main` 선택, production 입력 전체 등록 | signed AAB + SHA-256 artifact |

`Android Production Bundle`은 `main` 이외 ref에서 실패하며 Play에 자동 업로드하지 않습니다.

권장 실행 순서:

1. Play/Firebase/keystore 소유권 확정
2. production Variables/Secrets 등록
3. `dev` release candidate 검증
4. 승인된 변경을 `main`으로 승격
5. Production Deploy 실행
6. privacy/deletion/App Links URL 검사
7. Android Production Bundle 실행
8. AAB checksum·signing·permissions·device support 검사
9. Play Internal testing 업로드

## 6. 운영 URL

| URL | 목적 | 2026-09-11 결과 | 완료 조건 |
| --- | --- | --- | --- |
| `https://teameet.co.kr/terms?document=privacy` | Privacy policy | HTTP 200 | 법무 최종 확인 |
| `https://teameet.co.kr/account-deletion` | Data deletion | HTTP 404 | `main` 배포 후 200 |
| `https://teameet.co.kr/.well-known/assetlinks.json` | Verified App Links | HTTP 404 | Play SHA-256 등록·배포 후 JSON 200 |
| `https://alpha.teameet.co.kr/account-deletion` | Alpha deletion QA | HTTP 200 | 유지 |
| `https://alpha.teameet.co.kr/.well-known/assetlinks.json` | Alpha App Links | HTTP 503 | 불안정한 debug 서명에서는 예상되는 fail-closed 상태 |

Production App Links는 다음을 모두 만족해야 합니다.

- HTTPS 200
- Content-Type `application/json`
- package name `kr.co.teameet`
- Play app-signing SHA-256 사용
- 검증을 깨는 redirect 없음

## 7. 준비된 Play 자료

기준 경로: `apps/v1_android/play/`

| 항목 | 파일/내용 | 상태 |
| --- | --- | --- |
| 앱 이름 | `팀밋` | 대표 승인 필요 |
| 짧은 설명 | 내 주변 스포츠 매치, 팀, 대회, 레슨과 시설을 한곳에서 찾아보세요. | 대표 승인 필요 |
| 상세 설명 | `listing/ko-KR/full-description.txt` | 초안 완료 |
| 출시 노트 | `listing/ko-KR/release-notes.txt` | 최종 AAB 기준 갱신 필요 |
| Play icon | 512×512 PNG | 파일 준비, 마스크 승인 필요 |
| Feature graphic | 1024×500 PNG | 파일 준비, 대표 승인 필요 |
| Data safety worksheet | `data-safety.md` | 구현 감사 완료, 법무·제품 승인 필요 |
| Reviewer instructions | `reviewer-access.md` | 초안 완료, 실제 계정 필요 |
| Store screenshots | 없음 | release-equivalent build에서 촬영 필요 |

스크린샷 권장 범위:

1. 홈과 추천 매치
2. 매치 또는 대회 상세와 신청
3. 팀/커뮤니티
4. 채팅과 알림 설정

## 8. 실기기 QA 매트릭스

| 영역 | 시나리오 | 최소 범위 | 완료 기준 |
| --- | --- | --- | --- |
| 설치/업데이트 | 신규 설치, Play update, reinstall | Samsung + stock Android | 로그인·데이터·알림 동의 보존 기록 |
| 권한 | 알림 allow/deny/settings recovery | Android 13+ | deny 후 앱 사용, recovery 후 registration |
| FCM 수신 | foreground/background/terminated | 2 devices | 상태별 receipt evidence |
| deep link | inquiry/match notification tap | 2 devices | exact canonical route |
| token lifecycle | refresh/logout/relogin/opt-out | 2 devices | server row와 local consent 일치 |
| environment isolation | Alpha token vs production sender | Alpha + production | cross-send 0 |
| file | picker, multi-select, download, open | Samsung + stock | broad permission 없이 성공 |
| map | Kakao/Naver/TMAP installed/missing | Samsung | reviewed app/Play fallback |
| WebView | back, re-entry, process recreation, recovery | 2 devices | route와 origin boundary 보존 |
| layout | portrait/landscape, IME, 3-button/gesture | 2 devices | overlap·clipping·input loss 0 |
| compatibility | Samsung, stock, foldable/multi-window | 2+ classes | blocking issue 0 또는 승인된 예외 |

현재 완료된 것은 Pixel API 33/API 36 emulator 일부와 Samsung SM-A325N Android 13 일부 항목입니다. Play-distributed build의 전체 FCM·업데이트 매트릭스는 아직 열려 있습니다.

## 9. Data safety 검토 대상

최종 AAB와 실제 운영 processor 기준으로 다음을 확인합니다.

- 계정·연락처·생년월일·성별
- 사용자가 올리는 사진·영상·파일
- 선택형 대략적 위치
- 결제·환불 정보
- 앱 활동, 오류·보안 로그
- installation ID와 FCM registration token
- 앱 버전과 기기 모델
- 수집/공유 구분, 목적, 필수/선택, 보관기간, 삭제, 전송 암호화
- Firebase, hosting, storage, payment 등 제3자 처리자의 Play 분류

앱은 coarse location만 사용자 동작 시 요청하며 broad storage, contacts, camera, microphone, advertising ID permission을 선언하지 않습니다. 최종 선언은 구현 초안이 아니라 개인정보·제품 책임자가 승인합니다.

## 10. Reviewer account

- credential은 Play Console의 **App access**에만 입력합니다.
- 관리자 계정과 실제 개인정보가 있는 계정을 사용하지 않습니다.
- 한 직원만 받을 수 있는 OTP에 의존하지 않습니다.
- store listing에 설명한 모든 로그인 후 기능에 접근 가능해야 합니다.
- 로그인, 알림 선택, 위치 거부, 계정 삭제 경로를 제출 직전에 다시 확인합니다.

## 11. 출시 후 운영과 rollback

모니터링:

- Play Android vitals crash/ANR
- authentication/WebView navigation failure
- FCM delivery failure와 invalid token revocation
- account deletion/privacy 문의
- 사용자 리뷰와 고객지원 문의량
- 출시 후 24시간, 72시간, 7일 점검

Play는 낮은 versionCode 업로드를 허용하지 않습니다. rollback은 last-known-good source에서 기존보다 높은 versionCode의 새 AAB를 만드는 방식으로 수행합니다.

## 12. 비밀정보 처리

Wiki, Issue, PR, 채팅에 넣지 않을 것:

- Play Owner password/recovery code
- reviewer credential
- service-account JSON/private key
- upload keystore와 password
- tester 개인 이메일
- identity/business documents

Wiki에는 상태, 담당자, 확인일, 비밀관리 시스템의 내부 링크만 남깁니다.

## 13. 공식 자료와 저장소 근거

Google 공식 자료:

- [Target API requirements](https://developer.android.com/google/play/requirements/target-sdk?hl=ko)
- [Create and set up an app](https://support.google.com/googleplay/android-developer/answer/9859152?hl=ko)
- [Choose a developer account type](https://support.google.com/googleplay/android-developer/answer/13634885?hl=ko)
- [Required developer account information](https://support.google.com/googleplay/android-developer/answer/13628312?hl=ko)
- [New personal account testing](https://support.google.com/googleplay/android-developer/answer/14151465?hl=ko)
- [Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756?hl=ko)
- [Data safety](https://support.google.com/googleplay/android-developer/answer/10787469?hl=ko)
- [Account deletion](https://support.google.com/googleplay/android-developer/answer/13327111?hl=ko)
- [Store preview assets](https://support.google.com/googleplay/android-developer/answer/9866151?hl=ko)
- [Prepare and roll out a release](https://support.google.com/googleplay/android-developer/answer/9859348?hl=ko)

Repository evidence:

- [Play Console checklist](https://github.com/kim-song-jun/matchup-sports-platform/blob/dev/docs/ops/android-play-console-checklist.md)
- [Android release runbook](https://github.com/kim-song-jun/matchup-sports-platform/blob/dev/docs/ops/android-release.md)
- [Android + FCM setup](https://github.com/kim-song-jun/matchup-sports-platform/blob/dev/docs/ops/android-fcm-setup.md)
- [Task 156 Android/FCM](https://github.com/kim-song-jun/matchup-sports-platform/blob/dev/.github/tasks/156-android-app-fcm-foundation.md)
- [Task 169 notification controls](https://github.com/kim-song-jun/matchup-sports-platform/blob/dev/.github/tasks/169-android-notification-control-unification.md)

상태가 바뀌면 대표님용 현황 문서를 먼저 갱신하고, 정확한 입력·검증 증거가 바뀌었을 때만 이 부록을 함께 갱신합니다.
