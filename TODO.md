# esp32gs roadmap

Proposed work in priority order. See [Development](README.md#development) for the current project.

1. **Profile a repeatable 3½-inch floppy load on the MaTouch.** Use an
   IWM-heavy GS/OS launch and `components/apple2gs/gs.c` profiling to measure
   time spent in bit-cell stepping, frame pacing and DMA/PSRAM pressure.
   Compare with a hard-disk launch and check that candidate changes preserve
   disk reads and output on the Tab5.

2. **Preserve an IIGS clock set in the Control Panel.** Trace the periodic RTC
   refresh in `components/apple2gs/gs.c` and decide how to anchor guest time.
   Check a set-before-NTP case, a backward host correction and a boot-time
   read, using a simulated clock on the host before repeating on a board.

3. **Recheck sound with an original Ensoniq workload.** Add a reproducible game
   or music sequence to the existing `tools/doc_software_test.py` coverage.
   Record host PCM plus board underrun counts and listen on both boards. Use
   the recording to distinguish guest DOC scheduling errors from speaker buffer
   dropouts.
