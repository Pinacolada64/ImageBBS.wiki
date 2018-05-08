# Image 2.O Quick Start Guide - X-Tec

## Introduction
Image v2.0 was a project started in 1991 by New Image Software, Inc. as an upgrade to the popular Image vl.2a. The project was never fully completed but by 1994 it was far enough along to allow Alpha-Test/Development boards to run copies of it on dial-up, land line modems.

I received a copy of Image 2.0 in the summer of 2016 from the sysop of one of the Alpha-Test boards as a copy of his June, 1995 backup disks.

## Preparation
Image 2.O follows the same "Image Drive" assignments as Image l.2:
1. System drive: `s.*`, `n.*` files
2. Email drive: `m.*`, `nm.*` files
3. Etcetera drive: `e.*` files
4. Directory drive: `d.*` files
5. Program drive: `+*`, `++ *`, ~scn.~, `im.*`, `i.*` files
6. User drive: `u.*` files

Boot drive: Image will boot from any device/drive but must contain the following files:
`boot 2.0`, `im`, `m1 2.0`, `image 2.0`, and `ml.rs232`. Note: This `.d81` file contains 282 individual files. While it‘s possible to run Image 2.O
from a single 1581 drive, as Image creates new files, you will soon hit the 298 directory entry limit
for 1581 drives. Keep that in mind as you copy these to their appropriate ”Image
drives.

1. Use `fcopy+` or your favorite copy program for copying files to their Image drives.
I recommend using `COPY-ALL.64L` by Jim Butterfield for copying the two REL files.
2. Edit the `+/lo.on` by adding at the end of line 4074 `:ll%=40` (lower case LL)
3.
 The file "+/modem'一is customized for use with the C64NET W工FI Modem at
2400 baud on port 6407. Line 4006 includes as part ofthe initia宣ization string,
’’s41=1a6407’’w血ch with the C64NET modem sets the standby listening port to answer
On the first ring on port 6407. You may need to edit line 4006 to suit your modem
device.
量血st租II租債o皿
l.
 Type: 1oad’’boot 2.0”,X,1 (x= device # ofyour boot drive)
2.
 When prompted to select between Configure a New Board or Convert From
l.2/1.2a, enter l to Configure a new board.
NOTE: Converting from l ,2/1.2a DOES NOT WORK.
3.
 Part I二Sysop Infomation - Enter the infomation asked for.
4.
 Part II: Device, Dhve Con丘guration
CIook setting: - Optious l and 2 have been tested and work. Ifyou want Image to
set the cIook from your CMD device, select 2 now. It will be di飾cult to change it
later. Continue with se備ing you Device and I九ve settings for your ”Image
Drives Assigrments’’
5.
 Part III: BBS Information - Enter the customized information asked for
pertaining to YOUR BBS.
6.
 At請s point, Image will create several鮒es needed for it’s own operation. When
finished, Image wi11 selfboot to血e ca11 waiting screen. You will noti∞ the System Info
CreateS 141 users. T血s is a glitch and can be fixed later after logging on in local mode.
Co調節箪uratio皿
l.
 At the System Idle screen, hit血e nunber l key to set血e time ifnot already set
by the CMD boot device. Image will perfom automaintenan∞ and retum to也e Idle
2.
 Press the f7 key to Iog on and select ’一I” to use血stant Logon mode.
3.
 Enter your password
4.
 Select your timezone (7=EST, 6=CST, 5≒MST, 4=PST)
5.
 Enterthe nunber oflines per scrpen (SuggeSt 23)
NOTE: Use血e f5, f7, and B keys to ralSe yOur time remaining o血erwise it’s likely you
Will rm out oftime before you finish items 7 through whatever and have to start over
after logging back in.
6.
 At the main prompt, enter ED and at the User Edit prompt enter l (not your
handle) then enter 23 and set your sysop pemlission flags as needed. (0’s for items 17 thru
20 mean unlimited). Exit血e editor by hi怖ng RETURN and answer Yes to save changes.
7.
 At血e main prompt, enter EP to Edit your Parameters.
Select Parameters
Set your Computer Type and any o血er Temlinal Parameters you want.
Set Cursor Menu Mode On
Hit RETURN to exit.
8.
 At the main prompt, enter IM - You wi11 be taken to the Image BBS
Configuration Editor
9.
 Enter E for Access Groups and set up at least血e Group 9 Flags. Enter RETURN
to exjt, SaVing changes. You w融be retuned to the Co皿figuration Editor.
10.
 Enter I forMsc. Features - Atminimun, yOu will need to setthe TimeZone and
the System ID. When五山shed, enter M to Quit血en N to quit again.
1 1.
 At血e main prompt, enter R and rm +.alpha宜nd from Device,Drive 5
Do Load, Clear, Make, Save, Quit in that order. This is to fix the index file for
l user iustead of 14l.
12・
 Use f7 to exit backto the Idle screenthen shut down and reboot Image.
13.
 After rebooting, log back on in local mode. Ifthe board asks you for your time
ZOne and lines per screen agam, enter them but when you get ready to Iog off; use the O
COmmend and answer Yes to the option to Update User File.
14.
 Enter IM to go to the Configuration Editor and finish configuring your board.
From here, yOu’re on your own. Explore and become fam土liar with the new features.
M山ch has changed since Image l.2 and the best way to leam is to experiment. You’11
Probably be confused and make mistakes along the way but the leaming experience is
necessary for a system血at has no operating instructions.
I will answer questions and provide tech support for this software as needed.
Contact X-TEC at node l ofthe NISSA Network.
