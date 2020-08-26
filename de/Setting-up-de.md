Installation


Schritt_01: 

> Hintergrundinfos gibt es hier: 
> https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/

Fange mit dieser Datei an. 
https://dl.espressif.com/dl/esp-idf-tools-setup-2.3.exe

Schritt_02:

![Schritt_02](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/Schritt_02.png)

Schritt_03:

wenn das so aussieht ist es toll.
wenn du in dieser Maske irgendwas von Python 3.7-32bit oder 2.7 liest: bitte die Installation abbrechen, sämtliche Python Versionen deinstallieren, und Setup neu aufrufen.
wir haben massive Probleme festgestellt wenn dieser Punkt missachtet wird.
Python 3.7 ist OK
Python 3.8 ist OK
jeweils die 64 bit Versionen. 

![Schritt_03](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/Schritt_03.png)

Schritt_04:

bei diesem Bild ist es weniger tragisch

![Schritt_04](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/Schritt_04.png)

Schritt_05:


https://dl.espressif.com/dl/esp-idf/releases/esp-idf-v4.1.zip

herunterladen und entpacken. 
das Verzeichnis: C:\Users\mail\Desktop\esp-idf muss zwingend ohne Leerzeichen, ohne Umlaute sein !
mir persönlich gefällt C:\Users\mail\esp-idf besser
weil ich den Ornder nicht auf dem Desktop haben möchte.

![Schritt_05](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/Schritt_05.png)


Schritt_06:

C:\Users\mail\ .espressif
auch dieser Ordner darf keine Umlaute oder Leerzeichen haben

![Schritt_06](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/Schritt_06.png)

Schritt_07:

![Schritt_07](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/Schritt_07.png)

Schritt_08:

![Schritt_08](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/Schritt_08.png)

Schritt_09:

![Schritt_09](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/Schritt_09.png)

Schritt_10:

![Schritt_10](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/Schritt_10.png)

Schritt_11:

![Schritt_11](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/Schritt_11.png)





> Schritt_12:
> idf.py menuconfig
> idf.py build
> https://docs.espressif.com/projects/esp-idf/en/latest/get-started/index.html#step-6-connect-your-device
> https://docs.espressif.com/projects/esp-idf/en/latest/get-started/establish-serial-connection.html
> https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
> https://www.ftdichip.com/Drivers/VCP.htm
> https://github.com/espressif/esp-iot-solution/blob/master/documents/evaluation_boards/ESP-Prog_guide_en.md#introduction-to-the-esp-prog-board
> idf.py flash
> idf.py monitor
> so, hier könnte man von der Kommandozeile aus bereits arbeiten. 
>![Schritt_12](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/Schritt_12.png)

Schritt_13:
Installation von Eclipse.
Wir haben einen schnelleren Weg jetzt: 
https://github.com/ISOMAX/ISOMAX-DevKit-Hardware/raw/master/download/eclipse-cpp-2020-06-R-win32-x86_64_with_jdk-14.0.2_windows-x64_bin_with_Espressif_IDF_Plugin_for_Eclipse_v1.2.1.zip

man entpackt das auf c:\
und ruft die eclipse.exe im Verzeichnis c:\eclipse auf. 

kein Java, kein Eclipse Plugin mehr installieren, ist alles drin. 

Schritt 23:


Jetzt kann man Eclipse wirklich starten: 

den vorgeschlagenen Workspace können wir für den Anfang übernehmen: 

![23](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/23.png)

Schritt 24:

hier wählen wir rechts oben "Workbench"

![24](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/24.png)

Schritt 25:


https://docs.espressif.com/projects/esp-idf/en/latest/get-started/eclipse-setup.html

https://github.com/espressif/idf-eclipse-plugin/blob/master/README.md

https://github.com/espressif/idf-eclipse-plugin/blob/master/README.md#installing-idf-plugins-using-update-site-url


![25](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/25.png)

Schritt 26:

![26](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/26.png)

Schritt 27:

![27](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/27.png)

Schritt 28:

![28](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/28.png)

Schritt 29:

![29](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/29.png)

Schritt 30:

![30](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/30.png)

Schritt 31:

![31](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/31.png)

Schritt 32:

Install anyway

![32](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/32.png)

Schritt 33:

Accept

![33](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/33.png)

Schritt 34:

Restart

![34](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/34.png)

Schritt 35:

Workbench

![35](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/35.png)

Schritt 36:


![36](htts://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/36.png)

Schritt 37:

IMMER wenn man einen neuen Workspace aufmacht:
IMMER
https://github.com/espressif/idf-eclipse-plugin/blob/master/README.md#installing-esp-idf-tools


![37](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/37.png)

Schritt 38:

sollte dann so aussehen. 

![38](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/38.png)

Schritt 39:

Zeit für das erste Projekt. 



![39](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/39.png)

Schritt 40:

![40](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/40.png)

Schritt 41:

![41](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/41.png)

Schritt 42:

https://github.com/espressif/idf-eclipse-plugin/blob/master/README.md#configuring-launch-target

![42](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/42.png)

Schritt 43:

![43](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/43.png)

Schritt 44:

https://github.com/espressif/idf-eclipse-plugin/blob/master/README.md#viewing-serial-output

![44](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/44.png)

Schritt 45:

https://docs.espressif.com/projects/esp-idf/en/latest/api-reference/peripherals/ledc.html

![45](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/45.png)

![45a](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/45a.jpeg)


Schritt 46:

jetzt richten wir JTAG ein. 

https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/jtag-debugging/configure-wrover.html

https://github.com/espressif/esp-iot-solution/blob/master/documents/evaluation_boards/ESP-Prog_guide_en.md

![46](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/46.png)


![46a](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/46a.jpeg)

![46b](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/46b.jpeg)

![46c](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/46c.jpeg)


https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/jtag-debugging/configure-other-jtag.html




Schritt 47:

openocd --version

![47](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/47.png)

Schritt 48:

https://docs.espressif.com/projects/esp-idf/en/v4.0-beta2/api-guides/jtag-debugging/index.html

openocd -f interface/ftdi/esp32_devkitj_v1.cfg -f board/esp-wroom-32.cfg

https://docs.espressif.com/projects/esp-idf/en/v4.0-beta2/api-guides/jtag-debugging/index.html

falsch: openocd -f board/esp32-wrover-kit-3.3v.cfg

falsch: https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/jtag-debugging/index.html

![48](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/48.png)

Schritt 49:

https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/jtag-debugging/debugging-examples.html#jtag-debugging-examples-eclipse

https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/jtag-debugging/using-debugger.html#jtag-debugging-using-debugger-eclipse

![49](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/49.png)

Schritt 50:

![50](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/50.png)

Schritt 51:

![51](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/51.png)

Schritt 52:

![52](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/52.png)