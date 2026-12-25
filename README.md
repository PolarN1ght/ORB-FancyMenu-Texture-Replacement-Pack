# ORB FancyMenu Texture Replacement Pack

**[Download the replacement pack (ZIP)](https://github.com/PolarN1ght/ORB-FancyMenu-Texture-Replacement-Pack/releases/latest/download/ORB-FancyMenu-Texture-Replacement-Pack-26.3.zip)** · [Offline installation guide (HTML)](https://github.com/PolarN1ght/ORB-FancyMenu-Texture-Replacement-Pack/releases/latest/download/ORB-FancyMenu-Texture-Replacement-Pack-26.3-INSTALL.html)

Use the **replacement pack** link above to install the menus. GitHub’s automatic *Source code* downloads contain only the guide and screenshots.

This pack replaces the menu textures and layouts in **Origin Realms Beyond (ORB) for Minecraft 26.3**. ORB already includes FancyMenu, so you don't need any extra mods.

**Where the files go**

In your launcher, open the **Origin Realms Beyond** instance folder. Look for `mods` and `config` side by side. All game paths below start in this folder.

Install the files in **`config/fancymenu/`**. Leave `resourcepacks/` unchanged.

![File Explorer showing the config and fancymenu folders in the address bar.](orb-install/relative-path.png)

## 1. Back up the original menus

Close Minecraft. In ORB, open `config/` and copy the **entire `fancymenu` folder** to a safe place outside the instance. Leave the original in place. Check that the backup contains `assets` and `customization`.

## 2. Install the replacement pack

1. Extract the downloaded ZIP to a temporary folder.
2. Open `config/fancymenu/` in the **extracted ZIP**. Select the **three folders and one file** listed below.

   ```text
   assets/
   customization/
   slideshows/
   custom_gui_screens.txt
   ```

3. Copy those four items into `config/fancymenu/` in your **ORB instance**. Choose **Merge** for folders and **Replace** for matching files.

> **Keep ORB's other files.** If your file manager only offers to replace a whole folder, cancel and copy the files into the matching subfolders instead.

After the merge, the four items appear alongside ORB's existing files. Your folder may contain additional items.

![Part of the installed FancyMenu folder showing assets, customization, slideshows and custom_gui_screens.txt alongside other ORB files.](orb-install/destination.png)

## 3. Check the installation

Starting in the ORB instance folder, check that this file exists before launching the game.

`config/fancymenu/customization/beyond_pixel_options.txt`

![File Explorer with beyond_pixel_options.txt selected in the customization folder.](orb-install/verification.png)

If you see `config/fancymenu/fancymenu/`, open the inner folder and copy its four items up one level into `config/fancymenu/`.

Launch ORB. Look for **Mods**, **Options**, and **Quit** in a single row below **Singleplayer**. The background rotates, so you may see a different poster.

## 4. Restore the original menus (optional)

1. Close Minecraft and open ORB's `config/` folder.
2. Rename the current `fancymenu` folder to `fancymenu-replacement`. If that name is taken, choose another unused name.
3. Copy the original `fancymenu` folder from your backup into `config/`. If prompted to merge, cancel and check that you renamed the current folder.

Check that the restored folder is `config/fancymenu`, then launch ORB. You should see the original menus again.
