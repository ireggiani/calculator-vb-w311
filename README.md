# VB3 Windows 3.11 Calculator

A simple four-function calculator written in **Visual Basic 3.0 (16-bit)** for **Windows 3.11 for Workgroups**.

This project was developed as a learning exercise to explore:
- 16-bit Windows development
- Visual Basic 3.0 UI behavior
- Classic Win3.x dialog mechanics
- DOSBox-X Windows 3.11 environment

---

## Features

- Addition, subtraction, multiplication, division
- Keyboard input support
- Backspace editing
- Division-by-zero handling
- Right-aligned calculator display (Label-based implementation)
- Fixed-size classic Win3.x window

---

## Technical Notes

This project targets:

- Visual Basic 3.0 (16-bit)
- Windows 3.11
- Tested under DOSBox-X

Notable implementation details:

- The display uses a `Label` control instead of `TextBox` due to Win3.x edit control alignment limitations.
- "=" is configured as the Default button to ensure proper Enter key behavior.
- Numeric state handling uses structured operator tracking instead of immediate execution stacking.

---

## Building

1. Open `CALC.MAK` in Visual Basic 3.0.
2. Compile to EXE.
3. Run inside Windows 3.11.

---

## Running the Precompiled Version

Download the executable from the **Releases** section.

Compatible with:
- Windows 3.1 / 3.11
- DOSBox-X Windows 3.x setup
- Real 16-bit Windows environments

---

## Screenshot

![Windows 3.11 Calculator](screenshots/win311.png)
![Windows 3.11 Calculator](screenshots/win311-vb.png)

---

## Historical Context

Visual Basic 3.0 (1993) targeted 16-bit Windows systems.
This project intentionally preserves Win3.x dialog behavior,
including default button handling and arrow-key navigation.
# calculator-vb-w311
