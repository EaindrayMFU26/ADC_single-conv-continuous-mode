# ADC continuous mode (polling)

Starts the ADC once in continuous mode, so it converts over and over on its own, and the main loop just reads
the latest result.

| | |
|---|---|
| Board | STM32F407G-DISC1 (STM32F407VG), 168 MHz |
| ADC | ADC1 channel 1, 10-bit, continuous conversion, 480-cycle sampling time |
| Pin | PA1 (analog input, 0 to 3.3 V) |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## How it works

`HAL_ADC_Start()` is called once before the main loop. With continuous mode on, each conversion starts the
next one, and the loop copies the data register into `adc_value` with `HAL_ADC_GetValue()`.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Connect a voltage between 0 and 3.3 V to PA1.
3. Build, debug, and add `adc_value` to Live Expressions (0 to 1023 for 0 to 3.3 V).

Previous step: [single conversion with polling](https://github.com/EaindrayMFU26/ADC).
Next step: [continuous mode with an interrupt](https://github.com/EaindrayMFU26/ADC_single-conv-continuous_interrupt).
