# Prose

A Pebble watchface that writes the time as a sentence. Large Cormorant Garamond letters name the hour, with smaller italic words connecting the phrases.

![Prose 0.1.1 on a Pebble Time 2: "it is five past ten"](evidence/emery-hero.png)

The English setting uses familiar five-minute phrases: "ten past six," "a quarter till three," and "twelve o'clock." The words round down to the current five-minute interval. The face updates once a minute and works offline.

## Watches and settings

Prose runs on the rectangular Pebbles:

| Platform | Watches |
|---|---|
| Basalt | Pebble Time, Pebble Time Steel |
| Diorite | Pebble 2 |
| Emery | Pebble Time 2 |
| Flint | Pebble 2 Duo |

Each display size has its own spacing and type sizes. Monochrome watches use solid lettering; color watches have softer gray connecting words.

In the Pebble phone app's face settings you can pick one of 13 languages (English, German, French, Italian, Spanish, Portuguese, Dutch, Swedish, Ukrainian, Japanese, Chinese, Korean and Arabic) and one of four themes (Original, Paper, Amber and Ice). The watch saves both and keeps them offline.

Install the current version (0.1.5) from the [Pebble Appstore](https://apps.repebble.com/0aaaa16fba454f08bc4abb09), or build it from this repository. Generated packages, source ZIPs and checksums go in the ignored `release/` directory.

## Build

Use Pebble SDK 4.33.1 and its command-line tool. The repository includes the fonts and generated lettering the build needs.

```sh
npm ci --ignore-scripts
pebble build --sdk 4.33.1
```

The checks need Node.js, a C compiler (including Clang), Python 3 and the packages in `test/requirements.txt`. Packaging and emulator checks use the Python environment that comes with `pebble-tool`.

```sh
python3 -m pip install -r test/requirements.txt
make test
python test/package.py
python test/emulator-language.py basalt --fresh
python test/package.py --evidence build/evidence
python test/independent.py
```

Run these commands after the build, using the `pebble-tool` Python environment for commands beginning with `python`. Run the emulator check for each of Basalt, Diorite, Emery and Flint before you package a release. `test/package.py --evidence build/evidence` validates those captures and stages the package, source archive and checksums in `release/`. `test/independent.py` builds that archive outside the checkout and compares the native code and resources.

`make test` compares all 1,440 daily English phrases with the web clock grammar, checks rendering under sanitizers, verifies the 13-language fixture and 24 declared language resources, and exercises the custom phone settings. The settings check uses the built phone bundle when present and otherwise uses `src/pkjs/index.js`. `make settings-test` runs that settings check separately. To regenerate English lettering, run `make assets` before rebuilding.

The tracked screenshots and JSON reports in `evidence/` are historical evidence for 0.1.1, including the former Chalk and Gabbro targets. They do not validate 0.1.5, its larger type or its current four-platform configuration. Fresh build, emulator and independent-package checks are required for a new release. Physical-watch readability and battery use remain unverified.

## Type size

Each screen uses one steady type size: the largest at which every phrase fits, so the lettering never changes size from one minute to the next. `test/generate.py` scales the type and spacing together until a run would come within 6 px of a side, or the stack within 4 px of the top or bottom. English is limited by "twenty five," which never wraps: it is set at 20, 30 and 43 px on Basalt, Diorite and Flint, and at 28, 42 and 59 px on Emery. The italic and roman words keep their proportions.

`tools/languages/generate.py` applies the same rule to every language on every screen, with one scale per language. A few runs, such as the Ukrainian words for eleven and twelve, were already too wide and keep a narrower size. `test/multilingual-layouts.json` records each scale. See `tools/languages/README.md` for how the language resources are made and checked.

## Source

I made Prose and the original [Spoken Prose web clock](https://datapoems.io/clocks/dial-prose/). The web source is kept in `reference/source.html`, and the native face keeps its five-minute timing. The multilingual grammar and source hashes are under `reference/multilingual/`. Each language uses its own grammar from that source. The web version's palette controls are not part of this face.

Earlier commits contain absolute paths from the original build machine.

## License

My code is under the [MIT License](LICENSE), copyright 2026 Luke Steuber.

- [Cormorant Garamond](https://github.com/google/fonts/tree/main/ofl/cormorantgaramond) is by Christian Thalmann and the Cormorant Project Authors, under the SIL Open Font License. Its license and source fingerprints are in `resources/fonts/`.
- CJK and Arabic lettering uses Noto font subsets under the SIL Open Font License. Licenses and source fingerprints are in `resources/fonts/multilingual/`.
- The bundled tinf decoder is copyright Joergen Ibsen, under the zlib license. Its notice and local changes are in [tinf-LICENSE](src/c/tinf-LICENSE) and [tinf-provenance.json](src/c/tinf-provenance.json).
- Phone settings use the custom page in `src/pkjs/index.js` and controls in `src/pkjs/theme-settings.json`. The package manifest still lists the unused `@rebble/clay` dependency, which retains its own MIT notice.

## Related

- [In a browser](https://datapoems.io/clocks/dial-prose/)
- [Pebble collection](https://ambient-time.com/watch/pebble/)
