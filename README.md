# Agent
Agent
cd $env:USERPROFILE\Downloads
Expand-Archive -Path wiesiek-android-v2.zip -DestinationPath AgentApp
cd AgentApp\wiesiek-android-v2\apk
./gradlew assembleDebug
adb install -r build\outputs\apk\debug\app-debug.apk
