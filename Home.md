## Backgroup

This project uses Arduino to reset the chip inside your Canon printer's MC-G02 Maintenance Cartridge, so that bring the chip back to a like-new status, and reuse the cartridge again and again.

#### What is Maintenance Cartridge

Maintenance Cartridge is a cartridge inside some printers, not limited to Canon, it's the place where the "wasted inks" are stored. This cartridge will eventually become full, and you printer will reuse to print and more. Then normally you have to buy a new one from Canon.

#### What is MC-G02

MC-G02 is one type of Maintenance Cartridge used inside the recent Canon PIXMA G series printers. 

#### What Stops you from reusing the MC-G02 Maintenance Cartridge

You can detach the MC-G02 cartridge printer pretty easily, and you can clean it by youself and remove the accumulated ink inside. Canon doesn't use a sensor to detect how much ink is indeed inside the cartridge; instead there is a chip on the cartridge, which behaves as a "counter", and get increased each time the cartrige is used. Even if you have cleaned wasted ink inside the cartridge, the counter inside chip won't got decreased, and the printer will still refuse to print.

#### Back to this Project

This project allows you to "reset" the counter inside the chip mentioned above. Then you can resue the MC-G02 cartridge.

## Usage

#### Prerequisite
To use this project, you need:

Know basic usage of Arduino, like upload program to Arduino and run, read output from Serial Monitor.

Remove the chip from the cartridge and connect it to Arduino.

#### Overview

This project consist of a read(dump) program and a write program.

The write program is literally the resetter of the chip. But in order to use the write program, you need a rom. 

To get a rom, you need either:
1. get it from someone else who already did the dump, maybe on the internet.
2. dump a rom by youself. 

The dumped rom just allows you to set the cartrige back to exactly the same status as the time the rom is dumped, thus can be used to reset the cartridge. So if you want to dump it by youself, do it early, before you cartridege is filled up.

#### Connect the chip to arduino

<img src="https://github.com/wangyu-/canon_mc-g02_resetter/blob/90f3febe345bee0e14daf593a8b206829f14307f/images/wire1.png" width="400">
<img src="https://github.com/wangyu-/canon_mc-g02_resetter/blob/90f3febe345bee0e14daf593a8b206829f14307f/images/wire2.png" width="390">
<img src="https://github.com/wangyu-/canon_mc-g02_resetter/blob/90f3febe345bee0e14daf593a8b206829f14307f/images/wire3.png" width="340">

