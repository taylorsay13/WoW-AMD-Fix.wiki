# World of Warcraft DX12 AMD Driver timeout/crash Fix (DXVK in World of Warcraft on Windows)

Hi. I'm Taylor. This is a guide on how to get World of Warcraft to not crash the graphics driver as an AMD 6000/7000 series user. The guide will seem bloated to an advanced user but I have tried to make it as simple and easy as possible for even the least tech savvy user. This should in theory work fine as well for nvidia users but I don't have an nvidia card and I have not made anyone else test it but you are free to try it. The steps to install the patch will be exactly the same no matter which GPU brand. 

## Follow the guide all the way through
If you come at me complaining about stuttering I will know you did not read it all. The last parts of this guide are very important for you to personally know.

To see in raid footage of the game running with this fix see this twitch [Clip](https://clips.twitch.tv/AltruisticLitigiousGrouseHoneyBadger-PqP4SQgJ-khv7o8f) of us killing larodar. FPS can be seen in bottom right. It is running under Windows 11 pro, AMD 7900xt under vulkan with DXVK, 13600ks, 32GB DDR4@3600 CL16 and it was of course being live streamed to twitch using OBS captured at 1440p and downscaled to 1080. Game graphics are at 5 on the slider. Also have three monitors. My setup in this clip has a lot of things going on that can impact performance of the game and you can see it still stays around 60-70 even during an intensive raid fight.

## Does this guide apply to me?
If you are here because your game just shows a white screen when you boot it. This guide will technically fix that but I would strongly suggest just waiting for around 5 minute with that white screen. This is a DX12 shader compilation thing and once the shaders have been compiled the game will run as normal. It was an issue introduced in the 10.2 PTR but was never fixed as far as I know its still a thing as of writing this guide. If you wait for the shaders to compile and you get crashes then come back to this guide and try it.

IF your game under DX12 will randomly crash during gameplay. Not so much in the open world but in mythic plus keys (Dawn of the Infinites is really bad for it with the sandy areas for some reason) or in raid the game will just stop, your screen may go white and sometimes discord will just close. If you look it up in the event viewer you will likely find that "amdwddmg" (the driver) crashed.

## Why not use DX11?
Most people here will already know this but DX11 runs like hot garbage. If you get 70 fps during a raid fight on DX12 you will get 35 or less under  DX11. It is unplayable in any content outside of questing. 

ALSO. Some people are saying on the WoW forums that their game still crashes under DX11 in the same way. I personally was not one of these people and while DX11 ran at less than half the performance, it was very stable. I would imagine this fix should still help you but I cannot confirm it.

## How/why does this work? What is happening?
Current WoW either runs under DX11 or DX12. By default those are your two options. Linux users cannot run either of those two options so they developed software called DXVK and VKD3D. DXVK is for DX11 and VKD3D is for DX12. Both are translation layers. Simply put, it translates the directx calls to vulkan which linux understands (very well). In a similar way to a japanese person being perfectly capable of doing something you are asking them but they dont understand because you are asking them in greek. It is able to do this with pretty much no hit to performance and when you do it under linux the FPS actually ends up being higher in a lot of cases (mine included when I was running it like that).

I had a small play with using VKD3D for this fix as under linux I had slightly higher performance with it and I did not have a shader precompilation phase but it just crashed on boot so I settled for DXVK. 

## Can this get me banned?
Linux users (myself included for a little while) have been playing with this solution for years. Blizzard even fixed an issue with battle.net specifically for linux users in 2023 so they are well aware people do it and while they don't officially support us in any way they have not shown any signs of hostility toward us.

As every guide ever has said. Your milage may vary and I am not responsible if you get banned, break your game, break your PC, crash your car, burn your hand on your oven etc. etc. 

## Classic??
I have not tried it. I don't see why it would not work though. Where you see "\_retail_" below just imagine it says "\_classic_era_"

***

# Guide:


## Step 1: Backup (Actually do it please..)

First of all exit battle.net completely as it can start autoupdating and breaking things when we start pasting files in. So either quit it using the system tray icon, taskmanager.exe or as I show in this screenshot below

![image](https://github.com/taylorsay13/WoW-AMD-Fix/assets/156912467/ce1b5ae6-aff8-4c35-98e8-1adac74bfd8d)


Find your World of Warcraft directory. By default it is located at "C:\Program Files (x86)\World of Warcraft". Copy it and paste it somewhere else. If you are super tight for space you can probably get away with just backing up the "\_retail_" folder which is located just inside "C:\Program Files (x86)\World of Warcraft".

No one I have helped with this has needed to restore from their backup but best be safe. This screenshot is all my backups.. There is no reason not to do it.
![image](https://github.com/taylorsay13/WoW-AMD-Fix/assets/156912467/f2d580f8-1e7a-45de-b325-55eb9407bfbc)


## Step 2: Downloading what we need


Linked here: [DXVK](https://github.com/doitsujin/dxvk/releases). Is the official repository for DXVK and is owned by [doitsujin](https://github.com/doitsujin)❤️. Open this page and click on the link as shown in the image (the version number will of course change over time)

 ![image](https://github.com/taylorsay13/WoW-AMD-Fix/assets/156912467/1ab457f5-835f-4e91-9d97-360eb8047518)

This will download a .tar.gz file containing the DXVK .dll files.


For this you may or may not need some kind of archive tool. If you do I recommend using 7zip as it is what I use. Linked here: [7zip](https://www.7-zip.org/)


## Step 3: Extracting

Try double clicking the "dxvk2.x.tar.gz" file. If it opens and just has a folder inside called "dxvk-2.x", skip to step 4. If it does not open then keep going.

Open the "dxvk-2.x.tar.gz" file with 7zip. You can either do that by right clicking and using the menu as I have shown in the screenshot and clicking "Open archive"
![image](https://github.com/taylorsay13/WoW-AMD-Fix/assets/156912467/9056a76b-dca3-474f-a321-2801d29c5839)

Or if that menu does not show on your system. Right click the file, open with, choose as app on your PC. Navigate to C:\Program Files\7-Zip and select "7zFM.exe" With it open in 7zip double click "dxvk-2.x.tar", single click the dxvk folder inside it and then press extract at the top of the program, select a location for it to go to by hitting the three dots button on the right and place it where you want it. Generally either downloads or on your desktop.



## Step 4: Copying

Open our newly extracted dxvk folder and inside it will be two folders: "x32" and "x64". Open "x64" and inside it will be 4 .dll files.

Select the two files in the image below either by dragging to select them both or holding Ctrl and clicking each of them.
![image](https://github.com/taylorsay13/WoW-AMD-Fix/assets/156912467/33259564-351d-42a4-ae10-8caa71f81e97)

Copy these two files with Ctrl+C or by right clicking them and hitting copy. 


Now navigate back to your main "World of Warcraft" folder, NOT the backup. Again by default on most systems this is at "C:\Program Files (x86)\World of Warcraft"

Open the retail folder seen in the image 

![image](https://github.com/taylorsay13/WoW-AMD-Fix/assets/156912467/80f1d0c5-a2f9-4cc0-8d46-2aab59a71922)

This is the folder for retail World of Warcraft. Paste the files we copied earlier into this folder either with Ctrl+V or right clicking inside the folder and clicking paste

If a window pops up asking you if you want to replace files. Just say yes. 

Your .dll files in that folder should now resemble this screenshot

![image](https://github.com/taylorsay13/WoW-AMD-Fix/assets/156912467/e1931629-f63e-4611-8f64-7305f8a369df)

I have a lot more in my folder because of logs and caches but the .dll files should be the same. 

You can choose to delete "d3d12.dll" This will completely remove World of Warcraft's ability to run DX12. We will not be using it regardless. I originally deleted it with no issues but an update brought it back (I will speak more on updates later). It's entirely up to you and it likely wont change anything if you delete it or not.

## Step 5: Battle.net 

This is the last step in terms of configuration. 

Open the battle.net/blizzard app. Click the cog next to the play button and hit "game settings" as shown below

![image](https://github.com/taylorsay13/WoW-AMD-Fix/assets/156912467/51cf9292-0f72-46ce-af5c-9699bd8ead1b)

Now you want to tick "Additional command line arguments" and enter "-d3d11" without the quotes as seen in the image

![image](https://github.com/taylorsay13/WoW-AMD-Fix/assets/156912467/9c8aa607-1bfc-4119-a2f1-94b0df020e7f)

Now click the blue "Done" button and that is actually it (Sort of).

You can now boot up the game. It should boot instantly and show no signs that anything has really changed. If you have MSI afterburner/RTSS installed and know how to show the in game overlay for performance metrics. You can check that it is running in vulkan by showing "framerate" in OSD and it will show it's running vulkan as it does in this screenshot below. (login screen is capped at 60)

![image](https://github.com/taylorsay13/WoW-AMD-Fix/assets/156912467/99af1e44-5ebb-4984-8bab-04e97b6a9317)

## The game should now run even worse than before. It should be horrifically bad.. This is good.

If you log in and the game feels smoother frame rate wise and with moving the camera around but you are experiencing horrific and unplayable stuttering. This is excellent and it means the patch worked and you are now running on vulkan.

# wtf? Why is it stuttering??? There is a reason. and it goes away very quickly.

This stuttering is actually just your GPU compiling all the shaders. Games like Call of Duty do this before you even open the game but since this is a hacky little fix you must do it in real time while you play. 

My biggest tip for this is just to Queue for LFR and suffer for 10 minutes. I queued for the last two bosses of Amirdrassil and by the time fyrakk was dead the stuttering had completely stopped. If you are on classic or cannot access LFR just try and play the game. The stuttering will go and you will be left with a smooth game that no longer crashes.

Performance wise I actually get the same frame rates I had with DX12 so I am very happy

## What happens when the game updates?
I waited until 10.2.5 launch date to write this guide.

Nothing. Nothing happened. I assume because the file is just called the same as it would be normally. All the update did was bring back the dll file for DX12 as I mentioned earlier.

If for whatever reason a future update does break your set up maybe do a scan and repair on your game and run through this guide again OR restore your game to the one we backed up, update that and then run through this guide again. 


