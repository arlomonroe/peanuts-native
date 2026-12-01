<!-- PEANUTS: Peanuts-only provisional profile; Mac and Android bring-up evidence and limits. -->
# Horizon Chase Turbo (`01009EA00B714000`)

Update 2.1, SDK 10.4.1, Unity 2018.4.27f1 IL2CPP, FMOD, three DLC. Provisional profile from the survey; the table has 1,684 shader keys. The Mac host reaches the title screen at 60 fps.

## Android

On an AYN Thor (Adreno 740, Android 13, the test app, Turnip T30) the title screen and a San Francisco race hold 60 fps (2026-11-29). The overhead gantry sign in the race draws as plain gray boxes; the one on the title screen has its arrows. On the phone's own Adreno driver (Qualcomm, driver `0x802a4035`, before 512.800) it holds 60 fps at about 51 draws a frame (2026-11-30). A race was not driven on that driver, so the gantry sign was not compared.

Unity pauses the game while the app is not in front. Opening the launcher's control activity to press a button takes the focus and pauses it; lines appended to the `DM_CTL` file do not.

## What it needs

| Setting | Where | Why |
|---|---|---|
| `mem_reserve 0x140000000`, `mem_alias 0x118000000`, `mem_stack 0x10000000`, `app_pool 0xCD500000` | [`game.tsv`](game.tsv) | a 5 GB block with a 4.375 GB alias. In the first 15 s of `nnMain` the regions reach alias +3.21 GB, inside that alias (2026-11-29, rewrite `18f9b8ccd71b`). The heap check found no heap |
| `sys_resource 0x1000000` | `game.tsv` | the NPDM declares 16 MB of system resource |

## Open

The gantry sign's gray boxes are not investigated. More than one race and the three DLC are not tested. The runs were at the game's own 60. Median and slowest frame time, game speed at other caps, and the memory peak were not recorded, and no run was kept for 10 minutes. iOS is not brought up.
