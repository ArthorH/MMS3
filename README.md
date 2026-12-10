# MMS 3

Do 3 razy sztuka!

<img width="1172" height="710" alt="image" src="https://github.com/user-attachments/assets/86a7f601-3704-4ab4-973b-dca0a1deeba4" />
<img width="1172" height="710" alt="image" src="https://github.com/user-attachments/assets/040c11a7-edad-4f20-9d6e-f5e6bfdd5f88" />

## Pinout

The current connector pinout is documented in
[`Doc/Chainbus-Pinout-F405-MMS3.xlsx`](Doc/Chainbus-Pinout-F405-MMS3.xlsx).

- **Row A** — Altmode header (PWM/analog, 16 channels)
- **Row B** — Chainbus (stackable, SPI/I2C/UART/address lines)
- **Row C** — Power and global interrupts

## Flashing

The board has two MCUs:

- **Main MCU:** STM32F405RGT6
- **Programmer MCU:** STM32F103 running Black Magic Probe firmware

**The programmer MCU must be flashed first.** The main MCU is programmed through it.

### 1. Flash the STM32F103 programmer

Use an external programmer (for example an ST-Link) connected to header **J3**.

1. Get `blackmagic_bluepill_firmware.txt` and rename it to
   `blackmagic_bluepill_firmware.bin` (GitHub does not allow `.bin` files, hence the
   `.txt` extension).
2. Flash the **same** binary to both addresses:
   - `0x08000000`
   - `0x08002000`

The firmware is the upstream Black Magic Probe firmware:
<https://github.com/blackmagic-debug/blackmagic>, with one change in
`./src/platforms/stlink/platform.c`.

Replace:

```c
if ((rev & 0xff) > 1U) /* Reconnect USB */
    gpio_set(GPIOA, GPIO15);
blackmagic_usb_init();
```

with:

```c
/* Enable AFIO clock & disable JTAG so PA15 becomes a standard GPIO */
rcc_periph_clock_enable(RCC_AFIO);
gpio_primary_remap(AFIO_MAPR_SWJ_CFG_JTAGDISABLE, 0);

/* Configure PA15 as GPIO Output and drive it HIGH to turn ON Q700 */
gpio_set_mode(GPIOA, GPIO_MODE_OUTPUT_2_MHZ, GPIO_CNF_OUTPUT_PUSHPULL, GPIO15);
gpio_set(GPIOA, GPIO15);

blackmagic_usb_init();
```

### 2. Flash the STM32F405 main MCU

Connect the board over USB. The STM32F103 now enumerates as a Black Magic Probe;
use it to flash the STM32F405 over SWD.
