# Variant Mod Organizer for Linux 1.0.9

Manage ICARUS mods on a 64-bit Intel or AMD Linux desktop. This edition runs directly on Linux. The game itself still uses Steam and Proton.

## What’s new in 1.0.9

- See the GitHub release title in the pop-up, on Overview and in **Server packs**.
- The pack notice clears once all required PAKs are installed, enabled and verified. Downloading alone leaves it visible.
- The profile notice clears when you save the profile or Variant verifies a matching saved copy. You can preview a profile without dismissing its update.

## Nexus downloads and organizer updates

- Free Nexus accounts can pick a file in Variant, finish on Nexus and send it straight back to the open library.
- **Nexus download link** checks which app handles links on this desktop. You can keep another manager and use manual downloads.
- The organizer queues new links while a download is running. Files appear in **Downloads** as they finish.
- Future update notices can download and open the right Linux package for you.

## Merge workspace

- **Merge workspace** automatically applies a matching settings menu patch during analysis.
- **Verify** flags known controller menu conflicts. The organizer blocks a build if it detects a known mismatch it can’t repair.
- To repair a previous merge, add the PAK to **Merge workspace** and analyze it. Review the result, save it under a new name and disable the old copy before playing.

### Game data

- **Create data mod** shows the ICARUS version, data revision and number of tables loaded from your game.
- If ICARUS updates while you’re editing, saving keeps the original build information. Reopen the project to review your edits against the new tables.
- **Verify** compares the data revision in newer PAKs with your installation. Older mods may still work if the revisions differ.

After an ICARUS update, reopen the project or analyze your mods again. Use the originals when possible so you can review every change.

### Update reminders

The organizer checks GitHub at startup and every six hours while open. Turn off **Check for organizer updates automatically** in **Settings** if you prefer to check manually. Server pack alerts stay off until you opt in under **Server packs**.

**Remind me later** hides that notice until you reopen the organizer. **Skip this version** silences one organizer version. **Dismiss update** hides the current pack changes. You can still review either update manually.

On 1.0.7, **Linux downloads** opens GitHub. Choose the same package you used when you installed Variant.

Starting in 1.0.8, the notification can download and check the next update for you. Choose **Download and open .deb** for a Debian install or **Download and open archive** for the portable and per-user versions. **Linux downloads** still opens the release page.

Close the organizer before installing the update. For an archive, extract it to a new folder and follow the steps below.

## Debian and Ubuntu

Open the .deb file in your software installer or run the following command from your download folder.

    sudo apt install ./variant-mod-organizer_1.0.9_amd64.deb

Open **Variant Mod Organizer** from your applications menu. To remove it, run `sudo apt remove variant-mod-organizer`.

## Install for your account

Extract `Variant-Mod-Organizer-Linux-1.0.9-x64.tar.gz` and open a terminal inside the extracted folder. Run the installer as your normal user.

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

## Download from Nexus

Open **Browse mods → Nexus Mods → Connect Nexus** and sign in with your personal API key. Your key stays in memory until you disconnect or close the organizer. Premium accounts can download directly.

1. For a free account, open **Nexus download link** and choose **Use Variant for Nexus links**. This is optional and changes the desktop default for NXM links across all games. Variant only supports ICARUS.
2. In **Files and details**, select the file and choose **Continue on Nexus**. Finish the download steps in your browser with the same account. Allow it to open Variant when prompted.
3. Keep Variant open. The file will appear in **Downloads**. Choose **Install selected** when you want to install it.

If the browser opens a different app, check its permissions for external links and choose **Check again** in Variant. You need xdg-utils for desktop integration. If you move an extracted copy, run setup again. You can also paste a temporary ICARUS link into **Nexus download link**. Keep that link private.

If a file only offers **Manual Download**, save it in your browser and use **Downloads → Add local files**.

## Switch profiles

Check the box beside each mod in **Build profile**. You can also select files in **Downloads**, click **Add to profile** and choose a new or existing profile.

- Check a PAK or an installed copy to include it. Matching downloads use the installed file.
- Check a ZIP, 7z or RAR archive. If it contains several versions, choose the files you want when you review the profile.
- Check an EXMOD or EXMODZ to build a PAK from your game data during review. Use **Merge workspace** if you need to resolve conflicts or customize the build.

**Review profile** prepares copies without changing your enabled mods. Going back discards temporary files. **Save profile** puts new PAKs in Disabled until you apply the profile. Your downloads stay in place.

**Save current** saves copies of your enabled PAKs. Each profile keeps its own folder. Saving changes records the selected installed versions and keeps earlier copies, so allow extra disk space. Older profiles that only list filenames still work. Save them again to keep copies.

Choose **Review and apply** to see what will change. If a saved PAK differs from an installed one with the same name, the preview shows the replacement. Applying the change backs up the installed file first.

## Merging mods

Select files in Downloads or Manage installed and choose **Add to merge**. In **Merge workspace**, add the remaining inputs, analyze the files, review conflicts and choose a name for the new PAK. Save it outside the game's Content folder. Install the result and disable only the originals it replaces. Keep standalone mods enabled.

### Add to a merge you already have

Use **Add files** for a merged PAK, then add the new mods and analyze them together. The pack counts as one input. You can reuse the edits it contains, but you can’t recover choices discarded in the first merge. Save under a new name and keep the old pack until you’ve tried the replacement. Enable only one copy.

The organizer uses embedded EXMOD edits when available. For other tables it compares the file with your game. Missing fields and rows keep their current defaults. If an edit depends on removing those defaults or the EXMOD disagrees with the table, check the original mods before using the result.

### Audio, controls and menus

A PAK can include both game assets and audio settings. The organizer keeps unrelated INI keys together and asks about competing values. Check shared keys carefully. Keeping two actions on one button can trigger both.

Check the list of applied patches before you build. If no matching patch is available, choosing one compiled menu or gameplay asset can remove features from the other mod. Look for a matching author patch. File checks can’t confirm in-game behavior.

### UE4SS and mod packs

Choose **Open pack or UE4SS ZIP** and pick a folder outside ICARUS. Review the PAKs added to the list and remove alternate editions or server-only files before analyzing. Packs with several files can include different versions of the same mod.

For Lua mods, keep the named folder that contains `Scripts/main.lua`. Review the scripts first. Only copy trusted folders from the prepared `Mods` folder to your UE4SS installation. Follow the author’s steps to enable each one in your existing `mods.txt`. Keep your own settings. Loader files and native plugins need separate installation. The organizer never runs scripts or folds them into a PAK. Leave `LogicMods` files separate and check `Reference` for any included instructions.

### Create or share a PAK

Use **Create a mod** to edit JSON table rows. Save an EXMOD to keep editing or build a new PAK.

In **PAK details**, enter any instructions in the README field. **Create a distribution ZIP** bundles the PAK with `README.txt`, including your author name, version and notes. Leave it off to save your notes beside the PAK as a separate `.README.txt` file. Choose PAK compression separately. Use **View embedded details** after building or **View PAK details** in the tools to read the author, version and description inside a PAK.

**Verify PAK** checks file contents, compares available game version information with your installation and looks for overlaps with enabled mods. An older mod may still work. Unknown means there wasn't enough information to compare. A clean result can't rule out every conflict or confirm how the mod plays.

## Server packs

Choose **Use Linux repository** for the Variant Linux feed or enter the GitHub repository your server uses. Select **Check now**. If the server hasn't published a pack yet, you can keep using your own mods.

**Not checked yet** means the organizer hasn't compared your files with the pack. Choose **Check local files** to see the time of the check and what's missing. Download the missing files, then choose **Install selected**. Files in Downloads still need to be installed.

If the server offers a profile, **Review profile** lets you inspect the server's list and save it. Open **Mod profiles** to switch to a saved profile. Review your profile and load order before joining.

To get dashboard alerts, choose **PAK updates**, **Server profiles** or both and select **Save alerts**. Checks run at startup and every six hours while the app is open. **Stop following** turns them off.

## Linux updates

Choose **Settings → Linux downloads** to open the [latest Linux release](https://github.com/VariantCreator/Variant-Mod-Organizer-Linux/releases/latest). Close the organizer and update using the same installation method you used before. Server packs are separate from application updates.

## Your files

Settings and profiles are stored under `$XDG_DATA_HOME/VariantModOrganizerLinux`, normally `~/.local/share/VariantModOrganizerLinux`. Downloads default to `~/Downloads/Variant Mod Organizer`. Removing the application leaves your settings, downloads and game files in place.

Interactive maps open in your browser.
