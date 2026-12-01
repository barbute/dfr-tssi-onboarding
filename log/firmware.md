# 2026-11-16

Begin firmware project log.

# 2026-11-30

yo i might have procrastinated a bit.

> After creating the project in STM32CubeMX, be sure to set the Toolchain/IDE to CMake as that is what we will be using. You could also just use Make ig.

I enabled `FDCAN1` on the MCU (STM32H533RE) and set the `Frame Format` to `FD mode with BitRate Switching`. This project could be pretty easily completed in `Classic mode` (as we're only transmitting a small amount of basic data) but I think they told us to use FD so that's what I'm doing here. All other settings including the `Clock Divider`, `Mode`, `Nominal Baud Rate`, etc. were left as is (I didn't feel like messing with them for now, default setting should be sufficient). `FDCAN1 Interrupt 0` and `FDCAN1 Interrupt 1` were enabled in the NVIC Settings tab for `FDCAN1`.

> We could enable `Loopback mode` on the MCU if we want to test it. For now I have left this disabled but we can enable it later if desired. See [this link](https://community.st.com/stm32-mcus-60/guide-to-can-bxcan-can2-0-configuration-in-loop-back-mode-on-stm32-mcus-146788) for more.