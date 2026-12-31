# RA6M3 마이크로프로세서 실습

[English](README.md) · Embedded Firmware / C11

EK-RA6M3 기반 엘리베이터 및 교육용 TCU를 구현했습니다. 보드 전용 peripheral 제어와 상태 판단 로직을 분리해, PC에서도 동작을 확인할 수 있는 portable C11 module로 재구성했습니다.

![RA6M3 인터페이스, 제어 로직과 host assertion 검증 범위](docs/portfolio-overview.svg)

## 구현

- 엘리베이터: IDLE, MOVING, ARRIVED, DOOR_OPEN, DOOR_CLOSE의 non-blocking FSM. Pending floor 요청, 이동 방향 우선 중간층 처리, elapsed time 기반 상태 전환, 음원 완료와 문 제어 조건.
- TCU: P/N/D/R, 자동·수동 mode, 1~4단 gear, throttle 기반 up/down threshold 분리와 수동 변속 경계 처리. Engine error flag는 변속 차단 기능으로 구현하지 않았습니다.
- 보드 실습: IRQ, AGT/GPT, PWM, ADC, UART, CAN, DAC, FND. [주차별 패치](weekly_labs/)는 skeleton 대비 본인 변경분입니다.

## 소스와 검증

[엘리베이터](src/elevator.c) · [TCU](src/tcu.c) · [Tests](tests/) · [보드 제출본](board_original/) · [수업 기록](docs/lab-index.md)

```bash
make test
```

C11과 표준 assert를 사용하며, GCC/Clang의 엄격한 warning 설정으로 build합니다. 기존 기록에는 2026년 10월 GCC 13 및 sanitizer 실행 통과가 남아 있습니다. Host test는 상태 전환, 요청, 변속 범위를 검증하며 실제 peripheral timing은 검증하지 않습니다. FSP 생성물·음원·수업 제공 소스를 제외했으므로 공개 코드만으로 보드에 flash할 수 없습니다.
