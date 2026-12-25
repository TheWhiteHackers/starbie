> [!CAUTION]
> This is my first hardware project!

# Starbie!

## A tiny motion-controlled digital pet, basically a desktop Tamagotchi. Totally not a Starboy.
### Part of the Half Life program!

In my version, I went with a **star and space theme**! Using the image converter in KiCad, I added stars, aliens, and space objects to the PCB. I also replaced the default pet in the Arduino code with my own custom **32×32 star pet**, drawn using Piskel to match the space theme.

**Tools & sites used:** KiCad (Image Converter, Schematic Editor, PCB Editor), GitHub, Canva, Arduino IDE, and Piskel.

## How It Works & Controls

Starbie runs on a **Seeed XIAO ESP32-C3** with a 128×64 OLED screen, an MPU6050 motion sensor, a DHT11 temperature/humidity sensor, and two mechanical switches (buttons). It wanders across the screen, reacts to tilts and shakes, and saves its **Joy**, **Energy**, and **Fullness** stats (0–100) to flash memory so progress persists across reboots without draining while sitting idle.

* **Pet View (Default):** Starbie walks back and forth across the screen with a blinking sparkle.
  * **Shake:** Wakes Starbie up if napping, plays a shake animation, and updates stats (`Joy +5`, `Energy -2`, `Fullness -1`).
* **Radial Menu (`Button 1`):** Opens a 4-way menu that auto-calibrates to the angle you're holding the board. Tilt to move the ball into a sector and press `Button 1` again to confirm:
  * **NAP (Top):** `Joy +1`, `Energy +18`, `Fullness -4` — sleeps for 48 seconds with floating `z`s.
  * **PLAY (Right):** `Joy +12`, `Energy -9`, `Fullness -5` — runs two fast laps with rising hearts.
  * **DANCE (Bottom):** `Joy +3`, `Energy +2`, `Fullness +18` — wiggles and jumps.
  * **PET (Left):** `Joy +7`, `Energy 0`, `Fullness 0` — jumps and emits hearts.
* **Stats View (`Button 2`):** Toggles a screen showing progress bars for `JOY`, `ENERGY`, and `FULL`, plus live temperature (`°C`) and humidity (`%`) from the DHT11.

#### Schematic Editor
![schematic editor](imgs/schematiceditor.png)

#### PCB Editor
![pcb editor](imgs/pcbeditor.png)


| Item | Qty | Supplier | Cost/Item | Link |
| :--- | :---: | :---: | :---: | ---: |
| XIAO ESP32 C3 | 1 | seedstudio | 4.99 | https://www.seeedstudio.com/Seeed-XIAO-ESP32C3-p-5431.html |
| MPU6050 | 1 | amazon | 8.59 | https://www.amazon.com/EC-Buying-Accelerometer-Gyroscope-Module16-Bit/dp/B0B3D6D1KD/ref=sr_1_6_sspa?crid=1UHFTGPFOG1UD&dib=eyJ2IjoiMSJ9.QgUAPnMkzvnsyO_830IOC11NpJLSYo8LYiT1UnGSclAUuc7p8kFT5hM6i5Fv3c441AQLoO4QaxAT_3ujEhGRZoggVOTiDJGHKDmxGgk9YA1Q-PyvHEWuIFQ8tbj3rtLv0pr14LfCH9doxil0Pu-zXavXPSW0NpBGLjyRyDPMo-2azthX9we2eWW1aCJk_K_p4wPN1Ystvc2_8xDwzPYfOv62KXk9n-W5bxPxPzKiiGo74bOpCG47GsxLizNuAFyClIB4MNSlTtVhI4mjfadarNv8mdyXmeoT0wniL6JJM6E.d3PWXk9VY5BSKOidnAUC8rEbYhM8L2fpiQMIXdt78FI&dib_tag=se&keywords=10pcs+GY-521+MPU-6050+MPU6050+3+Axis+Accelerometer+Gyroscope+Module+6+DOF+6-axis+Accelerometer+Gyroscope+Sensor+Module+16+Bit+AD+Converter+Data+Output+IIC+I2C+for+Arduino&nsdOptOutParam=true&qid=1791768588&s=industrial&sprefix=10pcs+gy-521+mpu-6050+mpu6050+3+axis+accelerometer+gyroscope+module+6+dof+6-axis+accelerometer+gyroscope+sensor+module+16+bit+ad+converter+data+output+iic+i2c+for+arduino%2Cindustrial%2C155&sr=1-6-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9tdGY&psc=1 |
| DHT11 | 1 | amazon | 9.93 | https://www.amazon.com/dp/B0BLG7R99R |
| 0.96 OLED | 1 | amazon | 5.99 | https://www.amazon.com/dp/B0GBVWBWCR |
| MX Switches | 1 | amazon | 3.39 | https://www.amazon.com/gp/product/B0H1WZVGMX/ref=ox_sc_act_title_1?smid=A1LG9GTY1UJE9S&psc=1 |
| Keycaps | 1 | amazon | 9.99 | https://www.amazon.com/gp/product/B0CQ2YVQK7/ref=ox_sc_act_title_3?smid=A1T1IN9BGLZH2U&psc=1 |
| Resistor | 1 | amazon | 4.57 | https://www.amazon.com/gp/product/B0B4JFPHTW/ref=ox_sc_act_title_1?smid=A2XLLJ8HYD6SMA&th=1 |
| PCB | 1 | jlcpcb | 10 | https://www.jlcpcb.com/ |
| | | | | |
| Total | 1 |    |  57.45  |   | 
