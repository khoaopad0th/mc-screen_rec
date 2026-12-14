# 🎬 Screen Recorder

[![build](https://github.com/khoaopad0th/mc-screen_rec/actions/workflows/build.yml/badge.svg)](https://github.com/khoaopad0th/mc-screen_rec/actions/workflows/build.yml)
![Minecraft](https://img.shields.io/badge/Minecraft-1.21.11-62B47A)
![Loader](https://img.shields.io/badge/Loader-Fabric-DBB69B)
![Side](https://img.shields.io/badge/Side-Client-5865F2)

An in-game screen recorder built for playing Minecraft Java on mobile.
Record now, render to MP4 later.

> 🚧 **Work in progress.** Some features may still have issues.

## ✨ Features

| Feature | Details |
|---|---|
| 🎒 In-game UI capture | Inventory, menus and server GUIs |
| 🎞️ MP4 rendering | Choose 30/60 FPS and resolution |
| 📋 Recording list | Select multiple clips to render or delete |
| ⚡ Normal / Fast modes | One clip at a time, or several at once |
| 🔋 Crash recovery | Continue, Restart or Later |
| 📱 Support Mobile Launcher |  mojo launcher, pojav launcher, horizon launcher and more | 

## 📥 Installation

1. Install Fabric for Minecraft **1.21.11**
2. Put [Fabric API](https://modrinth.com/mod/fabric-api) in your `mods` folder
3. Open [Actions](https://github.com/khoaopad0th/mc-screen_rec/actions), pick the latest successful build and download `screenrec-jar`
4. Unzip it and put the `.jar` file in your `mods` folder

## 🕹️ Usage

1. Press **Record** on the title screen or pause menu
2. Play as usual
3. Open the menu and press **Stop**
4. Press **Render**, select your clips and start rendering

Videos are saved in the game's `recorder` folder.

## ⚠️ Limitations

- No audio yet
- Rendering on mobile takes a long time
- Frames and videos use a lot of storage
- A clip's frame images are deleted after a successful render

## 🙏 Credits

- [JCodec](https://github.com/jcodec/jcodec) for MP4 encoding
- 
