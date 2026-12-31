# RA6M3 microprocessor laboratory

[한국어](README.ko.md) · [Technical record](README.en.md) · Embedded firmware / C11

Two EK-RA6M3 coursework projects: a three-floor elevator controller and an educational transmission controller (TCU). I extracted the board application logic into portable C11 modules so state transitions, timing decisions and boundary conditions can be checked independently of the MCU.

![RA6M3 peripheral interfaces, elevator and TCU control core, and host assertions](docs/portfolio-overview.svg)

## Implemented work

**Elevator** — a five-state, non-blocking FSM (IDLE, MOVING, ARRIVED, DOOR_OPEN, DOOR_CLOSE); pending-floor requests, direction-aware intermediate stops, elapsed-time position updates, audio-completion gating and door timing.

**TCU** — P/N/D/R lever, automatic/manual modes, four gears, throttle-driven shift policy with different upshift/downshift thresholds, and bounded manual shift requests. The engine-error flag is retained but does not inhibit shifting in the portable model.

The original board application used interrupts, AGT/GPT timers, PWM motor/servo output, ADC, UART, CAN, DAC audio and FND display. Weekly labs contain my changes against the instructor's skeleton, rather than redistributing it.

## Code and verification

| Area | Source | Test / evidence |
|---|---|---|
| Elevator | [src/elevator.c](src/elevator.c) | [test_elevator.c](tests/test_elevator.c) |
| TCU | [src/tcu.c](src/tcu.c) | [test_tcu.c](tests/test_tcu.c) |
| Board-level implementation | [board_original/](board_original/) | Original personal application source; FSP and audio excluded |
| Register-level labs | [weekly_labs/](weekly_labs/) | IRQ, timers, PWM, ADC, UART patches |
| Coursework index | [docs/lab-index.md](docs/lab-index.md) | Scope and original artifacts |

```bash
make test
```

The Makefile builds both tests with C11, strict warnings and standard `assert` (GCC/Clang). The original project documentation records successful GCC 13 and sanitizer testing in October 2026. Host tests cover logical decisions, not actual IRQ timing, electrical signals or CAN behavior. The published board source is not a flashable e² studio/FSP workspace; hardware integration requires the target configuration.
