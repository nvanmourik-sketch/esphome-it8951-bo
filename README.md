# esphome-it8951-bo

A private copy of ESPHome's `it8951` display component (from ESPHome 2026.11.2) for one
Seeed reTerminal E1003 (10.3" ED103TC2 glass, IT8951 controller), loaded by its ESPHome
configuration through `external_components`. It exists to change how the panel is driven
to match Seeed's own firmware, one step at a time, each step judged with a test pattern.

Step 1: the unchanged ESPHome 2026.11.2 driver, with one extra line in the boot log
("Driver: B&O copy, step 1") to prove the copy is the one running.

Upstream: https://github.com/esphome/esphome/tree/2026.11.2/esphome/components/it8951
(license as upstream: ESPHome's C++ runtime code is GPLv3, its Python code MIT).

Step 2: drive the refresh the way the reference drivers do. Wait until the controller has
finished the previous refresh before loading a new picture; give the LUT-idle poll a 30 s
timeout instead of looping forever, and log how long each wait took; raise the busy
timeout from 5 s to 30 s; and send the E1003 Seeed's refresh command, DPY_AREA (0x0034),
which the 5 s timeout used to cut off mid-waveform.

Step 3: back to DPY_BUF_AREA (0x0037). With DPY_AREA (0x0034) the controller held HW_RDY low
for the full 30 s after the command word, before its arguments, until the driver reset it:
on this unit that command hangs the controller. Everything else from step 2 stays.
