# ESPHome SONOFF T6 UART touch buttons

An ESPHome external component for the SONOFF T6's UART touch controller on
BK7238.

| Pad | Button ID |
| --- | --- |
| Right | `1` |
| Center | `2` |
| Left | `3` |

The component receives on **P1 at 115200 8N1**. Event `1` means pressed and
event `0` means released. It sends no initialization or settings commands.

## Use

See [configuration and diagnostics](docs/sonoff-t6-uart.md) for logging, timeout
behavior and troubleshooting. The [complete example](examples/sonoff-t6-3-gang.yaml) includes the BK7238 board
configuration and loads the component from GitHub.

## Protocol and diagnostics

The driver validates checksums, handles fragmented/concatenated packets, and
resynchronizes after malformed data. DEBUG logs show button transitions and
unmapped events; warnings report faults. Raw packets and periodic UART counters
are available at VERBOSE level. Missing releases mark the
sensor unknown after a configurable timeout.

- [Stock firmware analysis and protocol evidence](docs/sonoff-t6-firmware-analysis.md)
- [Standalone UART capture configuration](examples/sonoff-t6-uart-capture.yaml)

The capture example is a separate diagnostic configuration. Its dummy receiver
must be disabled when using the `sonoff_t6` component.

## Development

Validated with ESPHome 2026.11.0 and LibreTiny 1.14.0:

```sh
python -m unittest discover -s tests
c++ -std=c++17 tests/test_protocol.cpp -o test_protocol
./test_protocol
esphome compile examples/sonoff-t6-uart.yaml
```

The native tests exercise the actual C++ parser against hardware-captured bytes,
noise, invalid checksums/lengths, and fragmented/concatenated frames.
`ci/validate.yml` is a GitHub Actions template; copy it to
`.github/workflows/validate.yml` with a credential that has `workflow` permission
to enable automated CI.

Firmware inspection helpers under `tools/` require Capstone. They operate on
the local dump; firmware images and board photos are excluded from Git.

MIT licensed; see [LICENSE](LICENSE).
