# Mario-Party-8-Tools
This tool allows you to read and edit the contents of Mario Party 8's message files (messdata_eng.bin) by turning them into .txt files, I might expand this so it can read more than the message files. More tools for MP8T coming soon...

# What does this tool do?
I already explained it to you, so I wont waste your time!

# Requirements
This tool runs on Python, you need Python 3.6 or higher, but this tool uses only Python's built-in libraries (for now...). And Dolphin to extract the .bin file from your Mario Party 8 ROM, to do this, right click on the game and then click Properties, then Filesystem and then go to the mess folder, right click on messdata_eng.bin and then click on extract to extract the file to the folder where you put MP8T.

# How do I use this?!
You download the .zip file, then extract the contents into a folder, you must have WinRAR or any extraction tool, it doesn't matter as long as it can extract something, after you've done that, open your CLI and point to the directory of your folder by typing this
`cd C:\Where you put the folder`
then you can start using it

## Commands
To view the commands for unpacking, run

`python unpack.py`

For packing command list, you'd run

`python pack.py`

But if you don't wanna go through that, I'll just explain them to you here
Packing and unpack with the MP8T's pack.py and unpack.py is simple, pack files by running

`python pack.py <messages.txt> [output.bin]`

Unpack files by running

`python unpack.py <messdata_eng.bin> [output.txt]`

If the start of the unpacked files looks like the following image, you have done it correctly

<img width="572" height="676" alt="outputshould" src="https://github.com/user-attachments/assets/2b7f4ff0-c48d-4f47-b926-39cdeae579aa" />

## How do I put my modded message files into the game?
In my opinon, your best bet is Riivolution, fortuantely Riivolution is built into Dolphin, Riivolution sits inside of the load folder in your user directory (C:\Users\myname\AppData\Roaming\Dolphin Emulator\Load\Riivolution)

In this repo, you might see a folder named riivolution, well thats where the .xml files for Riivolution go, these are required for the mod to properly trigger the mod, but dont worry! Everything in the riivolution folder is setup for you, to read instrcutions on where to place the riivolution folder, refer to the .txt file in the folder, inside of the Riivolution folder make a new folder called "mp8mods", this is where our mod will reside, the mod's contents must match the same as where the messdata_eng.bin orignally went in the filesystem, which means inside of mp8mods, create a new folder called "mess", then place the modified messdata_eng.bin, if you renamed your modified file, rename it back to messdata_eng.bin, everything must be correct spelling or it wont work! To run a test, right click on the game, select "Start With Riivolution Patches", set enable to "Enable Mario Party 8 Mods", and then click Start and it should work and display your modified text



# Images
If ya cant understand through text, understand it through images

<img width="977" height="510" alt="sample" src="https://github.com/user-attachments/assets/b907b7bd-d05b-4377-9bd2-7b806669f142" />

<img width="710" height="158" alt="packing" src="https://github.com/user-attachments/assets/538f21c5-f77a-40b6-9951-602302d22818" />

As you can see in the 1st image, this tool looks for offset tables, but since Hudson Soft's message files doesn't use offset tables, it instead starts looking for null-terminated strings, don't worry, it still works

# Got questions? Or issues?
Contact me exculsively by email: goodtest40@gmail.com
