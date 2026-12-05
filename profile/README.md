# OSORI (오소리)

**오!소리**: 소리를 진동으로 바꿔 전하는 보행자 안전 프로젝트입니다. 전기차처럼 소리가 작은 차량이 다가오는 것을 보행자가 진동으로 알아차리도록 돕습니다. 어린이와 어르신이 쓴다고 생각하고 만들었습니다.

보행자 디바이스, 모바일 앱, 백엔드, 시연용 웹사이트를 한 팀이 함께 만들었습니다. 디바이스는 **동작하는 시제품(프로토타입)** 단계이고, 특허는 출원하지 않았습니다.

[![시연 영상](https://github.com/BMW-Osori/Osori-Hardware/raw/main/media/osori-demo-thumb.jpg)](https://github.com/BMW-Osori/Osori-Hardware/blob/main/media/osori-demo.mp4)

## 저장소 안내

| 저장소 | 내용 |
| --- | --- |
| [Osori-Hardware](https://github.com/BMW-Osori/Osori-Hardware) | 디바이스 시연 영상, 사진, 3D 프린트 파일 |
| [Osori-FE](https://github.com/BMW-Osori/Osori-FE) | Flutter 모바일 앱, 디바이스 펌웨어 |
| [Osori-BE](https://github.com/BMW-Osori/Osori-BE) | Spring Boot, PostgreSQL 백엔드 |
| [Osori-Presentation](https://github.com/BMW-Osori/Osori-Presentation) | 시연용 웹사이트와 AI 서비스 |
| [Osori-QWEN](https://github.com/BMW-Osori/Osori-QWEN) | Qwen2.5-3B 기반 채팅 모델 튜닝 자료 |

## 프로젝트 기록

2026년 가을, BMW 코리아 미래재단의 [영 이노베이터 드림 프로젝트](https://www.bmwkoreafuturefund.co.kr/?am=pc/menu/content/bus/012)에 참가했습니다. 재단 소개 페이지에는 이 프로젝트가 "사회적 가치를 만들기 위한 대학생 사회공헌 아이디어 공모전"이라고 나와 있습니다. 가천대학교 교외 공모전 지원 프로젝트의 지원도 받았습니다.

| 시기 | 한 일 |
| --- | --- |
| 11월 12일~16일 | 온라인 투표 페이지용 기획안과 제품 이미지 준비. 투표 페이지는 11/16에 열림 |
| 11월 16일~26일 | 디바이스 시제품 제작: 회로 납땜, 펌웨어, 3D 프린트 케이스, 비콘 연동(11/24), 조립 완료(11/26) |
| 11월 24일 | 앱과 디바이스를 BLE 방식으로 연동 |
| 11월 26일 | 전시 부스 설치 |
| 11월 27일~29일 | 전시 부스 운영, 방문객 안내 |
| 11월 29일 | 가천대 교외 공모전 지원 프로젝트 결과보고서 제출 |
| 11월 30일 | 성과공유회 참석, 제작비·부스비 실비 청구 제출 |

## 팀

윤나래(하드웨어·펌웨어), 양동현(앱), 김진호(기획·문서·홍보·부스 안내), 권성현, 이준교

## 한계

- 시제품 한 벌만 제작했고 장시간 시험은 하지 않았습니다.
- 디바이스는 비콘 신호 세기(RSSI)로 거리를 대략 가늠합니다.
- 시연 서버의 접근 이벤트 데이터는 시연용 가상 데이터입니다.
