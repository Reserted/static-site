Your image files live in THIS folder.

Currently used by the site (in the "Selected work" gallery):

  474595398_1577397846251879_3960138462551924965_n.jpg  -> 点 / What's the Point
  474738116_1578123386179325_903780763362886684_n.jpg  -> It Ain't Over Till...
  Group2_MachineLearnig.png                             -> From Chemistry to Quality
  Tite.png                                              -> Untitled editorial cover

Optional:
  portrait.jpg   -> if you add this, it shows in the About section.
                    If it's missing, a tidy ✶ placeholder shows instead.

Not used (left here, ignored by the site):
  meme.jpg

------------------------------------------------------------
Adding a NEW piece of work
------------------------------------------------------------
  1. Drop its image here, e.g.  new-poster.jpg
  2. Open index.html, find the "Selected work" section, and copy one
     <figure class="work"> ... </figure> block.
  3. In the copy, change:
       - both image paths:  data-full="images/new-poster.jpg"
                            src="images/new-poster.jpg"
       - the alt text, title, description, and tag.

Tips:
  - .jpg, .png, and .webp all work. (.webp is smallest / fastest.)
  - Try to keep files under ~800 KB so the page loads quickly.
  - You can rename files to something cleaner (e.g. whats-the-point.jpg) —
    just update the matching src/data-full paths in index.html.
