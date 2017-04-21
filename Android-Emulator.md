**Run Android emulator with local webserver access**

`adb root && adb -s emulator-5554 remount && adb -s emulator-5554 push ~/Desktop/hosts /system/etc/hosts`


**References**

* http://stackoverflow.com/questions/17901692/set-up-adb-on-mac-os-x
* http://stackoverflow.com/questions/41117715/how-to-edit-etc-hosts-file-in-android-studio-emulator-running-in-nougat