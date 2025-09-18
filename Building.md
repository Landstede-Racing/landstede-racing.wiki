# Building the Game

This guide explains how to prepare, build, and package the game into an installer.  
Follow each section carefully to avoid issues.

---

## 1. Preparing for a Build
Before creating a build, make sure the project is properly configured.

- **Check your scenes**  
  Open **File → Build Settings…** and ensure all the scenes you need are listed.  
  - The very first scene in the list **must be** the `IntroScene`.  
  - Drag and drop any missing scenes into the list if needed.

- **Update version number**  
  Go to **Edit → Project Settings → Player**.  
  - In the **Version** field, update the game’s version number (e.g., `1.0.2`).  
  - This version number should match the one you’ll set later in the installer.

---

## 2. Building
With preparation done, you can create the actual build.

1. **Select platform**  
   - Open **File → Build Settings…**.  
   - In the list of platforms, select **Windows**.  
   - Click **Switch Platform** if it’s not already active.  
     *(At the moment, only Windows builds are supported, but this may change in the future.)*

2. **Choose CPU architecture**  
   - In the build settings window, select the target architecture.

3. **Leave advanced settings alone**  
   - Unless you are experienced with Unity’s build/player settings, do not modify them.  
   - The default options are sufficient.

4. **Start the build**  
   - Click **Build**.  
   - Choose an **empty folder** where the build should be placed.  
     - Do not use a folder with existing files; Unity will overwrite them.  
   - Wait for Unity to finish.  
     - The first build may take longer than usual, so be patient.

---

## 3. Creating the Installer
Once you have a build, you can create a proper installer using **Inno Setup**.

1. **Install Inno Setup**  
   - Download and install the [Inno Setup Compiler](https://jrsoftware.org/isdl.php).

2. **Open the setup script**  
   - In the project folder, locate the `Setup` folder.  
   - Inside it, open the `.iss` file with Inno Setup Compiler.

3. **Update installer variables**  
   In the script, update the following values to match your build:  
   - `MyAppVersion` → The game version (must match the one set in Unity).  
   - `MyAppArchitecture` → `x86` or `x64`, depending on your chosen build target.  
   - `MyAppDirectory` → The folder where your Unity build is located.

4. **Compile the installer**  
   - Press **Ctrl + F9** or click the **Compile** button.  
   - The compiler will package your build into an installer `.exe`.

5. **Locate the installer**  
   - Once compilation is complete, the installer will be created in the same folder as your Unity build.  
   - This file can now be distributed to others for installation.

---
