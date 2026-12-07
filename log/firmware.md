# 2026-11-16

Begin firmware project log.

# 2026-11-30

yo i might have procrastinated a bit.

> After creating the project in STM32CubeMX, be sure to set the Toolchain/IDE to CMake as that is what we will be using. You could also just use Make ig.

> I adapted the contents of the following two tutorials to work for this project specifically; In order to prove understanding, I have kept this logbook to explain my thought process: [How to use FDCAN | ST Community](https://community.st.com/stm32-mcus-60/how-to-use-fdcan-to-create-a-simple-communication-with-a-basic-filter-132821), [CAN Loopback Mode + Filter Setup | ControllersTech](https://www.youtube.com/watch?v=JfWlIY0zAIc&list=PLfIJKC1ud8giLEQkbv5K1iwSzfbpdpGjD&index=34).

> For future projects peripheral config should actually be split up into different files (espeically if there are a lot of peripherals being used). We can achieve this by going under the Project Manager > Code Generator > Generated files and toggle `Generate peripheral initialization as a pair of '.c/.h' files per peripheral`. I've opted to not do this until I get more comfortable working with STM32's however.

I enabled `FDCAN1` on the MCU (STM32H533RE) and set the `Frame Format` to `FD mode with BitRate Switching`. This project could be pretty easily completed in `Classic mode` (as we're only transmitting a small amount of basic data) but I think they told us to use FD so that's what I'm doing here. All other settings including the `Clock Divider`, `Mode`, `Nominal Baud Rate`, etc. were left as is (I didn't feel like messing with them for now, default setting should be sufficient). `FDCAN1 Interrupt 0` and `FDCAN1 Interrupt 1` were enabled in the NVIC Settings tab for `FDCAN1`.

> We could enable `Loopback mode` on the MCU if we want to test it. For now I have left this disabled but we can enable it later if desired. See [this link](https://community.st.com/stm32-mcus-60/guide-to-can-bxcan-can2-0-configuration-in-loop-back-mode-on-stm32-mcus-146788) for more. If we do use loopback, we should be able to simply short the `CANH` and `CANL` lines together with a 120 ohm resistor.

> After adjusting these settings STM32CubeMX asked if it could automatically resolve some clock errors that if found under the `Clock Configuration` tab. I let it do so; I am unsure of what it changed but I trust my boi CubeMX.

# 2026-12-01

I started by adding some basic constants for CAN.

I then went on to setup the on-board user LED, push-button, and a UART communication channel. These are purely for debugging purposes and the code should probably be removed if this were to go into prod. I mostly followed [this tutorial](https://community.st.com/stm32-mcus-60/how-to-use-register-callbacks-in-stm32-119508) for the specific UART settings as well as my notes from the onboarding. Note that I changed the onboard HCLK speed to 250 MHz to use a 1 second time base with the UART settings that the tutorial specified. This caused CubeMX to update a few other clock settings automatically.

I also went ahead and setup a timer (`TIM2`) to prep for creating the WDT.

For now I've basically setup the tutorial's code; I'll probably have to make some stupid changes later but that's a future me problem (like idek what the hell the timer is doing, i probably don't even need it for the WDT lowk).

I have no idea if the UART setup is correct since I don't have a board to test on.

> questions
> 1. Do I need to enable the `TIM2 global interrupt` in the NVIC interrupt table?

# 2026-12-02

ahahhahahahhahahh

for building I decided to use CMake instead of Make. Had some trouble with getting it to work (IE idk how to use it and was being dumb instead of reading the docs).

Basically for building:
1. Check that the CMake preset file generated (by CubeMX): `cmake --list-presets`
2. If so set the preset to Debug `cmake --preset Debug`
3. Build the project: `cmake --build build/Debug`
   1. I spent like 20 mins on this part lmao I didn't realize the the preset generated it's own directory under `build/`. I was genuinely so confused as to why `CMakeCache.txt` was missing; note that we can find files that match that name with the command `find . -name CMakeCache.txt` in the future
4. Deploy the `.elf` file to the STM:

# 2026-12-06

lock in lock in lock in lock in lock in lock in lock in lock in

okay so basically i might be cooked lets see if we can acc finish this proj in time lmao

alr so as it turns out per [this article](https://wiki.st.com/stm32mcu/wiki/Getting_started_with_WDG) i legit don't even need `TIM2` to implement my own WDT. Basically I just gotta enable it in CubeMX and just refresh the 7-bit downcounter every loopcycle (pet the dawg). i'll implement this later as I want to do this only after I have successfully transmitted a CAN frame (also it seems p ez). Also for now i'm not going to remove `TIM2` since it seems chill where it is (might wanna use it for debugging later we'll see).

also I added the CAN config like on thursday but forgor to commit it so doing that rn

we have two faults we need to be aware of: `BMS_FAULT` and a `IMD_FAULT`. We'll use one input pin for each:
- `PC4` - `BMS_FAULT` - name: `BMS_FAULT_INPUT`
- `PC5` - `IMD_FAULT` - name: `IMD_FAULT_INPUT`

I used [this article](https://wiki.st.com/stm32mcu/wiki/Getting_started_with_EXTI) to configure `EXTI` for the pins.

both pins are set to `EXTI` mode w/ rising edge trigger detection.

> TODO I don't think these are the actually input pins that were configured for PCB2, however it is trivial to change them since all that needs to be done is rename the correct pins to the names specified above and regenerate the code (the pin's "User Label")

note that when an interupt is fired, all that happens in the CB func is that I set a state flag that says the interrupt has been fired and save the data. the CAN transmission happens in the main while loop (b/c doing a whole CAN transmission in an interrupt CB is dumb)

> NOTE what data do I need to send over the CAN line?? idk for now i'll just include a message in the data ig

i'll write the full CAN protocol in the main README of this project.

okay so figuring out the WDT timings are kinda whack, the formulas are:

```
tick = 4096 × prescaler / PCLK
timeout = tick × (reload − 63)
```

after some computations, the best timeout window that seemed reasonable (that I could also achieve with a 250 MHz HCLK) was 14 -> 33.5 ms so that's what I decided to go for.

> NOTE I still have some confusion about how all of these timings work and what variables aeffect what. Also, since this is a safety-critical system we should probably have used the IWDG since it's clocked independent of the main clock but idk this should (in theory) be fine since we should only have to reset the device if there's a software issue that takes longer than ~20 ms to resolve

---

okay so am kinda dumb basicall the CAN frames need to b transmitted at ~10 Hz per the proj brief. I didn't realize it but that's controlled by how often they are sent in the main while loop. we can acctually use `TIM2` that I added for debugging earlier to do this. Basically we'll just enable its interrupt and have it fire every 0.1 s (10 Hz). For configuring my boi TIM I used [this article](https://wiki.st.com/stm32mcu/wiki/Getting_started_with_TIM).

anyways we got it done.

> NOTE I now realize I could have used `FlagStatus` instead of importing `bool` for my fault flags but oh well