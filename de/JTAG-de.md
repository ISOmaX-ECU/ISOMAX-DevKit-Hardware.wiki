# JTAG



## Schritt_01:

jetzt richten wir JTAG ein. 

https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/jtag-debugging/configure-wrover.html

https://github.com/espressif/esp-iot-solution/blob/master/documents/evaluation_boards/ESP-Prog_guide_en.md

![Schritt_26](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/46.png)


![Schritt_26a](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/46a.jpeg)

![Schritt_26b](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/46b.jpeg)

![Schritt_26c](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/46c.jpeg)


https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/jtag-debugging/configure-other-jtag.html




## Schritt_02:

openocd --version

![Schritt_27](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/47.png)

## Schritt_03:

https://docs.espressif.com/projects/esp-idf/en/v4.0-beta2/api-guides/jtag-debugging/index.html

openocd -f interface/ftdi/esp32_devkitj_v1.cfg -f board/esp-wroom-32.cfg

https://docs.espressif.com/projects/esp-idf/en/v4.0-beta2/api-guides/jtag-debugging/index.html

falsch: openocd -f board/esp32-wrover-kit-3.3v.cfg

falsch: https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/jtag-debugging/index.html

![Schritt_28](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/48.png)

## Schritt_04:

https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/jtag-debugging/debugging-examples.html#jtag-debugging-examples-eclipse

https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/jtag-debugging/using-debugger.html#jtag-debugging-using-debugger-eclipse

![Schritt_29](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/49.png)

## Schritt_05:

![Schritt_30](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/50.png)

## Schritt_06:

![Schritt_31](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/51.png)

## Schritt_07:

![Schritt_32](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/52.png)