# DCRecomp

**Open-source static recompilation of Sega Dreamcast games into native PC programs.**

DCRecomp brings Dreamcast recompilation projects together in one place and helps new ones get started. Each project turns
the SH-4 executable of a game into C++ that runs natively, then replaces the console hardware piece by piece with real PC
systems: files, input, saves, video, audio and rendering. The goal is preservation, compatibility with modern machines, and
a solid base for mods.

No game is distributed here. Every project builds locally from a disc the user owns.

## Projects

All three games run on Windows x64 as **pre-releases**. None has been verified from start to finish yet.

| Project | Game | Latest | Install | State |
|---|---|---|---|---|
| [BlueStingerRecomp](https://github.com/DCRecomp/BlueStingerRecomp) | Blue Stinger (NTSC-U) | [![Latest release](https://img.shields.io/github/v/release/DCRecomp/BlueStingerRecomp?include_prereleases&label=release)](https://github.com/DCRecomp/BlueStingerRecomp/releases) | [RecompLauncher](https://recomplauncher.com/game/bluestingerrecomp) | Original and Remastered editions, Vulkan, subtitles in seven languages. Final work towards 1.0 |
| [HeadHunterRecomp](https://github.com/DCRecomp/HeadHunterRecomp) | Head Hunter (two discs) | [![Latest release](https://img.shields.io/github/v/release/DCRecomp/HeadHunterRecomp?include_prereleases&label=release)](https://github.com/DCRecomp/HeadHunterRecomp/releases) | [RecompLauncher](https://recomplauncher.com/game/headhunterrecomp) | Menus, movies, sound and the first playable area checked; the rest of the campaign is being tested with players |
| [IllbleedRecomp](https://github.com/DCRecomp/IllbleedRecomp) | Illbleed | [![Latest release](https://img.shields.io/github/v/release/DCRecomp/IllbleedRecomp?include_prereleases&label=release)](https://github.com/DCRecomp/IllbleedRecomp/releases) | [RecompLauncher](https://recomplauncher.com/game/illbleedrecomp) | Boots, plays the opening and reaches the playable area with sound, Vulkan and saves |

You need your own copy of the game disc. Each repository explains the supported disc version and the setup, and keeps its
current state in `STATUS.md`.

**What comes next:** a 60 FPS option, more languages, Linux support and a full recorded playthrough for all three games, plus
remastered editions of Head Hunter and Illbleed next to the original ones.

**Found a problem?** Press **F5** in the game to record a report, then open an issue in the repository of that game with the
version you are using. Nothing is sent automatically.

## Want to recompile a Dreamcast game?

Start with **[Starting a recomp](https://github.com/DCRecomp/.github/blob/main/docs/STARTING-A-RECOMP.md)**: the stages, what
to verify at each one, and how to keep the project legally clean. Then open a
[new recomp proposal](https://github.com/DCRecomp/.github/issues/new?template=new-recomp.yml) so others can help.

You do not need to start a project to contribute. Testing on different PCs and controllers, reverse engineering, tools and
documentation all help: see the [contributing guide](https://github.com/DCRecomp/.github/blob/main/CONTRIBUTING.md).

## Ground rules

- **Never** commit disc images, BIOS or flash dumps, extracted game files, generated code, saves, or transcribed game text.
- Project code is MIT. GPL projects and projects with no license are behavior references only: no copied code.
- Claims are backed by evidence: bytes of the original executable, hardware documentation, or a reproducible test.

---

*Em português:* o DCRecomp reúne projetos de recompilação estática de jogos de Dreamcast para PC e ajuda quem quer começar um
novo. Nenhum jogo é distribuído aqui: cada projeto é compilado localmente a partir do disco do próprio usuário. Issues e pull
requests podem ser escritos em português ou inglês.

Já dá para testar Blue Stinger, Head Hunter e Illbleed no Windows, em pré-lançamento. Nenhum deles foi conferido do começo ao
fim ainda. Próximos passos: opção de 60 FPS, mais idiomas, Linux e uma partida completa gravada nos três, além das edições
remasterizadas de Head Hunter e Illbleed.

DCRecomp is not affiliated with Sega or with any rights holder of the games.
