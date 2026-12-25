Inkwell 7.55 for the Mac mini (Apple Silicon)
=============================================

WHAT IS HERE
------------
- Releases: the ready-made 7.55 app, built by GitHub from this kit. From 7.55 it is a plain zip, as the other apps
  have, no longer a disk image: the release "Inkwell for Mac (the newest)" (tag inkwell-mac) always holds the newest,
  Inkwell-Mac-AppleSilicon.zip for M1 and later and Inkwell-Mac-Intel.zip for Intel Macs, and each build keeps its own
  release too ("Inkwell 7.55 for Mac (build N)"). The browser opens the zip by itself; open Inkwell.app (or put it in
  Applications first, replacing the old one), and follow "READ ME FIRST - MAC MINI.txt" for the first open.
- builds/: the ready-made 7.52 Mac app, made in October (unzip, drag Inkwell.app to Applications).
  No zip was put under builds/ here this time; the release above is 7.55.
- The build kit: the same files GitHub Actions builds from
  (.github/workflows/build-mac.yml). A push to main builds again
  and publishes the result as a release of this repository.
- WORKFLOW build-mac.yml (copy).txt: the workflow as a plain text file.
- INKWELL_HANDOFF_v7p*.txt: the notes from each version, newest last.
- LICENCE.txt: all rights reserved; no licence is granted.

Look for "v7.55" beside the date at the top of Inkwell to know this
version is running.

New in 7.55: Inkwell for Mac comes as a plain zip, as the other apps do. The browser opens it and
Inkwell.app is ready, with no disk image to open, drag from and put away. The window opens at the
size it was left at (cut to the screen if that screen is smaller), and the first time at most of
the screen. The app checks that its seal is really shown as its icon (the Finder flag, not only the
icon file), so the Desktop and the Dock show the seal full size, with no grey square. The
introduction door of the third design, the owner's choice, fills the whole window by Day and by
Night. See INKWELL_HANDOFF_v7p55.txt.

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
