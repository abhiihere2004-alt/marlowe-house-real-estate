MARLOWE HOUSE — REAL ESTATE WEBSITE TEMPLATE
Buyer guide: how to make this site your own
============================================


WHAT YOU HAVE
-------------
This is a single-page, static website. There is no build step, no database
and no server code to install.

  index.html   The whole page: text, styling and all interactive features.
  README.txt   This guide. A second copy sits in assets/ — if you edit
               one, copy it over the other so they stay in sync.
  assets/      Every photo and video the page uses, this guide, and the
               favicon files (the little icon in the browser tab).

Open index.html in a browser to preview it. To edit, open index.html in any
text editor (VS Code, Notepad, TextEdit in plain-text mode, etc.). Keep a
backup copy before you start, and after each change refresh the browser to
check your work.

IMPORTANT — PLACEHOLDERS: The agency name (Marlowe House), the agent
(Elena Marlowe), all six homes, their prices, the phone number, the email
address, the office address, the testimonials, the stats and the license
number in the footer ("CA DRE #00000000") are sample content. Replace them
with your own real details before you publish. The photos and videos are
Pexels-licensed stock, so they may stay, but see "Photos and videos" below
if you swap in your own.


1. PUTTING THE SITE LIVE
------------------------
Upload index.html AND the whole assets/ folder, keeping them side by side
exactly as they are, to any static host — for example Netlify, Vercel,
Cloudflare Pages, GitHub Pages, or the public folder of ordinary web
hosting. That is all: no settings, no build command.

Two features need the live site rather than a file on your computer:
voice search needs an https:// address (browsers only allow microphone
access on secure pages), and the email option opens Gmail in a new tab.


2. AGENCY NAME, PHONE, EMAIL AND OFFICE ADDRESS
-----------------------------------------------
Everything lives in index.html. The fastest way is your editor's
Find & Replace (usually Ctrl+H / Cmd+H). Replace every occurrence:

  Agency name   Search for:  Marlowe House
                This covers the browser-tab title, the page description,
                the social-sharing tags (see section 8), the top bar,
                the About text and the footer. The top bar and footer
                split the name into two parts in the code —
                Marlowe <span>House</span> — so also search for "Marlowe"
                on its own and check those two spots. Do the same for
                the agent's name: search "Elena" (About section,
                signature, photo caption, hero note, one listing tag,
                and the greeting inside the tour-request message).

  Phone         The sample number is +1 (310) 555-0147. It appears in
                display forms (what visitors see) and a link form
                (what the phone dials), and you must replace all of
                them. Run Find & Replace three times, in this order:
                  1.  +1 (310) 555-0147   (contact section)
                  2.  (310) 555-0147      (top-bar call button)
                  3.  +13105550147        (inside tel: and sms: links;
                      your number with country code first, no spaces,
                      brackets or dashes)
                That updates the top-bar call button, the contact
                section, and the tour form's "Call us" and "Text us"
                buttons all at once.

  Email         Search for:  hello@marlowehouse.com
                It appears twice: the contact section link, and inside
                the tour form's "Send by Email" link near the end of
                the file (in the line that starts with
                $("#sendEmail").href= ). Replace both.

  Office        Search for:  9465 Wilshire Blvd
                Replace the visible address, then update the Google
                Maps link on the same line: the part after query=
                should be your address with + signs instead of spaces,
                e.g. query=123+Main+St+Your+Town.


3. THE SIX LISTINGS
-------------------
All six homes live in one list near the end of index.html. Search for:

  var HOMES=[

Each home is one block that looks like this (shortened):

  {id:1, name:"The Linden House", area:"Beverly Hills", price:8900000,
   beds:5, baths:6, sqft:6420, pool:true, img:"assets/home1.jpg",
   tag:"Elena's pick",
   gallery:["assets/home1.jpg","assets/living1.jpg",
            "assets/kitchen3.jpg","assets/bed1.jpg"],
   story:"The owners raised three kids here...",
   features:["West-facing glass walls","Pool & spa","Guest house"]},

Field by field:
  id        A unique number per home. Keep 1-6 as they are.
  name      The home's name, shown on its card and detail view.
  area      Neighborhood. Shown on the card; also used by search.
  price     Whole dollars, numbers only — 8900000, not "$8,900,000".
  beds      Number of bedrooms.
  baths     Number of bathrooms.
  sqft      Interior size in square feet, numbers only.
  pool      true or false (no quotes). Controls the "Pool" label and
            pool searches.
  img       The card photo: a file in assets/, e.g. "assets/home1.jpg".
  alt       Optional description of the card photo for screen readers
            and search engines. Without it, "Name in Area" is used.
  tag       The small label on the card photo, e.g. "New listing".
  gallery   Four photos for the detail view, in order. The first one is
            the large photo; all four appear as thumbnails.
  story     The write-up shown on the card (first lines) and in full in
            the detail view.
  features  The "Good to know" bullet list in the detail view. Add or
            remove quoted items, separated by commas.

Editing rules: keep the quotes around text, keep the commas between
fields, and don't delete any { } or [ ] brackets. Apostrophes are fine
inside the double quotes ("Elena's pick"); avoid double-quote characters
inside a story.

You do not need to edit anything else for the listings: the cards, the
detail view with its gallery and mortgage calculator, and the tour
form's home dropdown are all built automatically from this list.

Keeping six homes is easiest. If you add or remove homes, also update
the wording that says "six" (hero text, "Six homes, six stories", the
About section and stats) and the two count lines in the code — search
for "All six homes" and "of 6 homes".

Two related spots to know about:
  - If you rename neighborhoods, update the voice-search area list too
    (search for "beverly hills" in the code) plus the three
    neighborhood cards and the line under the hero headline.
  - The hero price filter offers Under $5M / Under $8M / $8M and up.
    To change those bands, edit the <option> values in the hero search
    form (search for id="price") and the matching numbers just below
    the search-form code (search for 8000001).


4. PHOTOS
---------
The simple way: replace a photo file in assets/ with your own photo
using the SAME filename. Nothing in index.html needs to change. Use JPG
files, landscape orientation for most, and compress them first (a free
tool like tinypng.com) so the page stays fast.

What each photo is:
  hero.jpg               Hero background photo. Also the video poster
                         and the social-sharing image (section 8).
                         Use a large landscape photo, about 1600px wide.
  home1.jpg, home3.jpg,  Listing card photos (also first in their
  home4.jpg, home5.jpg,  galleries). home4.jpg is The Adobe Cottage:
  modern1.jpg            warm adobe walls, terracotta roof.
                         modern1.jpg is The Glass Terrace.
  home2-card.jpg         Casa Palmera card photo: the house behind its
                         pool, framed by palm trees.
  home2.jpg              Casa Palmera pool photo, first in its gallery.
  living1.jpg -          Living rooms: listing galleries, and three of
  living4.jpg            them are the sunlight simulator rooms
                         (living1, living3, living4).
  kitchen1.jpg -         Kitchens, bedrooms, bathroom and pool:
  kitchen3.jpg,          used in the listing galleries.
  bed1.jpg, bed2.jpg,
  bath1.jpg, pool1.jpg
  area-beverly.jpg,      The three neighborhood cards.
  area-hills.jpg,
  area-santamonica.jpg
  agent.jpg              The agent portrait in the About section.
                         Portrait orientation works best.
  day-coffee.jpg,        The five "Day in This Home" stage photos:
  day-work.jpg,          morning coffee, work, pool, dinner, night.
  day-pool.jpg,          They sit behind the day reel and are listed
  day-dinner.jpg,        in the code (search for var DAY=).
  day-night.jpg

Card photos display at a 4:3 ratio and gallery photos are cropped to
fill their frame, so keep the subject near the center.

If you would rather use your own filenames, update every reference:
listing photos in the HOMES list (img and gallery), hero/neighborhood/
agent photos in the page text (search for the filename), sunlight room
photos on the three room buttons (search for data-img), and day photos
in the DAY list. Also update the alt="..." descriptions to match the
new photos — they are what screen readers and search engines read.

License note: the supplied photos and videos are Pexels-licensed stock
(free for commercial use). If you replace them, use photos and videos
you own or have a license for.


5. THE THREE REELS (VIDEOS)
---------------------------
There are three reels, each with a smaller mobile version so phones
don't download the big file. Replace any of them with your own MP4
(H.264) using the SAME filename, muted, looping cleanly, and compressed
as small as you can without it looking soft:

  Hero reel        assets/hero-reel.mp4
                   assets/hero-reel-mobile.mp4   (smaller, for phones)
                   Plays behind the headline; hero.jpg is its poster.
                   The page picks the mobile file by screen width
                   before downloading, so phones never fetch the
                   larger desktop file.

  Sunlight reels   assets/sun-reel-linden.mp4   (+ -mobile version)
                   assets/sun-reel-palmera.mp4  (+ -mobile version)
                   assets/sun-reel-terrace.mp4  (+ -mobile version)
                   One per room in the sunlight simulator. The time
                   slider maps across the whole reel: the start of
                   your video is 6 AM and the end is 8 PM, so a
                   morning-to-evening timelapse works best. The room
                   buttons in the code point at these files (search
                   for data-video).

  Day reel         assets/day-reel.mp4
                   assets/day-reel-mobile.mp4   (smaller, for phones)
                   The five day stages each hold for 3.5 seconds, so
                   the supplied reel is about 17.5 seconds. If your
                   reel uses a different pace, change DAY_SEG in the
                   code (search for DAY_SEG=3.5) to the seconds per
                   stage so the timeline captions stay in sync.

All reels autoplay muted when they scroll into view, pause when they
leave, and have a pause/play button. Visitors who prefer reduced
motion are not auto-played the sunlight and day reels.


6. HOW THE FEATURES WORK (AND WHERE THEIR DATA LIVES)
-----------------------------------------------------
Everything runs in the visitor's browser from data inside index.html.
Nothing is sent to or stored on a server.

Search (hero bar)
  Filters the HOMES list by keyword, minimum bedrooms and price band.
  Every keyword must appear in the home's name, area, story or features
  (the word "pool" matches homes with pool:true). The active filters
  are shown as chips above the results, with a "Clear all" button;
  "Show all homes" also resets.

Voice search ("Tell us the home in your head", plus the hero mic)
  Uses the browser's built-in speech recognition (best in Chrome and
  Edge; the visitor must allow microphone access, on an https page).
  Where it isn't supported, typing in the box does the same job.
  It understands phrases like "3 bedroom home with a pool",
  "5 bedrooms in Beverly Hills" and "home under 5 million": bedrooms,
  bathrooms, pool, under/over a price, the neighborhood names listed
  in the code (search for "beverly hills"), and the keywords "garden"
  and "view". It then filters the HOMES list exactly like the search
  bar. The example phrases under the box are plain buttons in the page
  text (search for data-say) — edit them freely.

Sunlight simulator ("See the light before you sign")
  Three living rooms, each with its own reel (section 5). The reel
  autoplays when scrolled into view; the clock, caption and slider
  follow it. Dragging the slider scrubs the reel to that hour
  (6 AM - 8 PM) and playback resumes a few seconds later. The captions
  for each part of the day live in the SUN list in the code (search
  for var SUN=). If a reel file is missing, the room photo is shown
  with a light effect instead, so the section never looks broken.

Day in This Home ("One Tuesday at the Linden House")
  A reel of five stages — morning coffee, work, pool, dinner, night —
  with a clickable timeline. Clicking a stage jumps the reel there,
  holds a moment, then carries on. Stage times, labels, photos and
  captions live in the DAY list (search for var DAY=). If you rename
  the home, update the heading and the photo alt text too.

Room planner ("Will your sofa fit?")
  A 16 x 12 ft room drawn to scale. Visitors add furniture pieces,
  drag them (mouse or finger), and rotate (45 degrees at a time) or
  remove the selected piece. Piece names and sizes live in the PIECES
  list (search for var PIECES=); sizes are percentages of the room, so
  a 7 ft sofa in a 16 ft room is about 44% wide. The starting layout
  is set in the starterRoom code just below it. Layouts are not saved.

Mortgage calculator (inside each home's detail view)
  Sliders for price (starts at the listing price), down payment
  (starts at 20%), interest rate (starts at 6.5%) and loan term
  (starts at 30 years). It shows the monthly principal-and-interest
  payment only — the note under it says taxes and insurance are extra.
  The slider ranges and starting values are in the detail-view code
  (search for cPrice), and the math is in the calc function right
  below it (search for function calc).


7. THE BOOK-A-TOUR FORM
-----------------------
There is no form server and nothing is stored. When a visitor fills in
the form and presses "Request this tour", three buttons appear with
their details already filled in:

  Send by Email  Opens Gmail's compose window in a new tab, addressed
                 to your email, with the subject and message written
                 for them. They press Send in Gmail.
  Call us        Dials your phone number (tel: link).
  Text us        Opens their messaging app with the request typed as
                 a text to your number (sms: link). They press Send.

So the message reaches you only when the visitor sends it from their
own email or phone — which also means you can simply reply to them.
To point the form at yourself, replace the sample email and phone
number as described in section 2; the form uses those same values.
The home dropdown fills itself from the HOMES list. The greeting in
the pre-written message says "Hi Elena," — search for that text near
the end of the file and change the name.


8. FAVICON AND SOCIAL SHARING
-----------------------------
The browser-tab icon is assets/favicon.svg, with two PNG fallbacks
for browsers and phones that ignore SVG icons: assets/favicon.png
(64 x 64) and assets/apple-touch-icon.png (180 x 180, the icon iPhones
use for home-screen bookmarks). All three are linked near the top of
index.html. To use your own, replace all three files keeping the same
names and sizes, or edit the SVG's colors/shapes in a text editor and
export fresh PNGs from it at those sizes.

When someone shares your link, the preview title, description and
photo come from the Open Graph and Twitter tags near the top of
index.html (search for og:title). They currently point at the hero
photo with a relative path, assets/hero.jpg, so they work wherever
the site is hosted. AFTER you put the site live, change og:image and
twitter:image to the full address of the photo, for example:

  https://www.yourdomain.com/assets/hero.jpg

Some platforms only show the preview photo with a full address like
that. If you rename the agency, update og:title, og:description,
twitter:title and twitter:description to match (the Find & Replace in
section 2 covers the name). Sharing previews are cached by each
platform, so a changed preview may take a while to appear.


9. BEFORE YOU PUBLISH — CHECKLIST
---------------------------------
  [ ] Agency name, agent name, phone, email and office replaced
      everywhere (section 2), including the footer license number.
  [ ] All six listings are your real homes with real prices (section 3).
  [ ] Photos and reels are yours or licensed (sections 4 and 5).
  [ ] Testimonials, stats, neighborhood text and About text are true
      for your business.
  [ ] og:image and twitter:image use your full live address (section 8).
  [ ] You have sent yourself a test tour request by email and by text.
  [ ] You have opened the live site on a phone and scrolled through
      every section: search, voice, sunlight, day, planner, a listing
      detail with the calculator, and the tour form.
