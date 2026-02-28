<img width="343" height="334" alt="CU_Logo_White" src="https://github.com/user-attachments/assets/7842495e-3342-42b7-bf00-69a6dc2eca3e" />

# CODENAME: UTOPIA
## SOURCE CODE & ENGINE DOCUMENTATION
### (written by THE vinceamarinn)

***

Hey there! This is the official documentation for the source code & engine codebase of **Codename: UTOPIA**!   
    
Whether you’re somebody just wanting to dig into how this thing was made, or a programmer on the team who’s trying to figure things out, this is the place to go.     

While the code itself is already thoroughly documented & commented, I figured an external resource to have a full, thorough explanation of everything given to you by the guy who masterminded it would be a massive help, instead of you having to figure things out from context and whatnot…

The wiki is structured more like a 'how-to' guide/manual rather than what you'd usually expect from a documentation dump. This way, you'll be able to learn the inner workings of the engine _empirically_ by actually **working** with it and doing things yourself, allowing us to tie together interconnected concepts and explain them all together, rather than have everything separated and leaving you to do the guesswork. You can follow it in order (**HIGHLY recommended** if you're starting out), or just skip straight to the topic of your interest.

Anyway, look to your right to start browsing. Have a good one!

_(PS. we’re gonna assume you’re at least familiar with how the Godot engine works)_


### File directories & organization
`res://`...

- `addons`: Godot plugins & external tools.
- `fonts`: Fonts used in the game's text.
- `translations`: Contains the translations CSV file.

***

- `audio`: Audio files.
- `audio/music`: Soundtrack.
- `audio/sfx`: Sound effects.
- `audio/voices`: Voicelines, separated by character and context.

***

- `images`: Images and 2D assets.
- `images/artwork`: CGs and illustrations.
- `images/characters`: Character sprites and assets.
- `images/minigames`: Minigame assets.
- `images/UI`: UI assets.

***

- `scenes`: Scene files.
- `scenes/maps`: 3D areas, separated by name. May contain a sub folder named `area_states`.
- `scenes/minigames`: Main minigame environment scenes.
- `scenes/models`: 3D models and objects.
- `scenes/templates`: Template scenes for objects, ready to drag & drop.
- `scenes/UI`: Main UI environment scenes.

***

- `scripts`: Scripts and resources.
- `scripts/metadata`: Metadata .json files for certain information lists.
- `scripts/minigames`: Minigame main handler scripts.
- `scripts/modules`: The main Module scripts of the codebase.
- `scripts/resources`: Custom Resources & their respectives Holder scripts.
- `scripts/templates`: Main scripts for Template objects.
- `scipts/trial`: Contains scripts and objects related to the Courtroom Trials (the main handler, Trial minigames, Trial Scripts):
- `scripts/UI`: UI main handler scripts.