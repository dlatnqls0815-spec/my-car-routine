[**로그인 없이 APK 바로 다운로드**](https://raw.githubusercontent.com/dlatnqls0815-spec/my-car-routine/main/downloads/MyCarRoutine-0.8.3.apk)

Release 파일 다운로드에서 504가 나타나면 위 링크를 사용하세요. 동일한 APK입니다.

내 차 루틴 0.8.3입니다. APK와 사용 안내만 제공하며 소스코드는 포함하지 않습니다.

**차문 자동 잠금 사용 시, 시동을 끈 뒤 차량에 차 키와 휴대폰을 두고 내리지 마세요. 키와 휴대폰을 소지했는지 확인한 후 하차하세요.**

### 설치
- 아래 Assets의 **MyCarRoutine-0.8.3.apk**를 다운로드하세요.
- **0.7.4 사용자는 삭제 없이 업데이트**됩니다. 0.5.x는 서명이 달라 한 번 삭제한 뒤 설치해 주세요.
- 새 설치는 차량 요청이 기본 꺼짐입니다.

### 새 기능
- **전기차 위젯**: 공조 켜기·끄기, 충전구 열기·닫기. 번개 모양 시작·종료는 원격 시동·시동 끄기 문구를 그대로 씁니다.
- **간단해진 설정**: **차량 기능 확인**에서 **기능 확인**과 **주의 확인** 두 가지만 체크하면 삼성 루틴 실행까지 한 번에 켜집니다.

| 기능 | 실제 요청 문구 |
|---|---|
| 차문 잠금 · 잠금 해제 | **`HELPER_LOCK`** · **`HELPER_UNLOCK`** |
| 원격 시동 · 시동 끄기 (전기차 시작·종료 포함) | **`HELPER_START`** · **`HELPER_STOP`** |
| 창문 환기 · 열기 · 닫기 | **`HELPER_VENT`** · **`HELPER_WINDOW_OPEN`** · **`HELPER_WINDOW_CLOSE`** |
| 비상등 · 경적과 비상등 | **`HELPER_HAZARD`** · **`HELPER_HORN`** |
| 공조 켜기 · 끄기 (전기차) | **`HELPER_CLIMATE_ON`** · **`HELPER_CLIMATE_OFF`** |
| 충전구 열기 · 닫기 (전기차) | **`HELPER_PORT_OPEN`** · **`HELPER_PORT_CLOSE`** |

위젯에 넣은 기능(최대 4개)만 실행됩니다. 연결 검사는 각 문구에 `TEST_`를 붙인 **`HELPER_TEST_…`**를 사용하세요. 앱 화면의 문구는 한 번 누르면 복사됩니다.

전기차 위젯 버튼 이름이 차종에 따라 달라 실행되지 않으면, 앱의 **진단 파일 저장** 결과에서 버튼 이름만 알려 주세요. 요청 알림은 차량 성공을 보장하지 않으니 차량 상태는 공식 앱이나 차량에서 확인하세요. 개발 서명 APK이며 Google Play 출시본이 아닙니다.

[설치 안내](https://github.com/dlatnqls0815-spec/my-car-routine#설치) · [사용 설명서](https://github.com/dlatnqls0815-spec/my-car-routine/blob/main/GUIDE.md) · [개인정보 안내](https://github.com/dlatnqls0815-spec/my-car-routine/blob/main/PRIVACY.md)
