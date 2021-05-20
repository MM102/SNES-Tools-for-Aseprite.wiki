Heres a basic run down of the Script's features.

Bit depth
---------

This allows you to switch from 4BPP to 2BPP modes on your current GFX file.
Its also used when importing or creating new GFX files.

Import .bin
-----------

Lets you import a GFX file into Aseprite using the current bit depth.
You also get the option to import as a new sprite or overwrite the existing one.

Export .bin
-----------

Lets you export a GFX file you've been working on to a .bin file.
You also get to choose its file size, be default its set to 'Auto'.

'Auto' will select the smallest filesize from the list based on
the document resolution and bit depth.

'Document Size' will export to the smallest size possible for your document
resolution. This allows you to make GFX files of arbitary size such as 3.00kb.

The other options will export to the size they list.
A discription for when the different sizes are use is in parentheses.

Quick Export .bin
-----------------

Quick Export exports a .bin file to the location the Aseprite document is saved
using the same name as the document.

The export resolution in this case will alway be selected automatically.

This is best for exporting quick changes to a .bin file for testing.

Palette Tools
-------------

Import Palette lets you import a .pal file from lunar magic into Aseprite.

Export Palette lets you export a .pal file from your Aseprite palette.
If your palette is bigger than 256 entries, it will only export the first 256.
If your palette is smaller than 256, the rest of the .pal file with black.

Shifting the palette up and down will change what palette row the file uses.
You can also set the palette to a specific number.

You can select different areas and change their palette independantly.
Changing the palette doesn't affect export. (palette is reduced during export)

Create blank GFX Template
-------------------------

This will set up new document automatically for making GFX files.
The size of the document is based on the current bit depth and GFX size chosen.