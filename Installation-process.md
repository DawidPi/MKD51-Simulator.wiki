#MKD51-Simulator

## Installation manual

Steps:

 * download package|Download Package
 * unzip package
 * copy files
 * set settings in uVision.

### Download Package

Currently there are two sets of MKD51-Simulator. One of them marked as *low resolution*. Both packages gives the same functionallity, although low resolution is designed for low-resolution screens. Choose this package if you use small screen/low-res screen.

### Unzip Package

After you downloaded package. Unzip it. Recommended unpacking software is 7-zip. It's free and you can find it [here](http://7-zip.org/).

If 7-zip is already installed. Right-click on a downloaded package and select `7zip->extract here...`

### Copy files

 * Once you extracted the package, you will find lots of files and couples of folder in it.
 * From all the file list first choose MKD51_Plugin.dll right-click it and select copy.
 * Change current directory to the install directory of uVision IDE and select BIN folder (usually C:\Keil_v5\BIN)   
 * Right-click anywhere in the folder and select paste.


 * Go back to the folder with package unzipped.
 * Select all files except MKD51_Plugin.dll
 * Right-click and select copy
 * Go to the installation directory of uVision and go to the UV4 directory (usually C:\Keil_v5\UV4)
 * Right-click anywhere and select paste

### Change uVision settings

 ![Step1](ftp://51.254.209.82/SImulator-HowTo.png)
 ![Step2](ftp://51.254.209.82/Simulator-HowTo2.png)

 * Lauch uVision
 * Go to Options for target... icon
 * Go to Debug bar
 * On the right side of Dialog DLL with txt DP51.dll there is a text with -p52 change it to `-p52 dMKD51_Plugin`

### Check if installation was successfull

 * Compile any program
 * Choose Start/Stop Debugging Session (ctrl+F5)
 * Open Peripherals bar
 * Option with MKD51-Simulator plugin should appear