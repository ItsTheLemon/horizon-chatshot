# ChatShot for Horizon

Copy a chat message as text, or as a picture that looks just like the chat.

This is an unofficial port of the Fabric mod **[ChatShot](https://modrinth.com/mod/chatshot)** by **DeDiamondPro** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-chatshot/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/chatshot> |
| Source code | <https://github.com/DeDiamondPro/ChatShot> |

![The chat with the button for the whole chat at the bottom right](screenshots/chat.jpg)

## What it does

- **A copy button** next to a message when you hover over it in the open chat.
- **Text or picture.** Choose what a click and a shift-click do.
- **Pictures look like the game**, with colours, and can be saved to your screenshots folder.
- **A button for the whole visible chat** in the corner.

## How to use it

Open chat, point at a message, and click the button. Settings: **Options > Mods > ChatShot > Config**.

## Good to know

- Copying a picture to the clipboard works on macOS only for now. On Windows and Linux, turn on *Save Image* instead.

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `chatshot-1.0.11.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-chatshot/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-chatshot`

## Credits and licence

- **ChatShot** by DeDiamondPro, LGPL-3.0. 
- **YetAnotherConfigLib** by isXander ([LGPL-3.0](https://github.com/isXander/YetAnotherConfigLib)), ported along with it.
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **LGPL-3.0**, the original's licence: [LICENSE](LICENSE). Bundled libraries keep their own: [LICENSE-yacl](LICENSE-yacl), [LICENSE.LESSER](LICENSE.LESSER). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
