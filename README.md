# 회원 관리 앱 (member-manager)

회원 목록과 회비를 관리하는 단일 파일 웹 앱(PWA)입니다. `index.html` 하나에 화면·기능이 모두 들어 있고, 데이터는 Firebase Realtime Database에 저장합니다.

| 항목 | 내용 |
| --- | --- |
| 종류 | 웹 앱 (PWA, 단일 HTML 파일) |
| 데이터 | Firebase Realtime Database (`members`, `settings`) |
| 배포 경로 | 웹서버 `/member-manager/` (`manifest.json`의 `start_url`) |
| 저작자 | 문부기 (moonhouse) |

## 이 앱은 무엇인가

- 회원 등록·수정·삭제, 이름·전화번호 검색
- 회비(월회비)와 회비 프리셋 관리
- 회원별 스케줄 내용 입력
- 클럽 이름 표시
- 회원 목록 파일 가져오기(import)
- 설정 화면은 **비밀번호**를 넣어야 열립니다. (기본값 `0000`)

## 파일 구성

```
member-manager/
├─ index.html            # 화면 + 스타일 + 스크립트 (Firebase 초기화 포함)
├─ manifest.json         # PWA 매니페스트 (앱 이름·아이콘·시작 주소)
├─ sw.js                 # 서비스 워커
└─ Firebase 설정.txt      # index.html에 넣을 Firebase 구성 값 메모
```

## 준비하기

1. Firebase 콘솔에서 프로젝트를 만들고 **Realtime Database**를 생성합니다.
2. 프로젝트 설정 > 내 앱(웹)에서 Firebase 구성 값을 복사합니다.
3. `index.html` 안의 `firebaseConfig` 값을 발급받은 값으로 바꿉니다. (같은 값이 `Firebase 설정.txt`에 메모되어 있습니다)
4. `manifest.json`의 `name`, `short_name`, `start_url`을 사이트에 맞게 고칩니다.
5. 설정 화면의 관리자 비밀번호(기본 `0000`)를 반드시 바꿉니다.

## 올리고 설치하기

1. 이 폴더를 웹서버의 `/member-manager/` 에 업로드합니다. (HTTPS 필수)
2. `https://내사이트/member-manager/` 를 열고 브라우저의 "앱 설치"/"홈 화면에 추가"로 설치합니다.
3. 화면 우측 상단의 설정(⚙️)을 눌러 클럽 이름·회비·비밀번호를 지정합니다.

## 주의 사항

- **Realtime Database 보안 규칙을 반드시 설정하세요.** Firebase 구성 값은 누구나 볼 수 있어, 규칙이 열려 있으면 회원 정보가 그대로 노출됩니다.
- 설정 비밀번호는 앱 안에서 비교하는 방식입니다. 화면을 가릴 뿐 데이터를 지켜 주지는 않으니, 보호는 Firebase 보안 규칙으로 하세요.
- `Firebase 설정.txt`에는 실제 프로젝트 구성 값이 들어 있습니다. 다른 곳에 공개하지 말고, 프로젝트를 바꿀 때만 참고하세요.
- 파일을 수정한 뒤에는 `sw.js`의 캐시 버전을 올려야 폰에 새 화면이 반영됩니다.
- 회원 개인정보를 다루므로 백업과 접근 권한 관리가 필요합니다.
