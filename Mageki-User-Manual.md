# User Manual

Mageki can connect to [ongeki-io](https://github.com/Sanheiii/ongeki-io) using mobile devices. Since you've arrived at this page, you're probably eager to get started! However, first, you need completed your game configuration. If you haven't set it up yet, please refer to:  
### [Latest and Most Popular Game Download and Configuration Guide!](https://sddt-dist.sys-all.xyz/145/app/SDDT_1.45.01_20240401114514_0.app)  
Once the game is properly configured and running, you can proceed with the steps below.

### Important Notes:
- Timeliness
  - The content of this page may be slightly behind the Chinese version of the wiki, and the final meaning will be based on the Chinese version of the wiki.
- Compatibility
  - This guide is only applicable to the configuration of [Mageki](https://github.com/Sanheiii/Mageki). Please do not use this guide for other controllers!!! —It's Useless.
- Before Configuration
  - You must let your game connect to any gameserver / at the animation screen before configuration. If the game doesn't run beforehand, it still won't work after you configuration the mageki.
  - I __suggest__ using a clean, unmodified version of the game to configure Mageki. If you're using a pre-configured package (like other controllers), you may encounter strange issues preventing normal setup or in the gameplay.
- The [blue text](https://sddt-dist.sys-all.xyz/145/app/SDDT_1.45.01_20240401114514_0.app) in the guide
  - All the [blue text](https://sddt-dist.sys-all.xyz/145/app/SDDT_1.45.01_20240401114514_0.app) in this guide is clickable. If you're STUCK at any step, feel free to press the magical blue button PLZ.
- Necessity
  - This guide is an essential "Getting Started" chapter for Mageki. If you find you can't connect after the initial setup, please start troubleshooting from the possible issues section.

# Getting Started

Please go to the __[release page](https://github.com/Sanheiii/Mageki/releases)__ to download the necessary files. I recommend downloading the __[latest version](https://github.com/Sanheiii/ongeki-io/releases/latest)__ (Why would anyone deliberately download older versions?).
### Installation Instructions
- Android
  1. Download __mageki_x.x.x.apk__ from the [release page](https://github.com/Sanheiii/Mageki/releases/latest).
  2. Open it on your Android device to install the app.
- iOS
  - Follow the instructions on the [release page](https://github.com/Sanheiii/Mageki/releases/latest).
- UWP
  - Debugging touch-enabled devices is unavailable. If you need this feature, please compile it yourself, debug, and submit a pull request.

### Configuring ongeki-io
1. Extract the contents of the __MU3Input_x.x.x.zip__ file you downloaded from the [release page](https://github.com/Sanheiii/Mageki/releases) into the __SDDT\package__ directory.
2. Modify the __segatools.ini__ file under the __[mu3io]__ and __[aimeio]__ sections. If these sections don't exist, add them:
```ini
[mu3io]
path = MU3Input.dll

[aimeio]
path64 = MU3Input.dll
```
3. Run __IOConfig.exe__ and configure it according to the __[IOConfig guide](https://github.com/Sanheiii/Mageki/wiki/IOConfig%E8%AF%B4%E6%98%8E)__.
4. Step 3 is crucial. If you don't modify this file to match your device, you'll likely be back here reading this a second time.

After successfully connecting to IO, the __Connect(连接)__ → __Status(状态)__ icon should display __Connected(已连接)__.  
__After testing, close IOConfig before starting the game.__

<br/>

### Instructions for Use
- Open the app on Android or on iPhone/iPad, long-press the settings button to scan Aime cards.
- On Android or iPad, long-press the settings button. On iPhone, cancel card scanning to simulate card reader.
- Tapping the button or its surrounding area can also trigger the button.
- After hiding buttons in the settings, you can use it as a standalone lever, card reader, or side button.
- You can place some tactile tape on the middle of your controller buttons for easier button identification (based on user feedback).

<br/>

# Possible Issues

__The following solutions assume your game ran properly before configuring Mageki, and even then, they may not work. Stay calm and take it easy.__
### Game doesn't run properly after extracting MU3Input
Try extracting the contents of __configs.zip__ into the __package__ folder.
### Lever unresponsive or misaligned after entering the game
While in the game, click the __Settings__ button in Mageki to open the settings page, then press __Test Button__. Exit Mageki’s settings page. Follow the instructions on the game’s Test page to enter __レバー設定__, move the lever left and right until the hexadecimal values stop changing in the Test page. Save and exit the Test page.
### Wired connection not working
- Android
  - Ensure the cable is properly connected to your Android device, and that Developer Mode is enabled.
  - Ensure your computer detects your Android device, and follow [this guide](https://www.xda-developers.com/install-adb-windows-macos-linux/) to install and run ADB with the command `adb forward tcp:4354 tcp:4354`.
  - Ensure the port number on your device matches the value set in [__IOConfig__](https://github.com/Sanheiii/Mageki/wiki/IOConfig%E8%AF%B4%E6%98%8E).
  - Launch the game or IOConfig.exe, and you should see the  __Connect(连接)__ → __Status(状态)__ icon should display __Connected(已连接)__.
- iOS
  - Download the i4Tools software [__i4Tools__](https://www.i4.cn/) on your computer and ensure your device is displayed successfully.
### Wireless connection not working
  - Ensure both devices are on the same local network.
  - If it still doesn't work, it's not meant to be —switch to a wired connection.
### Card swiping issues
  - Check if the device value in IOConfig includes Aime for card reader.
  - Check if your device supports NFC (this determines whether you can use your mobile device to read cards; if it doesn't, don't use NFC).
  - Ensure that the Aime number is correctly entered in your device settings and in the game's device/aime.txt file (Aime numbers should be 20 digits long and cannot start with a 3).
  - If long-pressing the settings button doesn't work, try pressing the Enter key on your keyboard. This requires first ensuring the Aime number in the game’s device/aime.txt file is valid.
### IOConfig.exe Cannot Run, Requires Windows App Runtime 1.5
  - Download the [__MS Redistributable Component__](https://aka.ms/windowsappsdk/1.5/1.5.240802000/Microsoft.WindowsAppRuntime.Redist.1.5.zip) and install the four APPX files within it.
  - If your MSIX component cannot be installed by double-clicking, it indicates an issue with your MS Store. This is not our problem, and we recommend searching for solutions on Google. We do not provide support for this issue.
### You've Installed Windows App Runtime, but IOConfig.exe Shows a White Screen (Resolved) or Still Won't Work
  - First, delete the `mu3input_config.json` file in the directory.
  - Check if you are using the latest version; the latest Mageki update has resolved this issue.
  - Try using the version with the `SelfContained` suffix.
<br/>

# User-Reported Issues (Unverified)

This section contains unverified issues reported by users. While the exact causes have not been investigated, these reports might be useful if you are encountering similar issues. If you have insights on these problems, please consider creating a new issue and sharing your solution.

### Connecting to the Mageki Client with UDP Mode Gets Stuck on the Loading Screen (Cause Unknown) [**MAGEKI-ISSUE-26**](https://github.com/Sanheiii/Mageki/issues/26)
- **Workaround**: Switch to TCP mode for connection and gameplay.

### Game Fails to Load When Using Mageki's MU3Input.dll (Cause Unknown) [**MAGEKI-ISSUE-29**](https://github.com/Sanheiii/Mageki/issues/29)
- **Workaround**: Completely remove all wireless connection options in IOConfig, keeping only the wired connection option.

<br/>

# Still can't figure it out?
  - Read the above guide again.
  - Clearly list the issue and the configurations you've done so far. Stay calm and kindly ask for help in the QQ group.
  - If you don’t have QQ, you can open an issue in this project. We support issues in both Chinese and English, but please first check that your question isn’t already answered in our Chinese wiki (as the English wiki may be slightly behind the Chinese one).
  - Check if you downloaded the correct software version. Make sure you downloaded the software from the links in this wiki and not from other sources like Google.
