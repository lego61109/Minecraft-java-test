Eaglercraft split into two pieces for GitHub + jsDelivr
=======================================================

part1.bin + part2.bin  = eaglercraft-smaller.html cut in half (11.3 MB each,
                         under jsDelivr's 20 MB per-file limit)
loader.html            = small page that downloads both pieces, joins them
                         and starts the game

Setup
-----
1. Make a PUBLIC GitHub repo (jsDelivr can't read private repos).
2. Upload part1.bin and part2.bin to it.
3. Optional but recommended: create a release/tag, e.g. v1. jsDelivr caches
   branch links (@main) for up to 12 hours; tag links (@v1) are fixed.
4. Open loader.html in a text editor and set BASE, keeping the slash at the end:
       var BASE = "https://cdn.jsdelivr.net/gh/YOUR-NAME/YOUR-REPO@v1/";
5. Open loader.html. It does NOT work when opened from jsDelivr itself,
   because jsDelivr serves .html files as plain text. Open it from your
   computer or from any site that serves HTML normally.

Notes
-----
- Keep the line <meta charset="windows-1252"> in loader.html. The game
  checks it and won't start without it.
- If you change the game, re-split it. The two pieces must be the exact
  halves of the same file.
