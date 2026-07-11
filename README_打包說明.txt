肥吉雷電戰機 Android App 專案

一、電腦安裝 Android Studio
二、解壓縮本專案
三、Android Studio 選擇 Open，打開 FeiJiRaidenAndroidApp 資料夾
四、等待 Gradle 同步完成
五、手機開啟「開發人員選項」與「USB 偵錯」，接上電腦後按綠色執行鍵測試
六、產生 APK：
    Build → Build Bundle(s) / APK(s) → Build APK(s)
七、APK 通常位於：
    app/build/outputs/apk/debug/app-debug.apk

遊戲檔案位置：
app/src/main/assets/game.html

之後修改遊戲，只需要替換 game.html 再重新打包。
此版本為離線 App，不需要網路即可遊玩。
