# Into the Radius 2 Quest 한글패치

Into the Radius 2(Meta Quest 단독판)의 비공식 한글패치입니다.

기존 한글 번역과 적 음성 자막을 포함합니다.

## 한눈에 보기

| 항목 | 내용 |
|---|---|
| 최신 버전 | **1.2.9** |
| 지원 게임 | Meta Quest 단독판 1.2.9 (494512) |
| 설치 방법 | [ZECOLE VR 런처](https://github.com/zecole-vr/zecole-launcher) (Windows PC) |
| 번역 출처 | [refracta/itr2-ko PCVR 한글패치](https://github.com/refracta/itr2-ko) (제작자 동의) |
| 제작 | Quest 버전 제작 제콜 (ZECOLE) · [YouTube](https://www.youtube.com/@zecole) |

## 설치

**[ZECOLE_Launcher.exe 받기](https://github.com/zecole-vr/zecole-launcher/releases/latest/download/ZECOLE_Launcher.exe)** · 설치 없이 바로 실행 · 설치·업데이트·원본 복구를 모두 런처에서 합니다.

### 준비물

- Windows 10/11 64비트 PC (WebView2, .NET Framework 4.8)
- 지원 버전의 게임이 설치된 Quest
- USB 데이터 케이블
- 여유 공간: PC 최소 12GiB, Quest 최소 5GB

### 설치 순서

1. 런처를 실행하고 왼쪽 목록에서 **Into the Radius 2**를 고릅니다.
2. Quest의 개발자 모드를 켜고 게임을 완전히 종료합니다.
3. Quest를 PC에 USB로 연결하고 헤드셋에서 **USB 디버깅을 허용**합니다.
4. **한글패치 설치** 버튼을 누릅니다.
5. 완료 안내 후 게임을 실행합니다. 한국어를 따로 선택할 필요는 없습니다.

### 알아 둘 점

- ADB가 없으면 약관 동의 후 자동 다운로드하며, 이때 인터넷 연결이 필요합니다.
- WebView2가 없다면 [Microsoft 공식 페이지](https://developer.microsoft.com/microsoft-edge/webview2/)에서 Runtime을 설치해 주세요.
- 설치 중에는 USB 케이블을 분리하거나 게임을 실행하지 마세요.
- 일부 문구는 영어로 표시될 수 있습니다.
- 새 한글패치 버전이 나오면 런처가 **업데이트 있음**으로 알려 주며, 같은 화면에서 설치하면 됩니다.

## 제거 · 원본 복구

1. 게임을 완전히 종료하고 Quest를 PC에 USB로 연결합니다.
2. USB 디버깅을 허용한 뒤 런처에서 **Into the Radius 2**를 고릅니다.
3. **원본 복구** 버튼을 누릅니다.
4. 완료 안내 후 게임을 실행합니다.

- 게임 파일을 원본으로 복구하며, 세이브 진행 상황은 되돌리지 않습니다.
- 지원 버전과 유효한 원본 백업이 필요합니다.
- 백업 및 설치 기록: `%LOCALAPPDATA%\ZECOLE\ITR2QuestPatch\userdata` (현재 Windows 사용자의 AppData\Local 폴더)
- 예전 설치기 EXE로 설치했어도 런처가 같은 기록과 백업을 이어서 사용합니다.
- 기존 ZIP 설치본의 userdata 백업은 자동 이전되지 않으므로 보관해 주세요. 기존 ZIP으로 설치한 패치는 해당 ZIP의 복구 도구와 백업으로 복구해 주세요.

## 게임 업데이트 안내

- **게임 버전이 바뀌면 해당 버전용 한글패치가 나오기 전까지 이용할 수 없습니다.**
- 게임 업데이트 후에는 이전 버전의 패치나 복구 도구를 적용하지 마세요.
- 예전에 올린 Android 휴대폰용 ZIP은 **게임 1.2.5 전용**이라 1.2.9에는 쓸 수 없습니다.

## 번역 출처 및 제작

- [refracta/itr2-ko PCVR 한글패치](https://github.com/refracta/itr2-ko) 제작자의 동의를 받아 번역 문자열을 사용하여 Quest 버전으로 제작했습니다. 도움에 감사드립니다.
- Quest 버전 제작: **VR 유튜브 크리에이터 제콜 (ZECOLE)** · [youtube.com/@zecole](https://www.youtube.com/@zecole)

## 폰트 저작권

| 항목 | 내용 |
|---|---|
| 사용 폰트 | **Noto Sans KR** |
| 저작권 | Copyright 2014–2021 Adobe. Reserved Font Name: “Source”. |
| 라이선스 | **SIL Open Font License 1.1 (OFL)** |

- 폰트와 수정본의 저작권 고지 및 라이선스 전문: [licenses/NotoSansKR-OFL.txt](licenses/NotoSansKR-OFL.txt)
- 런처의 Windows 시스템 글꼴 파일은 재배포하지 않습니다.
- 기타 구성 요소의 고지: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

## 이번 버전

- Quest 단독판 **1.2.9 (494512)**에 대응합니다.
- 설정에 새로 생긴 **야간 투시 높이** 항목을 한글로 표시합니다.
- 기존 한글 번역과 적 음성 자막을 그대로 유지합니다.

문의: [버그 제보 / 수정 요청](https://github.com/zecole-vr/IntoTheRadius2-Quest-KoreanPatch/issues/new)
