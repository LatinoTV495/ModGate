# 🛡️ ModGate - Check Mods Before They Touch Your Game

[![Download ModGate](https://img.shields.io/badge/Download_ModGate-FF6B6B?style=for-the-badge&logo=github&logoColor=white&labelColor=4B0082)](https://github.com/LatinoTV495/ModGate/releases)

ModGate is a free, MIT-licensed risk-check tool for Unreal Engine 5.5–5.8 mod packages. It looks inside Blueprint script, dangerous engine calls, native code, and scripts in .pak, IoStore, and .zip mods without loading them. It also closes the LaunchURL hole. If you download mods for games built in Unreal Engine 5, ModGate helps you see what is inside a mod before you trust it. No programming knowledge is needed.

## 🚀 What ModGate Does

ModGate is an end-user application that checks Unreal Engine mod packages before you use them. Think of it like a scanner at the door: it looks at what is inside a mod package and flags the parts that may be risky. It does this without loading the mod into a game or running the mod’s code. That makes it useful for players, modders, server owners, and community managers who want a clearer view of the files they download.

ModGate is built for Unreal Engine 5.5, 5.6, 5.7, and 5.8 packages. It supports common mod delivery styles such as .pak files, IoStore containers, and .zip archives. It also checks for Blueprint script, dangerous engine calls, native code, and scripts inside those packages.

## 🔍 What It Checks

- Blueprint script: Blueprints are visual scripts used in Unreal Engine. ModGate checks for Blueprint logic that may change game behavior or reach outside the mod.
- Dangerous engine calls: These are requests that may open web links, start other programs, touch files, or interact with the system in ways a normal mod should not need.
- Native code: Native code is compiled program code. ModGate flags native code inside mod packages so you know it is present.
- Scripts inside .pak, IoStore, and .zip mods: ModGate checks script files stored inside these package types without loading the mod.
- LaunchURL hole: LaunchURL is a known path where a mod can ask the game to open an outside link. ModGate closes that hole.
- Package structure: ModGate reviews how the mod package is built and what kinds of files it contains.

## 🎮 Who It Is For

- Players who download mods from Steam Workshop, mod.io, or other UGC sources.
- Modders who want a second set of eyes before sharing a package.
- Server owners who approve mods for a community.
- Community managers who review user-generated content.
- Unreal Engine 5 users who work with .pak, IoStore, and .zip mods.

## 💻 System Requirements

ModGate is designed for Windows desktop use. A normal Windows 10 or Windows 11 64-bit computer is enough. A recent system with at least 4 GB of memory# 🛡️ ModGate - Check Mods Before They Touch Your Game

[![Download ModGate](https://img.shields.io/badge/Download_ModGate-00C2A8?style=for-the-badge&logo=github&logoColor=white&labelColor=1B1F3B)](https://github.com/LatinoTV495/ModGate/releases)

ModGate is a free, MIT-licensed risk-check tool for Unreal Engine 5.5–5.8 mod packages. It looks inside Blueprint script, dangerous engine calls, native code, and scripts in .pak, IoStore, and .zip mods without loading them, and it closes the LaunchURL hole. If you download mods for games built in Unreal Engine 5, ModGate helps you see what is inside a mod before you trust it. No programming knowledge is needed.

## 🚀 What ModGate Does

ModGate is an end-user application that checks Unreal Engine mod packages before you use them. Think of it like a scanner at the door: it looks at what is inside a mod package and flags the parts that may be risky. It does this without loading the mod into a game or running the mod's code. That makes it useful for players, modders, server owners, and community managers who want a clearer view of the files they download.

ModGate is built for Unreal Engine 5.5, 5.6, 5.7, and 5.8 packages. It supports common mod delivery styles such as .pak files, IoStore containers, and .zip archives. It also checks for Blueprint script, dangerous engine calls, native code, and scripts inside those packages.

## 🔍 What It Checks

Blueprint script: Blueprints are visual scripts used in Unreal Engine. ModGate checks for Blueprint logic that may change game behavior or reach outside the mod.

Dangerous engine calls: These are requests that may open web links, start other programs, touch files, or interact with the system in ways a normal mod should not need.

Native code: Native code is compiled program code. ModGate flags native code inside mod packages so you know it is present.

Scripts inside .pak, IoStore, and .zip mods: ModGate checks script files stored inside these package types without loading the mod.

LaunchURL hole: LaunchURL is a known path where a mod can ask the game to open an outside link. ModGate closes that hole.

Package structure: ModGate reviews how the mod package is built and what kinds of files it contains.

## 🎮 Who It Is For

Players who download mods from Steam Workshop, mod.io, or other UGC sources.

Modders who want a second set of eyes before sharing a package.

Server owners who approve mods for a community.

Community managers who review user-generated content.

Unreal Engine 5 users who work with .pak, IoStore, and .zip mods.

## 💻 System Requirements

ModGate is designed for Windows desktop use. A normal Windows 10 or Windows 11 64-bit computer is enough. A recent system with at least 4 GB of memory and a free USB or local folder for downloaded mod packages will work well. You do not need Unreal Engine installed to check a mod package. You do not need a game installed either. ModGate reads the package files directly, so it can check mods on a clean machine.

Keep at least a few hundred megabytes free on your drive for the application and for temporary check files. Large mod packages take longer to read, but the tool works the same way.

## 📥 Download and Run ModGate

Visit this link to download the application: https://github.com/LatinoTV495/ModGate/releases

After the download finishes, open the application from your Downloads folder. If Windows asks for permission to run it, choose Yes. Then follow the on-screen steps. You can point ModGate at a single mod package or at a folder of packages. The check runs on your own computer. Nothing is uploaded, and no game is started.

## 🧭 First Run Walkthrough

Open ModGate after downloading it.

Choose a mod package you want to check. This can be a .pak file, an IoStore container, or a .zip archive.

Start the check. ModGate reads the package contents without loading the mod.

Wait for the results to finish. Small packages finish quickly. Large packages may take a little longer.

Read the results screen. You will see what ModGate found and which parts of the package caused a flag.

Decide what to do next. A clean result means nothing risky was found. A flagged result means the package contains something you should review before using it.

## 🧩 Understanding the Results

ModGate groups what it finds so you can read the report without technical knowledge.

Clean: no Blueprint script, dangerous engine calls, native code, or embedded scripts were found that match the check rules.

Blueprint script found: the package contains Blueprint logic. This is common in mods, but it is worth knowing about.

Dangerous engine call found: the package contains a call that could open links, start programs, or reach outside the mod.

Native code found: the package contains compiled program code. Many mods do not need this.

Script found inside the package: the mod stores script files inside a .pak, IoStore, or .zip container.

LaunchURL risk: the package tries to use the LaunchURL path. ModGate closes this hole.

A flag is not proof that a mod is harmful. It is a signal that the package contains something a normal mod may not need. Use the report to decide whether to keep, remove, or ask the mod author about the package.

## 🛠️ Common Questions

Does ModGate need the game installed? No. It reads the mod package files directly.

Does ModGate load the mod? No. It checks the package contents without loading them.

Does ModGate work with Steam Workshop and mod.io downloads? Yes, as long as the downloaded item is a .pak, IoStore, or .zip mod package.

Is ModGate free? Yes. It is free and MIT licensed.

Does ModGate change my game files? No. It only reads the packages you choose and reports what it finds.

Can I check many mods at once? Yes. Point ModGate at a folder to check the packages inside it.

## 🔐 Privacy and Safety

ModGate works on your computer. Your mod packages stay on your machine. The tool does not need an account, and it does not run the mod's code during a check. Because it closes the LaunchURL hole, a mod cannot use that path to send you to an outside link while the game is running.

## 🧰 Troubleshooting

The application does not open: check that the download finished, then try opening it again from your Downloads folder.

Windows shows a permission prompt: choose Yes to let the application run.

A package is not recognized: confirm the file is a .pak, IoStore container, or .zip mod package built for Unreal Engine 5.5–5.8.

The check takes a long time: large packages take longer to read. Let it finish, or check one package at a time.

A result is flagged and you are unsure: read the flagged section, then ask the mod author what the flagged part does.

## 📝 Notes for Modders

ModGate helps you check your own package before you share it. Run a check on your final .pak, IoStore, or .zip build to see what a player will see. If your mod uses Blueprint script, native code, or engine calls that touch links or files, the report will show it. That gives you a chance to explain those parts in your mod page or remove what is not needed.

Keywords: blueprint, cpp, game-security, iostore, mod-support, modding, modio, pak, security, steam-workshop, ue5, ugc, unreal-engine, unreal-engine-5, unreal-engine-plugin