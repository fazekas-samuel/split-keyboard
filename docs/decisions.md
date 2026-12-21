# Design Decisions

## **D1**: Columnar Layout
- **Status**: Decided
- **Date**: 2026.12.18
- **Reason**: Fingers move best along a straight line. Their length differs, thus the need for vertical stagger.
              Horizontal stagger is an old convention from the era of typewriters and not based on ergonomics.
- **Alternatives**: Horizontal stagger (conventional), Ortholinear
- **Consequences**: The layout needs more testing to be adjusted to my hand. Needs time to adjust coordination.

## **D2**: Split Keyboard
- **Status**: Decided
- **Date**: 2026.12.18
- **Reason**: It helps avoid ulnar deviation (bending the wrist towards the pinky) and allows for a more comfortable elbow position.
- **Alternatives**: Conventional keyboard, Split but one body
- **Consequences**: Needs a link between halves.

## **D3**: Use Magnetic Switches Instead of Traditional Switches
- **Status**: Decided
- **Date**: 2026.12.18
- **Reason**: They allow for extra features such as analog input or variable actuation depth. I also wanted to challenge myself.
- **Alternatives**: Traditional switches, Optical switches
- **Consequences**: Analog input makes the firmware substantially more complex.

## **D4**: Use TMR Sensors for Analog Input
- **Status**: Decided
- **Date**: 2026.12.18
- **Follows from**: D3
- **Reason**: TMR sensors are more sensitive and use less power. Also personal preference.
- **Alternatives**: Hall effect
- **Consequences**: TMR sensors are more expensive and need more calibration because of the sensitivity,
                    are less mature for keyboards, and make the PCB more complex.

## **D5**: Use Rust for the Firmware
- **Status**: Decided
- **Date**: 2026.12.18
- **Reason**: I wanted to test rust in an embedded context.
- **Alternatives**: C, C++
- **Consequences**: Embedded rust is less mature than c or cpp.

## **D6**: Firmware Foundation
- **Status**: Open
- **Date**: 2026.12.18
- **Follows from**: D5
- **Depends on**: D7
- **Options**:
    - Embassy
    - RMK
- **Leaning**: My own firmware on Embassy so it can be built from the ground up for analog input.
- **Note**: Needs more research

## **D7**: MCU Choice
- **Status**: Open
- **Date**: 2026.12.18
- **Depends on**: D2, D4
- **Note**: Needs research

## **D8**: Thumb Cluster
- **Status**: Decided
- **Date**: 2026.12.21
- **Depends on**: D1, D2
- **Reason**: In the plate test (F1) the upper thumb key on stacked-thumbs was hard to reach. thumb-row had no such problem.
- **Alternatives**: stacked-thumbs

## **D9**: Thumb-Operated Trackpad
- **Status**: Decided
- **Date**: 2026.12.21
- **Depends on**: D8
- **Reason**: The thumb is very mobile and good at pointing. The pointer can be used without moving the wrist
              or leaving the home row.
- **Alternatives**: Larger trackpad used with the fingers, Trackball, Trackpoint, No pointing device
- **Consequences**: The trackpad's size and position are limited by the thumb's reach. It takes the place of keys
                    in that half's thumb cluster, so that cluster is shifted.
