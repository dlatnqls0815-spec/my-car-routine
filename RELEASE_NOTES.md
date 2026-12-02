[**로그인 없이 APK 바로 다운로드**](https://raw.githubusercontent.com/dlatnqls0815-spec/my-car-routine/main/downloads/MyCarRoutine-0.7.4.apk)

Release 파일 다운로드에서 504가 나타나면 위 링크를 사용하세요. 동일한 APK입니다.

내 차 루틴 0.7.4입니다. APK와 사용 안내만 제공하며 소스코드는 포함하지 않습니다.

**차문 자동 잠금 사용 시, 시동을 끈 뒤 차량에 차 키와 휴대폰을 두고 내리지 마세요. 키와 휴대폰을 소지했는지 확인한 후 하차하세요.**

### 설치 — 이전 버전 사용자는 한 번 삭제 후 설치
- 아래 Assets의 **MyCarRoutine-0.7.4.apk**를 다운로드하세요.
- **서명이 바뀌어 0.5.x 위에 덮어 설치할 수 없습니다.** 기존 앱을 삭제한 뒤 설치하고, 위젯 연결과 기능 허용을 다시 해 주세요. 삼성 루틴 문구는 그대로 쓸 수 있습니다.
- 새 설치는 차량 요청이 기본 꺼짐입니다. 본인 차량과 각 기능을 직접 확인한 뒤 켜세요.

### 위젯 기능 9개
기아·현대 앱의 **위젯 제어 버튼 편집**에서 쓸 기능 4개를 위젯에 넣으세요. 위젯에 있는 기능만 실행됩니다.

| 기능 | 실제 요청 문구 |
|---|---|
| 차문 잠금 | **`HELPER_LOCK`** |
| 차문 잠금 해제 | **`HELPER_UNLOCK`** |
| 원격 시동 | **`HELPER_START`** |
| 원격 시동 끄기 | **`HELPER_STOP`** |
| 창문 환기 (주의) | **`HELPER_VENT`** |
| 창문 열기 (주의) | **`HELPER_WINDOW_OPEN`** |
| 창문 닫기 | **`HELPER_WINDOW_CLOSE`** |
| 비상등 켜기 | **`HELPER_HAZARD`** |
| 경적·비상등 켜기 (주의) | **`HELPER_HORN`** |

차량 명령 없는 연결 검사는 각 문구에 `TEST_`를 붙인 **`HELPER_TEST_…`**를 사용하세요. 앱 화면의 문구는 한 번 누르면 복사됩니다.

### 변경 사항
- 위젯 기능 9개 지원, 주의 기능 추가 확인, 문구 터치 복사, 단계별 설명서.
- GitHub 배포본에서 실험용 주차 위치 알림 제거(위치·블루투스 권한 없음).
- 기아·현대 실차에서 9개 기능 동작을 확인했습니다. 요청 알림은 차량 성공을 보장하지 않으니 차량 상태는 공식 앱이나 차량에서 확인하세요.

개발 서명 APK이며 Google Play 출시본이 아닙니다.

[설치 안내](https://github.com/dlatnqls0815-spec/my-car-routine#설치) · [사용 설명서](https://github.com/dlatnqls0815-spec/my-car-routine/blob/main/GUIDE.md) · [개인정보 안내](https://github.com/dlatnqls0815-spec/my-car-routine/blob/main/PRIVACY.md)
