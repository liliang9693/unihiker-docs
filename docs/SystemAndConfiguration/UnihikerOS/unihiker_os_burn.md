## **Burning tool**

To flash a system image from a computer, use the UNIHIKER Batch Tool or the command-line tool for your platform. Choose the tool based on the version of the image you want to flash. If your UNIHIKER M10 is already running V0.5.0 or later, you can also use [Recovery mode](./recovery-mode.md) to update from a USB flash drive or microSD card.

## **1.1 UNIHIKER Batch Tool**

The Batch Tool can flash up to 10 UNIHIKER boards at once. Use V2.4 or later for V0.5.0 or later system images, and Windows V2.3 for earlier system images.

| **System image version** | **Windows** | **macOS** | **Linux** |
| --- | --- | --- | --- |
| V0.5.0 or later | [Download](https://download3.dfrobot.com.cn/unihiker/Burner/UNIHIKER-Batch-Tool-v2.4.5-win.zip) | [Download](https://download3.dfrobot.com.cn/unihiker/Burner/UNIHIKER-Batch-Tool-v2.4.5-macos.zip) | [Download](https://download3.dfrobot.com.cn/unihiker/Burner/UNIHIKER-Batch-Tool-v2.4.5-linux.zip) |
| Earlier than V0.5.0 | [Download V2.3](https://download3.dfrobot.com.cn/unihiker/Burner/UNIHIKER_Batch_Tool_V2.3_2023.4_en.zip) or [browse Google Drive](https://drive.google.com/drive/folders/1JU73SOyN5VmpB6ilbxVNvCB9qXfc-Qo-?usp=sharing) | Use the [legacy command-line tool](#21-command-line-tool). | Use the [legacy command-line tool](#21-command-line-tool). |

Extract the ZIP file before opening the tool:

- **Windows:** Run `UNIHIKERBatchTool.exe` as an administrator.
- **macOS:** Open `UNIHIKERBatchTool.dmg`, drag the app into **Applications**, then open it from there.
- **Linux (Ubuntu 22.04 or later, x86-64):** In the directory containing the extracted `.deb`, run `sudo apt install ./UNIHIKERBatchTool_Linux.deb`. Open **UNIHIKER Batch Tool** from the applications menu. If the **USB Permission Setup** dialog appears, follow the prompts to install the rules, then disconnect and reconnect the board before flashing.

!!! warning
    V0.5.0 introduced a different Windows flashing driver. At startup, V2.4 detects and replaces the old driver with the new one. Once the new driver is installed, V2.3 cannot flash images earlier than V0.5.0 until the legacy driver is restored.

The screenshots below show the Windows V2.3 tool. Button labels may differ on other versions or platforms. With V2.4 or later, installation starts automatically after flashing.

### **1.2 Load OS file**

- Use the load button (**Load System File** on macOS and Linux) to select the system image (`.img`). Wait for the tool to finish verifying the image before flashing.

!!! note
    Keep the original image filename. If the filename contains an MD5 value, the Batch Tool uses it to verify the file. This may take 30 seconds to 5 minutes, depending on your computer. If the checksums do not match, download the image again.

![](img/7.Burn OS Image/1720595533519-240588b2-4722-4b7f-be5d-9a27c066674c.png)

### **1.3 Enter system image flashing mode**

- Before using the batch tool, please disconnect the UNIHIKER from the power source and remove the memory card.
- To enter flashing mode, hold down the Home button on the board and connect it to your computer via USB cable. The board will display a white screen and should be recognized as a new device by the software.
- Once the software has recognized the board as a new device, you can release the Home button. If you need to flash multiple boards at the same time, simply repeat the steps above for each board.

![](img/7.Burn OS Image/1720595551635-b2de2ce6-a76e-470e-9c41-a47839917be2.png)
![](img/7.Burn OS Image/1720595560307-32130b89-cd29-4b58-a7e9-28168be5633c.png)

### **1.4 Start burning**

- Once the board is recognized, start flashing the system image (**Start Flashing** on macOS and Linux, **Burn** in Windows V2.3). On Windows, the tool may need to install the driver before the first flash.

!!! note
    While the system image is being flashed, check the output information in the lower window. If it seems to be stuck at a certain step for more than 5 minutes, please refer to the troubleshooting section at the end of the page for possible solutions.

![](img/7.Burn OS Image/1720595579656-76e54276-2a76-4190-88d7-825d89b253ce.png)

### **1.5 Burning Completed**

- If you are flashing multiple boards, you will need to wait for each one to reach 100% or prompt an error before proceeding. Once the progress reaches 100%, the system image has been flashed.

![](img/7.Burn OS Image/1720595595184-7df036e7-9c21-49ab-8c90-3326e95a10ce.png)

### **1.6 Install System**

- **V2.4 or later:** There is no **Install** button. The board restarts and installs the system automatically after flashing finishes.
- **V2.3:** After all boards have finished flashing, click **Install** to restart the boards and install the system.
- The board may restart several times during installation, which usually takes about one minute. Wait for the UNIHIKER logo or language selection screen. Do not operate or power off the board during installation.

![Install button in V2.3](img/7.Burn OS Image/1720595610836-2978848c-490c-42d6-b084-00723433b780.png)

### **1.7 FAQ**

- [click here](./index.md#5-faq)

## **2.1 Command-line Tool**

Use the Rockchip tool that matches the version of the system image. The legacy `rkdeveloptool` packages and scripts in sections 2.2–2.5 are only for images earlier than V0.5.0.

### **V0.5.0 and later**

1. Download and extract the [system image](./unihiker_os_image.md) to get the `.img` file.
2. Download and extract the `upgrade_tool` package for your platform from the [UNIHIKER M10 BSP tools on GitHub](https://github.com/UNIHIKER/unihikerM10-product-BSP/tree/main/tools). The repository provides Linux (x86-64), macOS (Intel and Apple silicon), and Windows packages. On Windows, use the new flashing driver installed by Batch Tool V2.4 or later.
3. Put the board in [flashing mode](#24-enter-flashing-mode). From the extracted tool folder, run the following commands. The first command lists connected boards. Wait until your board is listed before running the second command, and replace `image.img` with the path to your extracted image.

**Linux and macOS:**

```bash
sudo ./upgrade_tool ld
sudo ./upgrade_tool uf "image.img"
```

**Windows (Command Prompt):**

```bat
upgrade_tool.exe ld
upgrade_tool.exe uf "image.img"
```

Wait for the board to restart and finish installing before disconnecting it.


### **2.2 File Preparation**

For images earlier than V0.5.0, prepare three files:

1. The img file of Unihiker's OS image.
2. The loader boot bin file of Unihiker.
3. rkdeveloptool file suitable for your platform.



> * file 1 can be downloaded from the official Unihiker documentation, which is universally compatible with all platforms  
> * file 2 and 3 will be provided in the following article.

### **2.3 bin&rkdeveloptool**

Here are the pre-compiled file packages of .bin and rkdeveloptool for download.

| OS / Architecture | Tested Platform                                     | Download Link                                                                                          | MD5                              |
| ----------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | -------------------------------- |
| Ubuntu (AMD64)    | i9-12900 + Ubuntu 20.04 LTS                         | [Download](https://dfimg.dfrobot.com/64228321aa9508d63a42c28b/wiki/1cb234325cca25ec876cd0ff70850217.7z)   | 844413f0581c0b4ba906f540d4115807 |
| Debian (arm64)    | Unihiker (Tips: Use one UNIHIKER to flash another.) | [Download](https://dfimg.dfrobot.com/64228321aa9508d63a42c28b/wiki/522d9307c8d8ef6dcb9a77156b260eed.zip)  | 6ab4abfe40dd037e0079142f71c06cd4 |
| MacOS (x86)       | MacBook Pro(intel)                                  | [Download](https://dfimg.dfrobot.com/64228321aa9508d63a42c28b/wikien/40095db3d69862ae2ad3bf82b3d813c4.7z) | 11d5058e85fad1b2a2194c0ff699a649 |
| MacOS (arm64)     | Mac mini(M1)                                        | [Download](https://dfimg.dfrobot.com/64228321aa9508d63a42c28b/wikien/e3053945dcf6a62e1c7c38555ce3ac1b.7z) | 6d10d7ddd0f233030c67c99a676585ad |
| Windows           | i3-12100 + Win11 64bit                              | [Download](https://dfimg.dfrobot.com/64228321aa9508d63a42c28b/wiki/b4ab152645022f4cf66d4f392e1d5a92.7z)   | 24d9ab6b5608b43e39eb130563f5b9d8 |

If there is no platform suitable for you, you can compile rkdeveloptool for your platform from the following repository and extract the .bin file from the above packages.

Repository Link: https://github.com/rockchip-linux/rkdeveloptool

### **2.4 Enter flashing mode**

- Disconnect the UNIHIKER board from the power source (the memory card also needs to be removed)  
- Press and hold the Home button on the board, then connect the board to your computer via USB cable. The board will enter flashing mode and display a white screen. The software should recognize the board as a new device.
- Release the Home button now.  

![](https://dfimg.dfrobot.com/64228321aa9508d63a42c28b/wiki/a07417b99c96146ea81ba3bb4bd4ac2f.png)

### **2.5 Burning**

#### Linux Platform

> Reminder: After downloading the file, verify the MD5 value to ensure the downloaded file is complete.

First, perform the following preparations in the file manager or command line:

1. Extract the downloaded rkdeveloptool file to obtain the burner_linux_amd64 or burner_linux_arm64  folder, which contains the files burner.sh,rk3308...bin, and rkdeveloptool.
2. Place the downloaded Unihiker system image file (.img file) into the burner_mac folder.

Then, perform these operations in the terminal:

```bash

# Grant executable permission
 #amd64
sudo chmod -R 777 burner_linux_amd64
cd burner_linux_amd64
 #arm64
 #sudo chmod -R 777 burner_linux_arm64
 #cd burner_linux_arm64
#List the identified devices. If it is empty, it means that the board has not entered the flashing mode.
rkdeveloptool ld
# Execute the script to burn the image. Wait for the progress to reach 100%, the board will restart automatically twice during this period. Please do not do anything. After about 1 minute, the image burning is completed when the language selection screen appears on the screen.
sudo bash burner.sh
```

#### MacOS Platform

> Reminder: After downloading the file, verify the MD5 value to ensure the downloaded file is complete.

First, perform the following preparations in the file manager:

1. Extract the downloaded rkdeveloptool file to obtain the burner_mac folder, which contains the files burner.sh,rk3308...bin, and rkdeveloptool.
2. Place the downloaded Unihiker system image file (.img file) into the burner_mac folder.

Then, perform these operations in the terminal:

```bash
# First, navigate to the parent directory of the burner_mac folder using the 'cd' command.
# Grant executable permission
sudo chmod -R 777 burner_mac
cd burner_mac
#List the identified devices. If it is empty, it means that the board has not entered the flashing mode.
#When executing the following command, if it is intercepted by the system, please open "Security & Privacy" and choose to allow the request for "rkdeveloptool".
./rkdeveloptool ld
# Execute the script to burn the image. Wait for the progress to reach 100%, the board will restart automatically twice during this period. Please do not do anything. After about 1 minute, the image burning is completed when the language selection screen appears on the screen.
./burner.sh
```

#### Windows Platform

> Reminder: After downloading the file, verify the MD5 value to ensure the downloaded file is complete.

First, perform the following preparations in the file manager:

1. Extract the downloaded rkdeveloptool file to obtain the burner_win folder, which contains the files flash.bat, rk3308...bin, and rkdeveloptool.exe
2. Place the downloaded Unihiker system image file (.img file) into the burner_win folder.

Then, perform these operations in the terminal:

```bash
# First, navigate to the parent directory of the burner_win folder using the 'cd' command.
cd burner_win
#List the identified devices. If it is empty, it means that the board has not entered the flashing mode.
rkdeveloptool.exe ld
#bruner the OS  image, and make sure to replace the file name with the actual name of the img file.
flash.bat unihiker_v0.3.5.md5.9acbf38210ef954d5e9a0c1389830732.img
```

---
