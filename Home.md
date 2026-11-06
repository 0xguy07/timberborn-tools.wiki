# timberborn-tools

Tools and notes for [Timberborn](https://mechanistry.com/timberborn), built by reading the game's files and assemblies instead of guides. Plain Python, no dependencies beyond Pillow for one thumbnail.

New here? Start with **[Getting Started](Getting-Started)**.

## Where to go

| If you want to... | Read |
|---|---|
| Install the tools and run them once | [Getting Started](Getting-Started) |
| Play the generated beginner map | [Practice Valley](Practice-Valley) |
| Write your own `.timber` map from code | [Timber Map Format](Timber-Map-Format) |
| Know why a hand-built map floods, puddles, or dies on load | [Map Design Rules](Map-Design-Rules) |
| See every check the validator runs | [Validator Checks](Validator-Checks) |
| Ask a model about a running colony | [Save Bridge](Save-Bridge) |
| Understand footprints, stacking, districts, wellbeing and power | [Mechanics Notes](Mechanics-Notes) |
| Build a mod that talks to the live game | [Modding Guide](Modding-Guide) |
| See what is planned or missing | [Roadmap](Roadmap) |
| Know what each tool can touch before running it | [SECURITY.md](https://github.com/0xguy07/timberborn-tools/blob/main/SECURITY.md) in the repo |

## What is in the repo

- **Map tools.** A generator that builds a 128x128 map from scratch, a validator with about fifty checks, and an arable-land measurer. Scripts take the map path as an argument.
- **Save bridge.** A read-only MCP server over `.timber` saves. Reports on districts, food and water, power, logistics, construction, and workplace productivity.
- **Docs.** The reverse-engineered map format, mechanics measured from a 600-day colony, and build notes for a C# mod that exposes the live game over local HTTP.

Verified against game version 1.1.2.4 for the bridge and 1.0.13.1 for the map tools. Not affiliated with Mechanistry.

Source: https://github.com/0xguy07/timberborn-tools
