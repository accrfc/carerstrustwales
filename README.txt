A DAY IN ALEX'S LIFE
Interactive Educational Game — Young Carers in Wales
Produced by Carers Trust and ProMo Cymru
================================================================================

WHAT THIS IS
------------
"A Day in Alex's Life" is a browser-based interactive game that helps
professionals, employers, teachers, healthcare workers and members of the
public understand the everyday experiences of young carers in Wales.

Players follow Alex, a 16-year-old from Cardiff, through a single day — from
collecting a prescription before school to navigating friendships in the evening.
The game includes five chapters, covering a pharmacy visit, a school day, a work
shift, a budgeting challenge and social plans.

Playing time: approximately 15–25 minutes.


WHAT EACH FILE IS FOR
---------------------
index.html   — The complete game. This is the only file you need.
README.txt   — This guide (the file you are reading now).

The game contains all HTML, CSS and JavaScript in a single file. It does not
need a server, a database, an internet connection (except for external links),
or any other software to work.


HOW TO TEST THE GAME LOCALLY
-----------------------------
1. Find the file "index.html" on your computer.
2. Double-click it, or right-click and choose "Open with" → your web browser.
3. The game will load and you can play it immediately.

Recommended browsers: Chrome, Firefox, Edge, Safari (all modern versions).
The game does not work in Internet Explorer.

If the game does not load, try right-clicking the file and selecting
"Open with" → Google Chrome (or another browser).


HOW TO EDIT CHAPTER TEXT AND DIALOGUE
--------------------------------------
All text content is stored in one place near the top of index.html, inside
a section clearly labelled:

    /* CONFIGURATION — Edit this section to update content */

This section contains a large object called CONFIG. Inside it, you will find:

- ch1 (Chapter 1 — Pharmacy): all dialogue, choices and outcomes
- ch2 (Chapter 2 — School): task labels, teacher dialogue, educational notes
- ch3 (Chapter 3 — Work): manager dialogue and consequences
- ch4 (Chapter 4 — Money): budget items, costs and tooltips
- ch5 (Chapter 5 — Social Life): Jamie's messages and Alex's reply options

To edit a piece of dialogue, find the relevant text between quotation marks
and change it. Be careful to keep the quotation marks and commas in place.

Example: To change what the pharmacy assistant says, find:
    npc: "Can I help you?",
and change the text between the quotes.

If you are unsure whether your edit is correct, test it in the browser
straight away. If the game stops working, undo your last change.


HOW TO EDIT EDUCATIONAL INFORMATION AND REFLECTION QUESTIONS
--------------------------------------------------------------
Each chapter has three fields you can update in the CONFIG section:

    edu:        The "What's happening here" explanation shown after each chapter.
    reflection: The question shown to players to reflect on.
    cta:        The call-to-action text linking to Carers Trust resources.

Find these for each chapter (ch1, ch2, ch3, ch4, ch5) and edit the text
between the quote marks.

The reflection questions and educational notes for the closing screen are stored
under CONFIG.content.en.audiences (for the audience-specific reflections) and
the closing screen text is built directly into the HTML further down the file —
search for "screen-closing" to find it.


HOW TO CHANGE RESOURCE LINKS
------------------------------
All external links are stored in CONFIG.resources near the top of the file:

    resources: {
        carerstrust: "https://carers.org [VERIFY URL]",
        youngCarersWales: "https://... [VERIFY URL]",
        youngCarerCard: "https://... [VERIFY URL]",
        employerSupport: "https://... [VERIFY URL]",
        financialSupport: "https://... [VERIFY URL]",
        awareness: "https://... [VERIFY URL]"
    }

Replace each [VERIFY URL] placeholder with the correct, verified Carers Trust
web address. Do not publish the game with placeholder URLs still in place.

IMPORTANT: Do not add, invent or guess resource links. Only use verified URLs
provided by Carers Trust. These links open in a new tab when players click them.


HOW TO CHANGE ALEX'S CHARACTER DETAILS
----------------------------------------
Alex's details are stored in CONFIG.character:

    character: {
        name: "Alex",
        age: 16,
        location: "Cardiff",
        caresFor: "their mum, who has a chronic health condition",
        interests: "music (huge Manic Street Preachers fan), Cardiff City FC, art and design",
        ambition: "to study at art college",
        savingFor: "a ticket to see the Manics at the Principality Stadium",
        friends: { jamie: "Jamie", priya: "Priya" }
    }

These details are referenced in some parts of the game text. If you change
them here, you may also need to update the references in the chapter dialogue
and the intro screen (search for "screen-intro" in the file).

If Carers Trust or young carers involved in reviewing the game suggest changes
to Alex's background or interests, update both CONFIG.character and any
relevant dialogue in the chapter sections.


HOW TO UPDATE WELSH CONTENT
-----------------------------
Welsh language content is stored separately in CONFIG.content.cy (alongside
the English content in CONFIG.content.en).

Currently, all Welsh fields are marked with:
    [CYMRAEG: ... awaiting translation]

To add Welsh translations:
1. Work through each field in CONFIG.content.cy
2. Replace the [CYMRAEG: ...] placeholder with the approved Welsh text
3. Test the Welsh version by clicking the "Cymraeg" button in the game

IMPORTANT: Do not use machine translation (e.g. Google Translate) for Welsh
content. Welsh should be translated by an approved professional Welsh language
translator and reviewed before publication.

The game is fully functional in English while Welsh translations are pending.
Welsh users will see placeholder text — this is intentional and prevents
unapproved translations from appearing.


HOW TO HOST THE GAME
---------------------
To put the game on a website, you only need to upload index.html to your
web server or hosting service.

Option 1 — Upload to your existing web server:
  Upload index.html to the folder where your website files are stored.
  It will then be accessible at a URL like:
  https://www.yourwebsite.org/alex-game/index.html

Option 2 — Use a simple hosting service (e.g. Netlify, GitHub Pages):
  Drag and drop the index.html file into the hosting service's upload area.
  The service will give you a URL you can share.

The game does not require a database, server-side code, or any other files.


HOW TO EMBED IN WORDPRESS
--------------------------
To embed the game in a WordPress page, use an iframe.

1. Upload index.html to your server (see above).
2. Note the full URL of the file, e.g.:
   https://www.yourwebsite.org/games/index.html

3. In WordPress, edit the page where you want the game to appear.
4. Add an HTML block (or Custom HTML block) and paste this code:

   <iframe
     src="https://www.yourwebsite.org/games/index.html"
     width="100%"
     height="850"
     style="border: none; display: block; max-width: 760px; margin: 0 auto;"
     title="A Day in Alex's Life — Interactive Young Carers Game"
     allowfullscreen>
   </iframe>

5. Replace the src URL with the actual URL of your uploaded index.html file.
6. Adjust the height value if the game appears cut off. Try 850 to 1000px.

NOTE: Player progress (saved via browser storage) may not persist inside
iframes on some browsers due to cross-origin restrictions. The game still
works fully — players just cannot resume from where they left off if they
close the page. This is a standard browser limitation, not a bug.


HOW TO REPLACE AN EXISTING VERSION
------------------------------------
To update the game with a new version:

1. Make a backup copy of the existing index.html file first.
2. Upload the new index.html file to exactly the same location.
3. If users are still seeing the old version, ask them to clear their browser
   cache: Ctrl+Shift+R (Windows/Linux) or Cmd+Shift+R (Mac).

If the game is embedded in WordPress, the iframe will automatically show
the new version once the file is replaced on the server.


TROUBLESHOOTING
----------------

The game won't load:
  - Make sure you are opening index.html in a modern web browser.
  - Try a different browser (Chrome usually works best for local testing).
  - Check that the file name has not been accidentally changed.

The iframe appears too small or cut off:
  - Increase the height value in the iframe embed code (try 900 or 1000).
  - On mobile phones, the game is designed to work in a single column.
    If it looks cramped, check that the page width is at least 320px.

The game is not displaying Welsh text:
  - Check that CONFIG.content.cy has been updated with approved Welsh text.
  - Welsh placeholders (marked [CYMRAEG: ...]) are intentional until
    translations are added.

Text is very small on mobile:
  - Players can enable "Larger text" in the game's pause menu.
  - If the page is zoomed out in WordPress, check the page width settings.

The save/resume feature is not working:
  - This is a known limitation of iframe embedding on some browsers.
  - The game is fully playable without saving — players start fresh each time.

Links to Carers Trust are not working:
  - Check that the resource URLs in CONFIG.resources have been updated.
  - Look for entries still showing [VERIFY URL] and replace them.

Nothing happens when clicking buttons:
  - This may indicate a JavaScript error. Open browser developer tools
    (F12) and check the Console tab for red error messages.
  - If the CONFIG section has been edited and something has gone wrong
    (e.g. a missing comma or quote mark), the game may stop working.
    Restore from your backup and try again carefully.

Browser caching (old version showing after update):
  - Ask users to press Ctrl+Shift+R (or Cmd+Shift+R on Mac) to force-refresh.


CONTENT AND EDITORIAL NOTES
-----------------------------
- Alex's story is fictional and does not represent every young carer's experience.
- Do not add statistics, benefit rates, legal entitlements or eligibility rules
  without verification from Carers Trust. Fields requiring verification are
  marked [NOTE: Verify with Carers Trust] in the CONFIG section.
- Carers Trust retains editorial control over all factual and educational content.
- The game contains no personal data collection, tracking or analytics.
- It is designed to work offline except for the external resource links.


SAMPLE IFRAME EMBED CODE (copy and paste)
------------------------------------------

<iframe
  src="https://YOUR-WEBSITE-URL/index.html"
  width="100%"
  height="850"
  style="border: none; display: block; max-width: 760px; margin: 0 auto;"
  title="A Day in Alex's Life — Interactive Young Carers Game"
  allowfullscreen>
</iframe>

Replace "https://YOUR-WEBSITE-URL/index.html" with the actual URL of your
uploaded file.


================================================================================
Produced by Carers Trust and ProMo Cymru.
For technical queries, contact ProMo Cymru.
For editorial and content queries, contact Carers Trust.
================================================================================
