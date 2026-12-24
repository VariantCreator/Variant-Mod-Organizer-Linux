# Variant Mod Organizer for Linux 1.0.5

I built this organizer for my Variant servers and decided to share it with other ICARUS players. You can use it for your own servers or solo games.

**[Download the latest Linux release](https://github.com/VariantCreator/Variant-Mod-Organizer-Linux/releases/latest)** · [Installation and first steps](Guide.md)

## What’s new in 1.0.5

- **Create data mod** shows the ICARUS version, data revision and number of tables loaded from your game.
- If ICARUS updates while you’re editing, saving keeps the original build information. Reopen the project to review your edits against the new tables.
- **Verify** compares the data revision in newer PAKs with your installation. Older mods may still work if the revisions differ.

After a game update, let Steam finish, then reopen your project or analyze your merge again from the original mods. Existing PAKs stay as they are until you rebuild them. If you only have a merged PAK, you can try rebuilding it on its own in **Merge workspace** if it includes a complete EXMOD. Keep a backup and enable only one copy.

## Install the organizer

Choose one download for a 64-bit Intel or AMD Linux desktop. The organizer runs directly on Linux. ICARUS still uses Steam and Proton.

| Download | How to install |
| --- | --- |
| `.deb` for Debian or Ubuntu | Open the file in your software installer. |
| `.tar.gz` for other glibc desktops | Extract the archive and run `./install.sh` as your regular user. You can also run `./app/variant-mod-organizer` from the extracted folder. |

Open **Variant Mod Organizer** and confirm the ICARUS folder on **Overview**. Close the game before changing mods.

## Join a server

1. Open **Server packs**. Choose **Use Linux repository** for the Variant Linux feed, or enter the repository your server owner gave you.
2. Click **Check now** and then **Check local files**. If there's no pack yet, check back after the server owner publishes one.
3. Download any missing files. Choose **Install selected** to put them in the game.
4. Confirm that the required files show **Installed**. Use **Review profile** to inspect a server’s list and **Mod profiles** to apply a saved setup. Check load order before joining.

## Build your own mod setup

Browse Nexus Mods and the Jimk72 and IMM catalog, or add local files in **Downloads**. Save a separate profile for each server.

In **Merge workspace**, choose your mods, analyze changes and review conflicts before naming your new PAK. Keep standalone mods out of the merge. Disable the originals you replaced after installing the merged PAK.

## Publish a server pack

Create a public GitHub prerelease in your server's repository with a new tag such as `pack-week-263`. Attach the complete set of required PAKs individually. You can include one matching `.vmo-loadout` profile. Only share files you have permission to distribute.

Players can enter your `owner/repository` in **Server packs**. Each check looks for the newest published `pack-` or `merged-` release. A new pack should include every file your players need, even if some files stayed the same.

The Linux feed only lists packs published in this repository.
