# A1706 Touchpad Reverse Engineering

A project to reverse engineer the A1706 touchpad.

## Touchpad breakout board

The [breakout board](./hardware/touchpad_breakout_board/) provides access to selected touchpad connector pins for probing and testing.

- 50-pin Hirose DF40C touchpad connector
- Two 10-pin, 2.54 mm headers
- 4-pin JST PH connector

Open [touchpad_breakout_board.kicad_pro](./hardware/touchpad_breakout_board/touchpad_breakout_board.kicad_pro) in KiCad 10. The schematic, PCB layout, and third-party symbol and footprint libraries are included in the same folder.

## Power delivery board

The [pd board](./hardware/power_delivery) provides +3V, +5V and +12V from a single USB-C PD power supply.

- 3 buck converters based on the [tps54302](https://www.ti.com/product/TPS54302)
- USB-C PD negotiation based on the [CH221K](https://www.lcsc.com/datasheet/C5125736.pdf)
- 4-pin JST PH connector

## Project status

As of 13/12/2026 the boards have been ordered and i'm waiting for the delivery.
More updates coming soon 😁

## License

[AGPL-3.0](./LICENSE)
