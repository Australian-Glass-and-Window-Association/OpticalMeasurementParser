# AGWA's changes to OpticalMeasurementParser

This repository is the Australian Glass and Window Association's fork of
[LBNL-ETA/OpticalMeasurementParser](https://github.com/LBNL-ETA/OpticalMeasurementParser).
AGWA's work is on the branch `agwa-v2.0.0` and the tag `v2.0.0-agwa.1`, built on LBNL's tag
`v2.0.0`. Every other branch and tag is LBNL's, unchanged.

## Why the fork exists

- **Continuity.** AGWA's library build fetches its sources from AGWA's own copies, so it does not
  depend on the upstream repositories staying available. (The unit test build also fetches
  googletest, from github.com/google, as LBNL's does.)
- **No XMLParser.** Reading BSDF XML files is the only part of this library that uses XMLParser,
  which is licensed differently from the rest of the code (see the header of its `xmlParser.h`).
  AGWA's use needs none of it, so AGWA's branch builds without it.

## What differs from LBNL's v2.0.0

Two small commits change the build, and a third adds this file.

| Commit | Change | Files |
|---|---|---|
| `AGWA: fetch nlohmann/json from AGWA's fork` | nlohmann/json is fetched from `Australian-Glass-and-Window-Association/json`, at the same commit as before | `CMakeLists-nlohmann_json.txt.in` |
| `AGWA: BSDF XML reading is optional and off, so XMLParser is not needed` | a new option, `OPTICS_PARSER_XML`, OFF on this branch; when off, XMLParser is not fetched, built or linked, and the BSDF XML functions and their test are compiled out | `CMakeLists.txt`, `src/CMakeLists.txt`, `src/Parser.cpp`, `src/Parser.hpp`, `test/CMakeLists.txt` |

How the option is expressed:

- **C++:** no line is changed. The `xmlParser.h` include, `parseOptionalDoubleNode`,
  `parseBSDFXML`, `parseBSDFXMLString`, `parseBSDFXMLFile` and their two public declarations in
  `Parser.hpp` are wrapped in `#ifdef OPTICS_PARSER_XML`.
- **CMake:** the XMLParser include and the XMLParser link go under `if(OPTICS_PARSER_XML)`, which
  also adds a PUBLIC compile definition `OPTICS_PARSER_XML`. The test
  `read_bsdf_xml_file.unit.cpp` moves from the `add_executable` list to a `target_sources` call
  under the option.

Every changed place carries a comment starting `AGWA:`.

## LBNL's behaviour, when it is wanted

Configure with `-DOPTICS_PARSER_XML=ON`. The library then builds the same sources as LBNL's v2.0.0,
with XMLParser fetched from LBNL's repository at its `main` branch, as LBNL's build fetches it.
nlohmann/json still comes from AGWA's fork, at the same commit.

## Taking a new LBNL version

The changes are kept as separate commits so that a new version takes them again in a few steps:

1. `git remote add upstream https://github.com/LBNL-ETA/OpticalMeasurementParser.git` (once), then
   `git fetch upstream --tags`.
2. `git switch -c agwa-<version> <version>`, a new branch on LBNL's new tag.
3. List AGWA's commits with `git log --oneline v2.0.0..agwa-v2.0.0`, then `git cherry-pick` them,
   oldest first.
4. If a commit conflicts, keep LBNL's new lines and put any new use of XMLParser inside the same
   `#ifdef OPTICS_PARSER_XML` or `if(OPTICS_PARSER_XML)` guard.
5. Check that nothing still points upstream: `grep -n "GIT_REPOSITORY" CMakeLists-*.txt.in` shows
   only `Australian-Glass-and-Window-Association` addresses (XMLParser's, used only with the option
   on, excepted). googletest in `test/CMakeLists.txt.in` is fetched only by the test build.
6. Make sure the commit or tag each `GIT_TAG` names exists in AGWA's fork of that source. GitHub
   forks do not take new upstream commits or tags on their own: in a clone of the fork, add LBNL's
   (or nlohmann's) repository as `upstream`, `git fetch upstream --tags`, and `git push origin`
   the tag, or the branch holding the commit.
7. Build with the option off and run the tests; then tag `<version>-agwa.1` and push the branch
   and the tag. Update WinCalc's AGWA branch to fetch the new tag.

Never move or rewrite LBNL's branches or tags in this fork.

## Licence

The code is LBNL's, under the licence in `LICENSE`, which is unchanged. That licence says changes
made public are licensed to LBNL on the terms it sets out; AGWA's changes here are made public on
those terms.
