# PhoenixViewer

**Windows · 안드로이드용 무료 이미지 뷰어 겸 만화 리더 · 이미지 관리 프로그램**

실행하면 자체 탐색기가 열리고, 그 안에서 보기 · 읽기 · 정리 · 편집을 모두 할 수 있습니다. 광고가 없고, 인터넷으로 아무것도 보내지 않습니다.

## ⬇️ 다운로드

**[최신 버전 받기 → Releases](https://github.com/NovacoreWorks/PhoenixViewer-Release/releases/latest)**

### PC (Windows)
1. `PhoenixViewer-버전.zip`을 받습니다.
2. 원하는 곳에 압축을 풉니다. 설치 과정은 없습니다.
3. `PhoenixViewer\PhoenixViewer.exe`를 실행합니다.

> 처음 실행할 때 Windows가 "PC 보호" 창을 띄우면 **추가 정보 → 실행**을 누르세요.
> 코드 서명 인증서를 쓰지 않는 무료 프로그램이라 나오는 안내입니다.

**필요 환경**: Windows 10 (2004 이상) / Windows 11, 64비트. .NET을 따로 설치할 필요가 없습니다.

### 안드로이드
1. `PhoenixViewer-버전.apk`를 폰에서 받습니다.
2. 파일을 눌러 설치합니다. 처음에는 "출처를 알 수 없는 앱" 설치 허용이 필요합니다.

**필요 환경**: 안드로이드 9 이상

## ✅ 공식 배포처는 이곳 하나뿐입니다

PhoenixViewer는 **이 페이지에서만 배포합니다.** 블로그, 카페, 자료실 등 다른 곳에 올라온 파일은 공식 배포본이 아니며, 누군가 고친 파일일 수 있습니다.

### 정품 확인 방법
- 받은 파일의 SHA-256 값을 각 버전 안내에 적힌 값과 비교합니다. PowerShell에서 아래처럼 입력합니다.
  ```powershell
  Get-FileHash .\PhoenixViewer-1.3.9.zip -Algorithm SHA256
  ```
- 안드로이드판은 같은 서명의 앱만 덮어 설치됩니다. 기존 앱 위에 설치되지 않는다면 다른 사람이 만든 파일일 수 있습니다.

## 주요 기능

- **자체 탐색기**: 큰 썸네일, 이름 · 날짜 · 찍은 날짜 · 크기 · 별점 정렬, 날짜별 묶어 보기, 거르기
- **압축파일 · PDF 바로 보기**: ZIP · CBZ · RAR · 7z · PDF를 풀지 않고 봄
- **만화 · 웹툰 읽기**: 한 장 / 양면 / 세로 스크롤, 오른쪽→왼쪽, 이어 보기, 책갈피, 만화 서재
- **정리**: 별점 · 즐겨찾기 · 태그 (원본 파일은 건드리지 않음, 옮긴 파일도 다시 찾아 연결), 중복 · 비슷한 이미지 찾기, 일괄 이름 바꾸기, 날짜별 폴더 정리, 빠른 분류, **흐린 사진 골라내기**(흔들림 · 초점 나간 사진을 따로 모으기)
- **편집**: 회전 · 각도 조절 · 자르기 · 밝기 · 대비 · 크기, 모자이크 · 흐리게 · 그리기 · 효과, 되돌리기
- **만들기**: 형식 변환(워터마크), 이어붙이기, GIF 만들기, CBZ 묶기
- **화면 캡처 (PC)**: 영역 · 전체 화면 · 창, 찍고 바로 편집
- **한국어 · English** (PC)

## 사용 조건 (요약)

- 개인 · 가정 · 회사 어디서든 **무료**로 쓸 수 있습니다.
- 받은 그대로라면 다른 사람에게 나눠 줘도 됩니다. **판매, 수정 후 배포, 만든이 표시 삭제는 금지**합니다.
- 프로그램은 "있는 그대로" 제공됩니다. 파일 이름 바꾸기 · 옮기기 · 지우기 · 덮어쓰기 등을 하므로, 사용 중 생긴 손해에 대해 만든이는 책임지지 않습니다.
- 전체 내용은 zip 안의 `사용조건.txt` (또는 프로그램 설정 → 정보, 폰은 설정 → 데이터)를 보세요.

## 오픈소스

.NET (MIT), Microsoft.Data.Sqlite (MIT), SQLitePCLRaw (Apache 2.0), SQLite (Public Domain), SharpCompress (MIT), VirtualizingWrapPanel (MIT), AndroidX (Apache 2.0) 등을 사용합니다.
저작권과 라이선스 전문은 zip 안의 `오픈소스 고지.txt`와 `licenses` 폴더에 있습니다.

## 문의

- 만든이: **NovacoreWorks(LJY)**
- 이메일: **novacoreworks@gmail.com**
- 오류 제보와 문의는 [Issues](https://github.com/NovacoreWorks/PhoenixViewer-Release/issues)나 이메일로 보내 주세요.

---

Copyright © 2026 NovacoreWorks(LJY). All rights reserved.
이 저장소에는 배포 파일만 올립니다. 프로그램 소스 코드는 공개하지 않습니다.
