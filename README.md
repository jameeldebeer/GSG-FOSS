# FOSS ports for Atari GameStation Go

[Download the playable Free Games Pack on itch.io](https://jdvideogameproductions.itch.io/gamestation-go-december-2026-free-games-pack). Players only need the ZIP on that page.

## Sources for the 31-game pack

The [source release](https://github.com/jameeldebeer/GSG-FOSS/releases/tag/gsg-2026.12.27) has two developer downloads.

- [SuperTux and SuperTuxKart](https://github.com/jameeldebeer/GSG-FOSS/releases/download/gsg-2026.12.27/SuperTux-SuperTuxKart-gsg-2026.12.27.tar.gz) includes SuperTux 0.6.3 and SuperTuxKart 1.4, the Go changes, HDMI audio, TV scaling, controls and build inputs.
- [Additional FOSS ports and folder helper](https://github.com/jameeldebeer/GSG-FOSS/releases/download/gsg-2026.12.27/GSG-FOSS-Ports-gsg-2026.12.27.tar.gz) includes C-Dogs SDL, The Legend of Edgar, Enigma, Hex-a-Hop, Kobo Deluxe, Freedoom, Barrage, LBreakout2, LBreakoutHD, LMarbles, LPairs, LTris, the Go adapters and the creator biography helper.

Extract each named archive in its own empty directory on Linux, run `sha256sum -c SOURCE.sha256` there and follow `BUILD.md`. GitHub's automatic repository snapshots contain just this index.

The [December 23 source release](https://github.com/jameeldebeer/GSG-FOSS/releases/tag/gsg-2026.12.23) remains available for the first 31-game download. Its two developer archives match the games in that release. The licensing revision updates the notices, build instructions and source manifests. The game executables are unchanged.

The [December 22 Tux archive](https://github.com/jameeldebeer/GSG-FOSS/releases/download/gsg-2026.12.22/SuperTux-SuperTuxKart-gsg-2026.12.22.tar.gz) matches the previous 17-game download.

## Credits

SuperTux is by Bill Kendrick and the SuperTux Team. SuperTuxKart is by the SuperTuxKart Team and contributors. GameStation Go ports by JD Video Game Productions. See each project's license, credits and asset notices. SuperTux uses GPLv3 and SuperTuxKart uses GPLv3 or later. See bin/foss/LICENSES.txt in the player ZIP for the individual terms for all 16 FOSS entries. The SkiOpen port retains the original MIT notice and separately credited music. Its source is outside these two archives. Supporting libraries and assets retain their individual licenses.
