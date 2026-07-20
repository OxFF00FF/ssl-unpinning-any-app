# SSL Unpinning with Androind studio + PCAPDroid

1. Скачать Android Studio Iguana (2023.2.1), в которой есть нужные версии API [uptodown](https://android-studio.en.uptodown.com/android/download/1001450043) или 
   [developer.android.com](https://developer.android.com/studio/emulator_archive?hl=ru) (в новых версиях может не быть нужных версий API)


2. Скачать и установить необходимые данные для работы студии, студия сама их установит.


3. Теперь нам нужно будет найти версию androind, которую можно будет рутировать. 
   Когда все установится, нажать `More actions` > `Vtirtual Device Manager` нажать + и добавить новое устройство. 
   В категории `Phone` найти телефон в котором есть значок `Play Store` и нажать `Next`, и выбрать нужную версию Android API. 
   У нужной нам версии в колонке `Target` должно быть написано `Android xx.x (Google APIs)` это нам подходит. 
   Если на предыдущем шаге выбрали телефон, но у него нигде нет Google APIs, то это не подходит, выБерите другой.
   Для меня подошел `Pixel6` и `Pixel6 pro` в котором все работает, хоть у них нет значка Play Store, но есть нужная версия API.


4. Когда найдёте подходящую версию, нужно ее скачать нажав на значок скачивания. Я выбрал версию `Q` с `API level 29`.
   На других версия тоже по идее должно работать, но я проверил только на этой. И нажать `Next`, AVD name можно не менять и нажать `Finish`.
   И у появившегося устройства нажать кнопку `Start`.

   Остальные настройки можно не трогать. Единствннное что можно поменять это в `Emulated Performance` в `Graphics` выбрать прцессор или видеокарту, но я оставляю `Automatic`.
   И выбрал тип загрузки `Quick Boot`, чтобы телефон стартовал с того места когда я его выключил, а не с самого начала.
    
   #Важно!
   Чтобы эмулятор запустился на диске С должно быть около 10гб свободного места, если вы установили Android Studio по пути по умолчанию.
   Если места недостаточно, то при загрузке индикатор загрузки может просто пропасть или дойти до конца, но телефон не запустится, при этом никаких ошибок или предупреждений не будет.
   Если всетаки эмулятор не запускается, нужно выяснить причину. Вы можете запустить эмулятор из командной строки и увидеть сообщение об ошбике.
   Для этого нужно найти папку с `emulator.exe` котоырй может быть в папке `%localappdata%\Android\Sdk\emulator` или `...\android-sdk\tools`.
   Выполнить команду в этой папке `emulator.exe -avd <название устройства> -netspeed full -netdelay none`.
   Название можно посмотреть командой `emulator.exe -list-avds`
   В моем случае не хватало свободного места, я удалил лишнее и эмулятор запустился.


5. Проверить что путь до `adb.exe` указан в системных переменных, тоесть чтобы команда `adb` была доступна из любого места.


6. После запуска эмулятора проверить что он есть `adb devices`.


7. Проверить рут права можно командой `adb shell` и внутри `whoami` (показывает права доступа). Если будет `root` то можно ставить `magick` (у меня сразу так было). 
   Можно еще проверить есть ли рут права командой `su`. Если рут права есть, то в конце $ поменяется на # а если нет, то будет ошибка и написано 'Permission denied'.


8. Если рута нет, то надо скачать [rootAVD](https://gitlab.com/newbit/rootAVD). 
   Внутри архива в папке есть bat файл, нужно в этой папке выполнить `rootAVD.bat ListAllAvds`
   Результат будет примерно такой:
    ```
    ...
    Command Examples:
    rootAVD.bat
    rootAVD.bat ListAllAVDs
    rootAVD.bat InstallApps
        
    rootAVD.bat system-images\android-29\google_apis\x86\ramdisk.img
    rootAVD.bat system-images\android-29\google_apis\x86\ramdisk.img FAKEBOOTIMG
    rootAVD.bat system-images\android-29\google_apis\x86\ramdisk.img DEBUG PATCHFSTAB GetUSBHPmodZrootAVD.bat system-images\android-29\google_apis\x86\ramdisk.img restore
    rootAVD.bat system-images\android-29\google_apis\x86\ramdisk.img InstallKernelModules
    rootAVD.bat system-images\android-29\google_apis\x86\ramdisk.img InstallPrebuiltKernelModules
    rootAVD.bat system-images\android-29\google_apis\x86\ramdisk.img InstallPrebuiltKernelModules GetUSBHPmodZ PATCHFSTAB DEBUG
    ```
    Нам нужна первая команда которую нужно выполнить, в моем случае это `rootAVD.bat system-images\android-29\google_apis\x86\ramdisk.img`

    Результат будет примерно такой:
    ```
    [*] Set Directorys
    [*] Testing for write permissions
    [-] creating TEMPFILE File
    [-] deleating TEMPFILE File
    [^!] NO elevated write permissions are needed to access $ANDROID_HOME
    [-] Test IF ADB SHELL is working
    [-] ADB connection possible
    [-] In any AVD via ADB, you can execute code without root in /data/data/com.android.shell
    [*] Testing the ADB working space
    [!] /data/data/com.android.shell is available
    [*] Cleaning up the ADB working space
    [*] Creating the ADB working space
    [*] looking for Magisk installer Zip
    [*] Push Magisk.zip into /data/data/com.android.shell/Magisk
    [-] C:\Users\user\Downloads\rootAVD-master\Magisk.zip: 1 file pushed, 0 skipped. 237.7 MB/s (12526383 bytes in 0.050s)
    [-] Backup exists already
    [*] Push ramdisk.img into /data/data/com.android.shell/Magisk/ramdisk.img
    [-] C:\Users\user\AppData\Local\Android\Sdk\system-images\android-29\google_apis\x86\ramdisk.img: 1 file pushed, 0 skipped. 981.7 MB/s (1220597 bytes in 0.001s)
    [-] Copy rootAVD Script into Magisk DIR
    rootAVD.sh: 1 file pushed, 0 skipped. 6.2 MB/s (83326 bytes in 0.013s)
    [-] run the actually Boot/Ramdisk/Kernel Image Patch Script
    [*] from Magisk by topjohnwu and modded by NewBit XDA
    [!] We are in a ranchu emulator shell
    [-] Api Level Arch Detect
    [-] Device Platform is x86 only
    [-] Device SDK API: 29
    [-] First API Level: 28
    [-] The AVD runs on Android 10
    [-] Switch to the location of the script file
    [*] Looking for an unzip binary
    [-] unzip binary found
    [*] Extracting busybox and Magisk.zip via unzip ...
    [*] Finding a working Busybox Version
    [*] Testing Busybox /data/data/com.android.shell/Magisk/lib/x86/libbusybox.so
    [!] Found a working Busybox Version
    [!] BusyBox v1.36.1-Magisk (2023-09-02 05:30:11 PDT) multi-call binary.
    [*] Move busybox from lib to workdir
    [-] Checking AVDs Internet connection...
    [!] AVD is online
    [!] Checking available Magisk Versions
    [?] Choose a Magisk Version to install and make it local
    [s] (s)how all available Magisk Versions
    [1] local stable '26.4' (ENTER)
    [2] stable 30.6
    [3] canary 30.6
    ```
   Нужно нажать enter. Эмулятор должен закрыться и после перезапуска в приложениях появится `Magick`, нужно его открыть.
   Если будет сообщение `Requires Additinal Setup` нажмите ок, телефон перезагрузится.
   Если эмулятор не запустился, запустите вручную.


9. В консоли выполнить `adb shell` и `su`. В приложении появится запрос на рут права, нужно подтвердить.


10. Скачать плагин [LSPosed (zygisk)](https://github.com/LSPosed/LSPosed/releases) не распаковывая перетащить его в эмулятор (появится в папке downloads).
   В `Magick` зайти в `Modules`, нажать `Install from storage`, выбрать этот архив, нажать ок когда загрузится нажать `Reboot`.
   После перезагрузки телефона в шторке появится `Lsposed` нажмите на него и в приложении зайдите в `Modules`.


11. Скачать и перетащить apk файл в эмулятор [TrustMeAlready](https://github.com/ViRb3/TrustMeAlready/releases) и [sslunpinning](https://github.com/Xposed-Modules-Repo/io.github.tehcneko.sslunpinning/releases). Они появятся в Lsposed


12. Скачать и перетащить apk файлы в эмулятор [PCAPdroid](https://github.com/emanuele-f/PCAPdroid/releases) и [PCAPdroid-mitm_v1.4_x86](https://github.com/emanuele-f/PCAPdroid-mitm/releases)


13. В PCAPdroid зайти в настройки, включить `TLS Decryption` и в `Decrypt rules` выбрать приложния которые нужно дешифровывать.
    В `Lsposed` в модулях включить `TrustMeAlready` и `sslunpinning` и выбрать приложения которые нужно дешифровывать.


14. После этого в PCAPdroid можно запустить отслеживание трафика.


Иногда даже после этих действий приложение полностью может не дешифроваться, чтобы это решить можно попробовать оставить только `TrustMeAlready` или только `sslunpinning` в `Lsposed`.
Ещё в `PCAPdroid` можно попробовать убрать приложение из `Decrypt rules` и делать правила дешифрования только для конкретных запросов.
