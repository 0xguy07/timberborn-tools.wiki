# Roadmap

What is missing, what is planned, and where help is welcome. Nothing here is dated; items move when they move.

## Rebuild the Beaver Bridge mod source

The highest-value gap. The mod shipped as version 0.8.0 and worked, but its C# source was never committed, so only the compiled `Code.dll` and `manifest.json` survive locally. Everything needed to rebuild it is on [Modding Guide](Modding-Guide): toolchain, registration, the main-thread job pump, the placement chain, every endpoint, and the runtime gotchas. The rebuild should also fix the two known bugs, auto-orientation and the unfinished-building reachability check.

This needs the game running, so it waits for a session when it can. Build against the installed game's `Managed` folder: the game is on 1.1.2.7 and the saved 1.1.2.4 reference assemblies are stale for 628 of 658 files. A static API check against 1.1.2.7 is in `docs/modding-notes.md`.

## Map tools

- **Parameterise the generator.** Map size, seed, datum slope, build-zone size and the reserve table are constants at the top of the script. Expose them as flags so Practice Valley becomes one preset of a general valley generator.
- **Validator checks for other map styles.** The river checks assume a north-to-south valley. Lake maps, deltas and badwater maps need their own.
- **A fresh-map validator profile.** Some checks compare against the shipped Plains map and assume Practice Valley's design targets. Split "is this a valid `.timber`" from "does this meet Practice Valley's goals".
- **Confirm 1.1.x map loading.** The map tools were verified on 1.0.13.1; the bridge on 1.1.2.4. Regenerate with the current `GameVersion` string and load it in-game.

## Save bridge

- **Linux and Windows save paths.** The default lookup only knows macOS folders; `TIMBERBORN_DIR` is the workaround.
- **Iron Teeth coverage.** Housing capacity and generator tables have Iron Teeth entries, but every report was validated on a Folktails colony.
- **A path-connectivity model** so district attribution for unstaffed buildings stops being a nearest-centre guess.
- **Power network reconstruction** from shaft and generator positions, to replace the nominal horsepower table with a real balance.

## Docs

- **Screenshots** of Practice Valley in-game, and of a bridge report in a client.
- **A worked example** of writing a tiny map by hand from the format page, to prove the spec is complete.

## Contributing

Open an issue with the map or save that misbehaves, or a pull request with a new validator check or bridge report. Keep game binaries, saves and shipped maps out of the repo.
