# Minecraft music disc hard drive

A redstone hard drive that stores **1,944 bytes on 5,184 music discs**. The discs ride in eight chest minecarts. Set a number, press GO, and that cart drives out, has its discs read by 24 jukeboxes at once, and drives home again with everything back in place.

There are two builds, each a complete machine with filled carts:

| | [Hard drive](#hard-drive) | [Hard drive + reader](#hard-drive--reader) |
|---|---|---|
| What you get | The storage, with a redstone signal from each disc | The same storage plus a decoder and a 24 x 24 lamp screen that shows the data |
| **Download** | [**hard_drive.litematic**](downloads/hard_drive.litematic) | [**hard_drive_with_reader.litematic**](downloads/hard_drive_with_reader.litematic) |
| Size (x, y, z) | 109 x 25 x 107 | 109 x 67 x 115 |
| Blocks | 8,836 | 50,816 |
| Capacity | 1,944 bytes | 1,944 bytes |
| Reading on FAST | 22.5 bytes/s | 7.5 bytes/s |
| Reading on RUN | 4.5 bytes/s | 4.5 bytes/s |
| GO until the first disc is read | about 30 s | 26 to 35 s, depending on the cart |

Speeds are while a cart is being read. Made for Minecraft Java Edition 26.4.1.

## Hard drive

![The hard drive with its main parts labelled](images/hard_drive.png)

Use this one to connect the storage to your own redstone. Each of the 24 columns puts out the signal strength of the disc in its jukebox, from 1 to 8.

- **Download:** [hard_drive.litematic](downloads/hard_drive.litematic) for Litematica, or [hard_drive.schem](downloads/hard_drive.schem)
- **To start:** RUN and FAST are off in this file. Turn one on, set a cart number and press GO.
- **Output:** the dust at (36 + 14 x group + 2 x column, 11, 31), with group 0 to 3 and column 0 to 5.

## Hard drive + reader

![The hard drive with the lamp screen in front](images/hard_drive_with_reader.png)

Use this one to see the data. Every disc sets three dots of the screen, one above the other. New lines enter at the bottom and push the picture up, so all eight carts play as one long text of 648 lines.

- **Download:** [hard_drive_with_reader.litematic](downloads/hard_drive_with_reader.litematic) for Litematica
- **To start:** RUN and FAST are off in this file. Turn RUN on, set the number to 0 and press GO. When the BUSY lamp goes off, send cart 1, and so on up to 7.

The picture above shows an earlier sample text. The carts in the download hold a text about the drive itself, one topic per cart:

![The text on the eight carts](images/screen_text.png)

## Paste it

1. Load the file in Litematica, in creative mode in a single-player world. On a server the mod may paste through commands, which leave out the discs.
2. Place it in empty air, above the ground. **Do not rotate or mirror it**, or some carts will not find their way home.
3. Turn on RUN or FAST after pasting. Both are off in the files, and nothing is read until one of them is on.
4. Stay near while it runs, with simulation distance 8 or more. The whole build has to stay loaded while carts are out.

## Controls

Both builds have the same controls. Positions are (x, y, z) from the west, lowest, north corner.

| Control | Position | What it does |
|---|---|---|
| Number levers 1, 2, 4 | (21, 6, 59), (21, 6, 63), (21, 6, 67) | Pick a cart, 0 to 7 |
| GO button | (8, 6, 71) | Sends that cart. Keep the number set for 2 seconds after GO |
| BUSY lamp | (14, 5, 74) | GO is ignored while it is lit |
| RUN lever | (19, 9, 9) | One disc per column every 2 s |
| FAST lever | (16, 9, 10) | Every 0.4 s, or every 1.2 s with the reader |
| Step button | (26, 9, 22) | One disc per column |
| HOLD lever | (98, 9, 41) | Keeps returning carts in the queue |
| ONE button | (101, 9, 44) | With HOLD on, releases one cart |

If the shulker boxes do not drop into the dispensers, RUN and FAST are both off. Turn one of them on.

## How it works

1. **Pick:** the three number levers choose one of eight bays, and GO sends its cart out.
2. **Unload:** the cart drops one shulker box into each of 24 columns.
3. **Read:** hoppers move the discs one at a time through a jukebox. A comparator turns each disc into a signal strength.
4. **Refill:** the discs go straight on into an empty box below, in the same order. The cart picks up the refilled boxes on its way back.
5. **Go home:** each cart carries a dye as a label. A hopper in front of each bay catches only its own colour and throws the switch, so the cart always finds its bay.

With the reader, a decoder in each column turns the signal strength into three dots. Each pixel is a locked repeater that copies the pixel below it, and all 24 rows move up in the same tick.

## Store your own data

Eight kinds of disc make 3 bits each. The signal strength is what the hard drive puts out, and the dots are what the reader shows.

| Disc | Signal strength | Top dot | Middle dot | Bottom dot |
|---|---|---|---|---|
| 13 | 1 | off | off | off |
| cat | 2 | on | off | off |
| blocks | 3 | on | on | off |
| chirp | 4 | off | on | off |
| far | 5 | off | on | on |
| mall | 6 | on | on | on |
| mellohi | 7 | on | off | on |
| stal | 8 | off | off | on |

One cart holds 24 boxes of 27 discs, which is 648 discs or 243 bytes.

- Cart slots 1 to 24 each hold one shulker box, for the columns from west to east (left to right on the screen).
- Cart slot 25 holds the label, one dye. For bays 0 to 7: white, orange, yellow, lime, light blue, blue, purple, red. Leave slots 26 and 27 empty.
- Fill each box from slot 1 on, without gaps. All 24 boxes of a cart need the same number of discs.
- To clear the screen, send a cart with eight 13 discs in every box.

## What was tested

Both machines ran on a Java 26.4.1 server with the game sped up.

- **Hard drive:** 226 trips with random carts at random moments. Every disc came back in its place and every cart found its bay.
- **Reader:** 57 random carts on RUN, on FAST and with the step button, without a wrong pixel.
- **Files:** the reader's `.litematic` was pasted by a program that follows Litematica's paste steps, and all eight carts then played correctly. The hard drive's `.litematic` and `.schem` were compared block by block with the tested machine.
- **Not tested:** these files in the mods themselves, chunks unloading while carts are out, server lag, and other game versions.

## Main materials

| Block | Hard drive | Hard drive + reader |
|---|---|---|
| Smooth stone | 4,215 | 23,630 |
| Redstone dust | 2,487 | 11,302 |
| Repeater | 540 | 7,731 |
| Redstone torch | 108 | 2,392 |
| Redstone lamp | 1 | 2,305 |
| Rails of all kinds | 627 | 627 |
| Comparator | 56 | 502 |
| Hopper | 456 | 456 |
| Glass | 51 | 999 |
| Target | 0 | 576 |
| Redstone block | 90 | 91 |
| Dispenser, piston, chest | 48 each | 48 each |
| Jukebox | 24 | 24 |

Both also need 24 hopper minecarts, 8 chest minecarts, 216 shulker boxes and 5,184 discs.
