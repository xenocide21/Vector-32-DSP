# Unmodified upstream source

This folder is a pristine copy of the upstream source. Do not edit files in here.

- PicoDrive: https://github.com/irixxxx/picodrive, commit 26ecb2b6358fefba24e3d68b9eb2efba7f10d5ee (git archive of the fork xenocide21/picodrive master, same tree)
- libpicofe: fork xenocide21/libpicofe, commit a2697389e76744cfa0c56c13a172845c45ede719, placed at platform/libpicofe (the upstream submodule path)
- Not included: cyclone68000, emu2413, libchdr, and dr_libs submodules. They were not readable from the session, and cyclone is ARM-only.

The Vector build (src/) cherry-picks files from here. Changes go in src/, with a record of the source path and commit.
