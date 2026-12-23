# Variant Mod Organizer for Linux 1.0

Manage ICARUS mods on a 64-bit Intel or AMD Linux desktop. This edition runs directly on Linux. The game itself still uses Steam and Proton.

Choose one installation method. Close the organizer before upgrading.

## Debian and Ubuntu

Open the .deb file in your software installer or run the following command from your download folder.

    sudo apt install ./variant-mod-organizer_1.0_amd64.deb

Open **Variant Mod Organizer** from your applications menu. To remove it, run `sudo apt remove variant-mod-organizer`.

## Install for your account

Extract `Variant-Mod-Organizer-Linux-1.0-x64.tar.gz` and open a terminal inside the extracted folder. Run the installer as your normal user.

    ./install.sh

Open **Variant Mod Organizer** from the applications menu or run `~/.local/bin/variant-mod-organizer`. To upgrade, run the installer in the new release folder. To uninstall, run `~/.local/share/variant-mod-organizer/uninstall.sh`.

You can also skip installation. Extract the whole archive, keep the files together and run `./app/variant-mod-organizer` inside the extracted folder. Choose a location where you can run programs.

The archive includes .NET. You need a glibc desktop with X11 or XWayland, the standard X11 and font libraries, ICU, OpenSSL, zlib and Bash. Install xdg-utils for opening folders, websites and Steam links.

## Set up ICARUS

1. Check the folder shown on Overview. Choose **Change folder** or enter a path under **Settings** if you have more than one installation. Pick the ICARUS folder containing Content and Binaries. For a linked library, choose the actual folder on the mounted drive.
2. Close the game or server before changing any mods. Use **Create Mods folder** if needed. Installing your first mod also creates it.
3. Open **Browse mods** and click **Search** to browse Nexus Mods or Jimk72 and IMM. Nexus sign-in lasts until you disconnect or close the organizer. The usual Nexus download permissions apply. You can also use **Downloads → Add local files**.
4. In **Downloads**, select a PAK or ZIP and choose **Install selected**. Open **Manage installed** to enable or disable mods. **Load order** lets you review filename changes and restore original names.
5. Open **Mod profiles** to save a selection for each server. Downloads copied into a profile stay disabled until you apply it.
6. Use **Launch in Steam** for a Steam game installation. If Steam opens a different library, confirm the game location in Steam. Start a dedicated server with your usual server tools.

## Merging mods

Select files in Downloads or Manage installed and choose **Add to merge**. In **Merge workspace**, add the remaining inputs, analyze the files, review conflicts and choose a name for the new PAK. Save it outside the game's Content folder. Install the result and disable only the originals it replaces. Keep standalone mods enabled.

Use **Create a mod** to edit JSON table rows. Save an EXMOD to keep editing or build a new PAK.

## Server packs

Choose **Use Linux repository** for the Variant Linux feed or enter the GitHub repository your server uses. Select **Check now**. If the server hasn't published a pack yet, you can keep using your own mods.

Choose **Check local files** to see what's missing. Download the missing files, then choose **Install selected**. Files in Downloads still need to be installed. Review your profile and load order before joining.

## Linux updates

Choose **Settings → Linux downloads** to open the [latest Linux release](https://github.com/VariantCreator/Variant-Mod-Organizer-Linux/releases/latest). Close the organizer and update using the same installation method you used before. Server packs are separate from application updates.

## Your files

Settings and profiles are stored under `$XDG_DATA_HOME/VariantModOrganizerLinux`, normally `~/.local/share/VariantModOrganizerLinux`. Downloads default to `~/Downloads/Variant Mod Organizer`. Removing the application leaves your settings, downloads and game files in place.

Interactive maps open in your browser.
