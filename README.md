# esphome-it8951-bo

A private copy of ESPHome's `it8951` display component (from ESPHome 2026.11.2) for one
Seeed reTerminal E1003 (10.3" ED103TC2 glass, IT8951 controller), loaded by its ESPHome
configuration through `external_components`. It exists to change how the panel is driven
to match Seeed's own firmware, one step at a time, each step judged with a test pattern.

Step 1: the unchanged ESPHome 2026.11.2 driver, with one extra line in the boot log
("Driver: B&O copy, step 1") to prove the copy is the one running.

Upstream: https://github.com/esphome/esphome/tree/2026.11.2/esphome/components/it8951
(license as upstream: ESPHome's C++ runtime code is GPLv3, its Python code MIT).
