# Documentation
- [Full documentation](https://docs.google.com/spreadsheets/d/1nh3vi-TdhZu3ZT1ZbH4gDMEPXbZw5eX-k1_drcTCmc4/edit?usp=sharing) (Beware of spoilers!)
- [Full map](https://github.com/CroakingCrow/pokemon_version_violette_gbc_en/blob/en_version/boxart/Carte%20Version%20Violette.png)
- [Spoiler-free map](https://github.com/CroakingCrow/pokemon_version_violette_gbc_en/blob/en_version/boxart/Carte%20Version%20Violette%20-%20non%20divulg%C3%A2cheuse.png)
- [Source code](https://github.com/CroakingCrow/pokemon_version_violette_gbc_en/tree/en_version)

# Cheats
/!\ Use them at your own risk. Always keep a backup save in case something goes wrong!
Do **NEVER** use any codes other than these: the memory layout differs from the original game, so **codes for the original game will break your game**, even if it is not visible right away!
- **01033CD1**: Disable wild encounters
- **010138CD**: Walk through walls
- **01995FD3**: Infinite money
- **01FF16D0**: Infinite HP
- **01xxD8CF**: Replace wild Pokémon (replace xx with the [$xx ID of the Pokémon](https://github.com/CroakingCrow/pokemon_version_violette_gbc_en/blob/en_version/constants/pokemon_constants.asm))
- **01xx7DCF**: Replace the first shop item (replace xx with the [$xx ID of the item](https://github.com/CroakingCrow/pokemon_version_violette_gbc_en/blob/en_version/constants/item_constants.asm))
- **01xx22D3**: Replace the first item in the bag (replace xx with the [$xx ID of the item](https://github.com/CroakingCrow/pokemon_version_violette_gbc_en/blob/en_version/constants/item_constants.asm))
- **016323D3**: Make the first item in the bag infinite
- **0180C4CF**: Force the next encounter to be Shiny (Warning!!! Disable it once the Shiny has appeared, otherwise it may cause problems!)

# Credits and thanks
- A huge thanks for the whole romhack community, open source rules and should be a norm !
- This project is open source. Feel free to use its contents as you wish, but remember to credit the original authors ;)
- [Pokémon Bleu Abysse](https://www.romstation.fr/games/gb/pokemon-bleu-abysse-r88400/) for inspiring me to create my own romhack
- [Pokered](https://github.com/pret/pokered), without which none of this would have been possible
- [Shin Pokered](https://github.com/jojobear13/shinpokered) for the hack's base and the quality of its romhack
- [Yellow Legacy](https://github.com/cRz-Shadows/Pokemon_Yellow_Legacy) for inspiring many aspects of the game's level design and progression, and for its fantastic menu icons
- [pureRGB](https://github.com/Vortyne/pureRGB) for its beautiful Power Plant and Volcano tiles, some improved back sprites, the remote pc, and the Movedex!
- [pokered-gbc-plus-fr](https://github.com/Engezerstorung/pokered-gbc-plus-fr) for its fantastic overworld Pokémon sprites
- [tournepivoine](https://github.com/tournepivoine/shinpokered-fr) for a translation that saved me a great deal of time
- [Red++](https://github.com/JustRegularLuna/rpp-backup/) for the Poké Ball, Pokédex, and Map sprites
- [Polished Crystal](https://github.com/Rangi42/polishedcrystal) for some Generation 2 sprites
- [The Cryptodex](https://lostpokedex.weebly.com/) and [Pokémon Red and Blue/Unseen Graphics](https://tcrf.net/Pok%C3%A9mon_Red_and_Blue/Unseen_Graphics) for their fantastic work at preserving cut content
- Alolan Marowak - Dave.K
- Nurse Joy Battle Sprite - ZuperZACH
- Officer Jenny Battle Sprite - Karlos

# Original Shin's Credits / Special Thanks
* Jojobear13's wife, for copywriting and voicework
* The Pret team for the pokered and pokeyellow disassemblies and all the code comments that came with them
* MoriyaFaith's pokejp project for green version assets and code referencing
* Dracrius' pocketrgb-en project for finding corrections to jp-build inaccuracies
* GLSWV for correcting the metric conversions of height and weight data
* SPazzzi95 for documenting localization changes
* Rangi for the tool Polished Map and the jp-style town map from Red/Blue Star
* Exp bar coded by Danny-E33
* The Pokemon Prism team for improved RNG used in this project's previous versions
* Patrik Rak for the new xor-shift RNG code
* Move deleter/relearner coded by TheFakeMateo/RegularLuna for Pokemon Red++
* SteppoBlazer for: fixed unused song and spaceworld old man back sprite
* Poketto for the spaceworld-style Trainer Red back sprite
* easyaspi314 for optimizations to the gamma shader and wavy-line animation bugfix
* devolov for the bag-sorting feature
* CreamElDudJafar for GB Printer backporting
* Gambler Keegen for Alt Trainer Move consulting and curation
* powderpup for box covers using Sugimori cardass art

The following folks for their great tutorials, glitch videos, and explanations across the internet
* TheFakeMateo/RegularLuna
* Crystal_
* ChickasaurusGL
* v0id19

The following folks for bugfix collaboration and playtesting
* kadetPirx
* JOBOalthor1992
* krazsen
* kmalove
* zycain
* jastolze007
* MStern
* TSinnohTrainer
* Chirutalis
* coltongit
* wisp92
* ViWalls
* FaintAttack

The shinpokered repository was branched from pret/pokered at [merge pull request #185 committed on Jul 2, 2018](https://github.com/pret/pokered/tree/c8599831992c91e521cf1d467ccae3d9498e42ef)

# Legal Mumbo Jumbo
Shin (真) Pokémon is an unofficial, non-commercial community patch made by fans and is unaffiliated with Nintendo/Creatures Inc./GAME FREAK inc.
© 2025 Pokémon. © 1995–2025 Nintendo/Creatures Inc./GAME FREAK inc.
Pokémon, Pokémon character names, and Game Boy are trademarks of Nintendo.

The Shin Pokemon project is an educational endeavor. Its source code has been made fully viewable in edification of learning assembly programming, forensically documenting bugs in the original Red and Blue games, and showcasing solutions for fixing them. Members of the Shin Pokemon team make no claim of ownership over assets and code that did not originate internally. Its members also encourage people to utilize the project project to grow their own programming skills, make further technical advancements, and to enrich the community patch subculture.

The Shin Pokemon Project is open-source only in the colloquial sense, not in legal meaning, and has no open-source license. There are specific works of original, self-contained, non-derivative programming code libraries within the Shin Pokemon project over which its members jointly hold all applicable intellectual property rights. These works include, but are not limited to, the code library that implements the built-in gamma shader and the code library that implements enhanced colorization of background layer tiles. All rights are reserved.

The Shin Pokemon team does not believe in granting formal permissions or licences for its original code libraries. Instead, it expects that people adhere to a few simple historical guidelines common in the fan community. Don't be uncool by:

- Plagiarizing code, because nobody likes a liar
- Not giving proper credit or giving ambiguous/low-information credit
- Copying original code and putting it into a closed-source project
- Selling original code in any form for money, barter, favors, or putting it behind a paywall

The team is not interested in playing Internet Police. This is all done for free as a hobby and for stress-relief. Be cool.
