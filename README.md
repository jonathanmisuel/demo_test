# demo_test: LED and serial demo for the NUCLEO-L476RG

A minimal STM32CubeIDE project to check your setup. No expansion board is needed.

- The green LED **LD2** toggles once per second (1 Hz).
- Every second, the board prints `Hello from the STM32! (n)` on the ST-LINK virtual COM port.

The code is in `Src/main.c`, between the `USER CODE BEGIN` / `USER CODE END` comments.
`PERIOD_MS` at the top of the file sets the period.

## Build and flash

1. *File > Import > General > Existing Projects into Workspace*, then *Next*.
2. *Select root directory*: this `demo_test` folder. Do **not** tick *Copy projects into workspace*. *Finish*.
3. Select the project, then click the hammer (*Build*). Expected: `Build Finished. 0 errors`.
4. Connect the board, then *Run > Run As > STM32 C/C++ Application* and click *OK*.
   Expected: `Download verified successfully`, then LD2 starts blinking.

## Read the messages

Open a serial terminal on the board's port at **115200 baud, 8 data bits, no parity, 1 stop bit**:

- Windows: Tera Term, *Serial*, the "STLink Virtual COM Port";
- Linux: `screen /dev/ttyACM0 115200` (quit with Ctrl+A then K).

Press the black **RESET** button to see the start-up line:

```
demo_test: NUCLEO-L476RG is running
Hello from the STM32! (0)
Hello from the STM32! (1)
...
```
