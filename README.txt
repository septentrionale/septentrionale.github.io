NATALIA'S MAP PORTFOLIO — HOW IT WORKS
=================================

Index.html contains the code that makes the website run. You can go in and change it to update the styling and arrangement. The current data comes from the following folders:

  about.txt    Your name, tagline, email, LinkedIn, CV link and bio. DO NOT change anything
	       before the colons, as this will mess up the html's ability to find the right
	       things to put in the right places.  One "key: value" per line. Leave a value 
	       blank to hide it.

  maps.csv     One row per map in the gallery. Open it in Excel, Numbers,
               Google Sheets or LibreOffice and save it back as CSV.
               Columns:
                 title        Map title
                 image        Path to the image, e.g. images/yerevan-heat.png
                 date         Any text, e.g. 2026 or March 2026
                 tools        e.g. QGIS, ArcGIS Pro
                 description  A sentence or two about the map
                 link         Optional web link (story map, write-up, PDF)
               Rows show in the order they appear in the file.
               Delete the two "Sample entry" rows once you've added your own.

  places.csv   Pins for the "Places" layer: name, lat, lon, note.
               Decimal degrees (WGS 84), e.g. 40.1913, 44.5153.

  images/      Put your exported maps here (PNG or JPG). Export from QGIS
               via Project > Import/Export > Export Map to Image, or from a
               Print Layout. Around 2000 px wide works well.

  data/        The Armenia province layer used by the atlas, also offered
               as downloads on the site. armenia_marzer.geojson opens
               straight in QGIS (drag it onto the map) or ArcGIS Pro.


PUTTING IT ONLINE (free, no code) — GitHub Pages
------------------------------------------------
1. Make a free account at github.com.
2. Click "+" (top right) > New repository. Name it  yourusername.github.io
   (using your actual username). Set it to Public. Create.
3. On the new repository page, click "uploading an existing file".
   Drag in EVERYTHING from this folder (index.html, about.txt, maps.csv,
   places.csv, and the images and data folders). Click "Commit changes".
4. Go to Settings > Pages. Under "Branch", choose "main" and "/ (root)",
   then Save. After a minute or two the site is live at
   https://yourusername.github.io

To add a map later: on the repository page, open the images folder >
Add file > Upload files, drop the PNG in. Then open maps.csv, click the
pencil icon, add a row, and commit. The site updates within a minute.

Note: double-clicking index.html on your own computer will show the page
but not the map or gallery — browsers block pages from reading local
files. View it through the GitHub Pages address instead.


FONTS, STYLING, ETC.
------------------------------------------------
Changing the font is pretty easy; go to fonts.google.com, pick whatever you like, and 
Just change the statement on Line 9 of Index.html where it says `family=Overpass` to 
Whatever you like, and on line 19, where you should change it where it says `font:16px/1.55 Overpass,system-ui,sans-serif`. 

On Line 19, if the name of the font you pick has spaces, put it in single quotes like, for 
Example, 'Source Sans 3'. On line 9, if it has spaces, use "+" for the spaces, but you don't need to put it in quotes. For example, `family=Source+Sans+3:wght@400;600;800`.

Line 16 defines the "color palette" of the website. You can find colors you like, add them as 
Hex codes, and it'll update through the whole thing.

Each entry is light-dark(LIGHT,DARK) – because the website has both light and dark mode. 
--bg: is the background color
--ink: is the main text color
--soft: is for the secondary text, like captions.
--around: The area around Armenia in the map
--sea: Lake seven
--line: Thin borders
--brown: Links and accents (yes, this is cyan, not brown, but it was easier to just leave the variable name "brown")
--pin: the place pins and the keyboard focus outline
--panel: The legend panel beside the map

MAP FILL COLORS are in lines 185-186. This is the JavaScript part of the whole things, not
CSS. They're both lists of colors, five each – lowest, low, medium, high, highest. Feel free
to add more. 

SEQ: Light to dark scale used for HDI, population, density and whatever else you choose to add
DIV: Is used for population density.

Other colors:
Line 50 – province borders
Line 51 – Lake Sevan
Line 53 – White ring around pins
Line 108 – Gallery background
Line 137 – Slightly darker background of the data section
Line 258 - Plain land color in the 'places' layer. Line 259 overrides it.  


WHERE THE DATA COMES FROM
-------------------------
Boundaries   Natural Earth 1:10m admin-1 states/provinces (public domain).
             Generalised — fine for display, not for precise measurement.
Population   Statistical Committee of Armenia, 2011 and 2022 censuses
             (permanent population). Area in km². Gegharkunik's area
             includes Lake Sevan (~1,278 km²), which lowers its density.
HDI          Global Data Lab, Subnational Human Development Index, 2023
             values (globaldatalab.org/shdi). Values were taken from a
             published table of that dataset, so check them against GDL's
             own download before citing them in your work.
