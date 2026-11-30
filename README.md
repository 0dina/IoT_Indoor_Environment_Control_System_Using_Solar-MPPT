# IoT Smart Window — Solar MPPT

온도·습도·미세먼지·CO 센서, 데이터베이스 기록, 웹 화면, 모터 제어를 연결한 스마트 창문 프로젝트입니다.

기존 프로젝트 소개에는 일 5,000건 이상의 센서 데이터 기록과 1초 미만의 원격 제어 지연을 보고했습니다. 이 저장소에는 개발 시점별 소스가 함께 보관되어 있으며, 현재 환경에서 그 수치를 다시 측정한 결과는 아닙니다.

## 코드 찾아보기

| 위치 | 내용 |
| --- | --- |
| [index.html](index.html), [scripts.js](scripts.js), [styles.css](styles.css) | 웹 화면과 차트 관련 코드 |
| [Dec_1_update_code_etc/](Dec_1_update_code_etc/) | 12월 1일 업데이트의 센서·DB·창문 제어 코드 |
| [use file in raspi/](use%20file%20in%20raspi/) | Raspberry Pi에서 사용한 실행·센서 코드 |
| [take important file/](take%20important%20file/) | 센서 드라이버, DB 스키마, 설치 관련 자료 |
| [move file but my mistake_nam/](move%20file%20but%20my%20mistake_nam/) | 이전 작업본 |
| [USB_serial_arduino.py](USB_serial_arduino.py) | Arduino 직렬 통신 코드 |

## 실행 준비

이 저장소는 하드웨어와 개발 당시의 DB 설정을 전제로 하는 여러 작업본을 포함합니다. 전체를 한 번에 실행하는 통합 명령은 제공하지 않습니다.

1. 사용할 작업본 폴더를 선택하고 그 안의 import와 실행 경로를 확인합니다.
2. Raspberry Pi, 센서, 모터 및 직렬 장치 연결을 준비합니다.
3. 선택한 코드의 GPIO 핀, 직렬 포트, DB 연결 설정을 현재 장비에 맞춥니다.
4. [create.sql](take%20important%20file/create.sql)을 참고해 필요한 테이블을 확인합니다.
5. 센서 수집, DB 기록, 모터 제어, 웹 연결 순서로 각 구성 요소를 확인합니다.

원래 파일 경로는 서로 다른 작업본을 비교할 수 있도록 유지합니다. 로컬 설정과 자동 생성 캐시는 `.gitignore`에서 제외합니다.
