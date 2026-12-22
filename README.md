Inkwell 7.54 for the Mac mini (Apple Silicon)
=============================================

WHAT IS HERE
------------
- Releases: the ready-made 7.54 app, built by GitHub from this kit (the newest "Inkwell 7.54 for Mac"; take the
  AppleSilicon .dmg). Open it, drag Inkwell into Applications, and follow "READ ME FIRST - MAC MINI.txt".
- builds/: the ready-made 7.52 Mac app, made in October (unzip, drag Inkwell.app to Applications).
  A 7.54 zip was not made here this time; the release above is 7.54.
- The build kit: the same files GitHub Actions builds from
  (.github/workflows/build-mac.yml). A push to main builds again
  and publishes the result as a release of this repository.
- WORKFLOW build-mac.yml (copy).txt: the workflow as a plain text file.
- INKWELL_HANDOFF_v7p*.txt: the notes from each version, newest last.
- LICENCE.txt: all rights reserved; no licence is granted.

Look for "v7.54" beside the date at the top of Inkwell to know this
version is running.

New in 7.54: two engines for the writing model, as Ingenium carries them. The proven engine,
llama.cpp b12833 (the one 7.53 carries), stays the default and runs the measured writing model as
before. Beside it, a newer engine, llama.cpp b13581, runs only a model the proven one cannot read,
such as MiniCPM5 15B brought in with "Import a .gguf file". Both engines are now fixed by their
release and checked by their fingerprint when GitHub builds the app. See INKWELL_HANDOFF_v7p54.txt.

New in 7.53: the sticky notes gain four papers, Clavis's Hydrangea, Orchid, Lilac grey and Wisteria,
each with its own deep night; Gilt's night is now Clavis's champagne taupe. The other papers are
unchanged. Also the corrector's Stage G8 (commas and tense). The Mac app: one Inkwell in the Dock
(the companion server showed as a second one since 7.50), and the true 3D wax seal as its icon, round
and at its full size on macOS 26. See INKWELL_HANDOFF_v7p53.txt.

The Mac mini runs the stronger writing models and, from 7.43, serves Inkwell itself to an iPhone or iPad on the home Wi-Fi (Studio, Engine, Share).
