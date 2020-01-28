Installation


Schritt 1: 

https://docs.espressif.com/projects/esp-idf/en/latest/get-started/

Schritt 2: 

https://docs.espressif.com/projects/esp-idf/en/latest/get-started/#get-started-get-prerequisites

![02](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/02.png)

Schritt 3:

https://docs.espressif.com/projects/esp-idf/en/latest/get-started/windows-setup.html

![03](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/03.png)

Schritt 4:

https://dl.espressif.com/dl/esp-idf-tools-setup-2.2.exe

![04](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/04.png)

Schritt 5:

![05](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/05.png)

Schritt 6:

![06](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/06.png)

Schritt 6a:

wenn das so aussieht ist es toll.
wenn du in dieser Maske irgendwas von Python 3.7-32bit oder 2.7 liest: bitte die Installation abbrechen, sämtliche Python Versionen deinstallieren, und Setup neu aufrufen.
wir haben massive Probleme festgestellt wenn dieser Punkt missachtet wird.

![06a](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/06a.png)

Schritt 7:

bei diesem Bild ist es weniger tragisch

![07](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/07.png)

Schritt 8:


![08](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/08.png)

Schritt 9:

WICHTIG !!
hier release/v4.0 wählen. Das ist der Release Candidate 4.0

das "latest" hat im Moment Probleme in der PWM Ansteuerung (Stand 2019-12)

Es handelt sich noch nicht um ein fertiges Release. (das wäre v3.3.1)
siehe:
https://github.com/espressif/esp-idf/releases
Noch wichtig:
das Verzeichnis: C:\Users\hoepffr\Desktop\esp-idf muss zwingend ohne Leerzeichen, ohne Umlaute sein !
mir persönlich gefällt C:\Users\hoepffr\esp-idf besser
weil ich den Ornder nicht auf dem Desktop haben möchte.

![09](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/09.png)

Schritt 10:

C:\Users\hoepffr\.espressif
auch dieser Ordner darf keine Umlaute oder Leerzeichen haben

![10](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/10.png)

Schritt 11:

![11](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/11.png)

Schritt 12:

![12](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/12.png)

Schritt 13:

![13](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/13.png)

Schritt 14:

![14](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/14.png)

Schritt 15:

![15](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/15.png)

Schritt 16:

idf.py menuconfig

idf.py build

https://docs.espressif.com/projects/esp-idf/en/latest/get-started/index.html#step-6-connect-your-device

https://docs.espressif.com/projects/esp-idf/en/latest/get-started/establish-serial-connection.html

https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers

https://www.ftdichip.com/Drivers/VCP.htm

https://github.com/espressif/esp-iot-solution/blob/master/documents/evaluation_boards/ESP-Prog_guide_en.md#introduction-to-the-esp-prog-board

idf.py flash

idf.py monitor


so, hier könnte man von der Kommandozeile aus bereits arbeiten. 


![16](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/16.png)

Schritt 17:



https://www.eclipse.org/

![17](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/17.png)

Schritt 18:

https://www.eclipse.org/downloads/

https://www.eclipse.org/downloads/packages/

https://www.eclipse.org/downloads/packages/release/2019-09/r

eclipse-cpp-2019-09-R-win32-x86_64.zip

mit der Eclipse Version 2019-12 haben wir Probleme beim Indexer festgestellt. 

Wir empfehlen daher die Version 2019-09. 

https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/2019-09/R/eclipse-cpp-2019-09-R-win32-x86_64.zip

CDT muss man nicht seperat installieren. das kommt bei diesem eclipse-cpp-2019-09-R-win32-x86_64.zip gleich mit. 



![18](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/18.png)

Schritt 19:

![19](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/19.png)

Schritt 20:

nun entpackt man das Eclipse zum Beispiel auf C:\eclipse. 
Ein Startversuch "eclipse.exe" wird feststellen dass eine Fehlermeldung aufgrund fehlendem JAVA kommt. 



![20](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/20.png)

Schritt 21:

Eclipse schlägt folgendes vor: 
https://download.eclipse.org/oomph/jre/ 
das verweist dann auf https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html und wenn man das runterladen will braucht man einen Account bei Oracle 

Da wir darauf keine Lust haben laden wir: 
https://www.java.com/de/download/manual.jsp
https://javadl.oracle.com/webapps/download/AutoDL?BundleId=240728_5b13a193868b4bf28bcb45c792fce896
Windows Offline (64-Bit)
jre-8u231-windows-x64.exe



![21](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/21.png)

Schritt 22:

![22](https://raw.githubusercontent.com/ISOMAX/ISOMAX-DevKit-Hardware/master/images/SettingUp/22.png)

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