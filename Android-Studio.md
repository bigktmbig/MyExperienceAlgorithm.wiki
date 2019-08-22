========================================= note for install
1. Enable "Intel Virtual Technology" in BIOS Advanced setting
2. run file: C:\Users\MyPC\AppData\Local\Android\Sdk\extras\intel\Hardware_Accelerated_Execution_Manager\intelhaxm-android.exe
3. Copy tools.jar from C:\Program Files\Java\jdk1.8.0_121\lib to C:\Program Files\Java\jre1.8\lib
4. cd android && gradlew clean
5. npm start -- --reset-cache
6. react-native run-android
Sumary: cd android && gradlew clean && cd .. && npm start -- --reset-cache && .exit && react-native run-android
7. build apk: cd android && gradlew assembleRelease && cd ..
* build by gradlew: gradlew :buckWrapper
===========================================com.android.ddmlib.InstallException: ..... INSTALL_FAILED_VERSION_DOWNGRADE
* delete app install in device(both virtual device)
=================================================create debug.keystore
* cd android/app
* keytool -genkeypair -v -keystore debug.keystore -alias androiddebugkey -keyalg RSA -keysize 2048 -validity 10000
* Note: Is CN=big, OU=big, O=big, L=big, ST=VN, C=VN correct? y
=================================build dependence 
react-native link