# Sandra's Rust Craft Apps

**Desktop apps in pure Rust: a synthesizer, a pipe organ, DJ decks, an animation studio, maps, remote desktop and more.** Free, open source, and yours to run on your own PC without an account.

I am Sandra, a retired software engineer in Vienna. I design these apps and decide what is good enough; AI agents write the code. [What that means](docs/AGENTIC_AI.md)

| [SynthCraft](https://github.com/sandraschi/synthcraft) | [OrganCraft](https://github.com/sandraschi/organcraft) |
|---|---|
| [![SynthCraft: modular rack with patch cables](https://raw.githubusercontent.com/sandraschi/synthcraft/HEAD/docs/screenshots/01_eurorack_studio.png)](https://github.com/sandraschi/synthcraft) | [![OrganCraft: organ console with stops, keyboard and pedalboard](https://raw.githubusercontent.com/sandraschi/organcraft/HEAD/docs/screenshots/console.png)](https://github.com/sandraschi/organcraft) |
| Synthesizer and modular rack, also as a CLAP plugin | Virtual pipe organ that plays GrandOrgue sample sets |
| **[CelCraft](https://github.com/sandraschi/celcraft)** | **[GISCraft](https://github.com/sandraschi/giscraft)** |
| [![CelCraft: a cartoon cat in a neon alley on the animation stage](https://raw.githubusercontent.com/sandraschi/celcraft/HEAD/docs/images/workstation-dark-alley-cat.png)](https://github.com/sandraschi/celcraft) | [![GISCraft: a night map of Vienna with a cafe layer](https://raw.githubusercontent.com/sandraschi/giscraft/HEAD/docs/screenshots/02_vienna_map_preview.png)](https://github.com/sandraschi/giscraft) |
| 2D animation for hand-drawn cartoons and anime | Map workbench on OpenStreetMap, with offline routing |

## Pick an app

**Music and sound**

- [synthcraft](https://github.com/sandraschi/synthcraft) - synthesizer, modular rack, sequencer, drum machine
- [organcraft](https://github.com/sandraschi/organcraft) - virtual pipe organ for MIDI keyboards
- [djcraft](https://github.com/sandraschi/djcraft) - 4-deck DJ software with stem separation
- [speechcraft](https://github.com/sandraschi/speechcraft) - offline speech to text, wake word, spoken output
- [sdrcraft](https://github.com/sandraschi/sdrcraft) - radio receiver for RTL-SDR and SDRplay

**Pictures and worlds**

- [celcraft](https://github.com/sandraschi/celcraft) - 2D animation, ink and paint
- [splatcraft](https://github.com/sandraschi/splatcraft) - Gaussian splat viewer and editor
- [shadercraft](https://github.com/sandraschi/shadercraft) - procedural textures for games
- [gamecraft](https://github.com/sandraschi/gamecraft) - from a sentence to a playable Godot project
- [giscraft](https://github.com/sandraschi/giscraft) - maps, places, routes and layers

**Workshop and robots**

- [boardcraft](https://github.com/sandraschi/boardcraft) - check a KiCad board before you order it
- [makercraft](https://github.com/sandraschi/makercraft) - G-code preview and safety check, laser layout
- [robotcraft](https://github.com/sandraschi/robotcraft) - robot models, kinematics, LiDAR

**Your PC and your data**

- [tethercraft](https://github.com/sandraschi/tethercraft) - encrypted remote desktop without a cloud account
- [lifeboatcraft](https://github.com/sandraschi/lifeboatcraft) - disk images and restore for Windows (alpha)
- [magpiecraft](https://github.com/sandraschi/magpiecraft) - one catalogue for comics, films, music and books
- [wikicraft](https://github.com/sandraschi/wikicraft) - offline Markdown wiki with GitHub Wiki sync
- [devcraft](https://github.com/sandraschi/devcraft) - one dashboard for all your local git repos

**Small business**

- [smbcraft](https://github.com/sandraschi/smbcraft) - invoicing, bookkeeping, expenses, stock and helpdesk in one app, with Austrian tax rules
- Or take the parts on their own: [billcraft](https://github.com/sandraschi/billcraft), [buchcraft](https://github.com/sandraschi/buchcraft), [spendcraft](https://github.com/sandraschi/spendcraft), [stockcraft](https://github.com/sandraschi/stockcraft), [taskcraft](https://github.com/sandraschi/taskcraft)

There are about 75 craft repos: [see them all](https://github.com/sandraschi?tab=repositories&q=craft&type=source).

## What to expect

- **Young software.** Most of these apps are weeks old. Each README says what works and what does not yet.
- **Windows first.** Most apps have an installer that needs no admin rights. A few also have Linux and Mac builds. The files are not signed, so Windows may show a warning.
- **One engine, three ways in.** Most apps come as a window for you, a command line for scripts, and an MCP server, so an AI assistant can use the same functions you do.
- **Rust and egui.** The apps follow the pattern of Storytold's open-source [ArtCraft](https://github.com/storytold/artcraft) apps. They are not Storytold products.

## Oldies but goldies: the MCP servers

Before the Rust apps I built nearly 190 MCP servers in Python, which let AI assistants work with programs you already have. They are still here and still free, but **they are not our current work**. New work goes into the craft apps.

The favourites:

- [inkscape-mcp](https://github.com/sandraschi/inkscape-mcp) - vector graphics
- [blender-mcp](https://github.com/sandraschi/blender-mcp) - 3D
- [windows-computer-use-mcp](https://github.com/sandraschi/windows-computer-use-mcp) - Windows automation
- [calibremcp](https://github.com/sandraschi/calibremcp) - ebook libraries
- [freecad-mcp](https://github.com/sandraschi/freecad-mcp) - CAD

Some have a Rust successor: grandorgue-mcp became [organcraft](https://github.com/sandraschi/organcraft), sdr-mcp became [sdrcraft](https://github.com/sandraschi/sdrcraft), and worldlabs-mcp is moving into [splatcraft](https://github.com/sandraschi/splatcraft).

More: [the MCP fleet](MCP_FLEET.md), [the full catalog](MCP_CATALOG.md), [why so many repos](WHY_FLEET.md), [why the move to Rust](RUSTIFICATION.md)

## Say hello

Questions, bug reports and ideas are welcome in [Discussions](https://github.com/sandraschi/sandraschi/discussions) or in the issues of each app. More about me, the workshop and Benny the German Shepherd: [About Sandra](ABOUT.md)
