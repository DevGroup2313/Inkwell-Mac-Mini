# Inkwell's editions

Every build of Inkwell is made into every edition below, in the same session (the working rule "Every edition follows every
build", CLAUDE.md). The release that makes a build writes each row's new build here. A row that waits says what it waits for, and
the build is not complete while it waits. Inkwell's source is private (DevGroup2313/Offline-pro, branch claude/tender-fermat-3f415n);
each device repository builds from its own copy of the page.

Main follows every release (the owner's word, 31 December 2026, asked whether main should follow each Inkwell release as
Ingenium's does: "Merge Inkwell main"). After a release is pushed, each of the four repositories' main becomes a merge of the
release branch whose files are the branch's exactly, marked [skip ci] so that no build starts; GitHub shows main on the front page,
which then opens with the download links. A change made on main alone is first brought into the branch, never lost.

| Edition | Where it lives | Devices | Build | Made by | Checked by |
| --- | --- | --- | --- | --- | --- |
| Inkwell for Mac | Inkwell-Mac-Mini: `web/Inkwell.html` and `Build on this Mac (Python)/`; the release tagged `inkwell-mac` (Inkwell-Mac-AppleSilicon.zip, Inkwell-Mac-Intel.zip), marked the latest | Mac (Apple silicon and Intel) | 7.57 (31 December 2026) | the page from the source's `tools/make757.py`; `.github/workflows/build-mac.yml` | the source's `tools/checks757/` on the page; the workflow's own test of the app; each file downloaded from the release |
| Inkwell for the Intel Mac | Inwell-Mac-Intel: the same files and the same workflow; its own release tagged `inkwell-mac` | Mac (Intel and Apple silicon) | 7.57 (31 December 2026) | as above | as above |
| Inkwell for Windows | Inkwell-Windows: `web/Inkwell.html` and `Inkwell-Windows/`; the release tagged `inkwell-windows` (Inkwell-Windows-Setup.exe), marked the latest | Windows | 7.57 (31 December 2026) | the same page; `.github/workflows/build-windows.yml` | the workflow's test of the program; the file downloaded from the release |
| Inkwell for the Fire tablet | Inkwell-Android-fire: `app/src/main/assets/Inkwell.html`; the release tagged `inkwell-fire-tablet` (Inkwell-Fire-Tablet.apk, signed with Android's test key), marked the latest | Fire tablet and Android | 7.57 (31 December 2026) | the same page; `.github/workflows/build-apk.yml` | the page inside the APK compared with the page released; the file downloaded from the release |
| Inkwell for iPhone and iPad | the kit in the source (`Inkwell-iOS`), built on a Mac with Xcode | iPhone and iPad | kit 7.57 (31 December 2026), given to the owner: waits to be built on a Mac with Xcode (no repository builds it on GitHub) | the source's `packaging/make_packages.py` | on the device |
| The web app | the package for the owner's own site (`Inkwell-Web` in the source) | web | package 7.57 (31 December 2026), given to the owner: waits to be put on the site | the source's `packaging/make_packages.py` | in a browser |
| The copy in Ingenium's app library | Ingenium-Mac-Mini: `source/build/apps/builtin/inkwell.html.gz` | (inside Ingenium) | 7.56 in Ingenium 9.12; 7.57 in Ingenium 9.13 (being made) | Ingenium's `apps/update_builtin.py`, as its own step | Ingenium's own checks |
| The copy The Offline Project carries | Offline-project-forest: `apps/inkwell.html`, with the hall's shim | (inside The Offline Project) | 7.56 (its build 9): 7.57 waits for its build 10 | copied in as its own step | The Offline Project's checks |
