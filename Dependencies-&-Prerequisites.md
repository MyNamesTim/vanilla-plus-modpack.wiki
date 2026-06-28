# Before using this modpack, you are going to need to install all of the required **dependencies and prerequisites**.

***

## Minecraft

### A copy of Minecraft: Java Edition is required. I highly advise against piracy as it is illegal and may lead to potential issues with the game due to illegitimate sources.

You do **not** need to launch the vanilla version of the game before you begin to mod it.

## Java

### Java JDK 21 is required.

Navigate to [Oracle](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html)'s website and look for a version of **Java SE Development Kit 21.0.10** that fits your operating system and CPU instruction set architecture.

Next, click the link in the same row as the version that matches your operating system. The Java 21 JDK installer should begin downloading. If your browser warns you that the file may be unsafe, ignore the warning and proceed with the download. This is most likely a false positive, given that you are using the previously listed website.

Launch the installer and proceed with the installation as guided by the installer's instructions.

## Neoforge

### A client installation of Neoforge is required. You can find the installer on the [NeoForged](https://neoforged.net/) website. 

Once on the website's home page, navigate your cursor to the left side of the screen.

Change the value of the dropdown entitled "Minecraft Version" to "1.21.1". You can either select the version value by scrolling through the dropdown or by searching for it through the text box at the top of the dropdown.

Next, ensure that the value of the dropdown entitled "NeoForge Version" is set to "21.1.234". If it is not set to "21.1.234", apply the same steps stated to select the value for the "Minecraft Version" dropdown, but to the "NeoForge Version" dropdown, and using the value "21.1.234".

Once you have completed the aforementioned steps, you can then press the "Click Here to Download Installer" button. A .jar file entitled "neoforge-21.1.234-installer" should download. If your browser flags the file, first ensure that you are using the website listed above. If you are not, immediately delete the file and run a security scan and clear your browser's cache. If you are using the previously listed website, you can simply click "Allow" (or something else along those lines, the name of the button is entirely dependent on what browser you are using) and continue with the installation process.

Now it is time to actually install NeoForge as a playable version of Minecraft 1.21. Navigate to your system's file management application (File Explorer on Windows, Finder on macOS, Dolphin on KDE Plasma Linux, Nautilus on GNOME Linux, Nemo on Cinnamon/Mint Linux, Thunar on Xcfe Linux, etc.). Locate the previously downloaded "neoforge-21.1.234-installer.jar" file and double-click it to run the installer. If you are having trouble launching the installer file, ensure that you have a runtime of Java properly installed.

Finally, open the Minecraft launcher. Click "Minecraft: Java Edition" in the sidebar to the left. On the left of the large green "Play" button, you should see a version of the game entitled "NeoForge" with a subtitle of "neoforge-21.1.234" underneath it. If you see this, it means that you have successfully installed NeoForge for Minecraft 1.21.1.

## Adding Mods

Before you can add the mods to your game, you have to first launch your freshly installed NeoForge instance in order to initialize all of the modded directories and libraries that come with the modded client (**the mods folder will not be created if you do not follow this step!**). Once you have launched the game and the loading screen has finished, you can safely quit the game.

If you navigate to your `.minecraft` directory (can be found by pressing `Win` + `R` on Windows, and then typing `%appdata%` and pressing `Enter`), the `mods` folder should now appear. If you do not see it, delete the entire `.minecraft` directory and follow the previous steps. A fresh install of Minecraft will be created.

Next, download all of the mods from the `neoforge` folder inside of this repository. They should all be in the `.jar` file format. While they are in the same format as the executable installer we previously ran, it is crucial to **not** run these files. They are not meant to be treated as executables. Should you run one of these files, it is most likely that nothing will happen, however, it is still good practice to treat these files properly and not execute them. While most mod files should not be executed, certain mods, such as Optifine, are meant to be installed as playable instances on the Minecraft launcher (although Optifine can be used by being both dragged into the `mods` folder and being executed as an installer). However, no mods inside of this repository, as of 6/27/2026, should be treated as such (except for the aforementioned NeoForge installer, but it is not included as a file inside of this repository).

Once you have downloaded all of the mods from this repository, locate them and drag them into your `mods` folder inside of the `.minecraft` directory.

Finally, launch your NeoForge instance from the Minecraft launcher. Inside of the main menu, you should see a button entitled "Mods". Press the button. You should now see a long list of mods. This is the indicator that you have successfully installed NeoForge and all of the mods from this repository properly. If you are met with incompatibility warnings or a crash, delete all of the mods out of the `mods` folder and retry the previous two steps. If you are still met with errors, delete the `.minecraft` directory and restart this guide.

## Conclusion

# Congrats! By following these steps, you have now successfully set up a NeoForge instance for Minecraft 1.21 and installed the mods from this repository.