# Launch checklist

## Check before showing the page

**Words**
- The first screen says what it is, for whom, and what to do next.
- Every fact came from the person. Everything else is a visible `[placeholder]`.
- No filler text, and no sentence that would fit any other business.
- Names, prices, dates and phone numbers match what they gave, digit by digit.

**Phone**
- No sideways scrolling at 360 px wide. Long words, emails and tables wrap or scroll inside their own box.
- Every section keeps the same side margin, and no text touches the edge of the screen.
- Text at least 16 px, buttons and links at least 44 px high, with space between them.
- The menu opens, closes and works with the keyboard.
- Phone numbers use `tel:` and emails use `mailto:`.

**Reading for everyone**
- Text contrast of at least 4.5 to 1, including text over photos and on buttons.
- One `h1`, no skipped heading levels, `alt` text on every picture that means something, and `alt=""` on decoration.
- Every form field has a visible label.
- Focus outline visible. Motion switched off under `prefers-reduced-motion`.

**Search and sharing**
- `title` of about 60 characters or less with the name and what it does.
- Meta description of one useful sentence.
- `og:title` and `og:description` filled in, and `og:image` only if there is a real picture.
- A tab icon inside the file (an inline SVG of their logo or initial), so the browser tab doesn't show a blank page.
- Correct `lang`, and `dir="rtl"` for right-to-left languages.
- For a place people visit: name, address, phone and hours as plain text, and as `LocalBusiness` data only with facts they gave.

**The file**
- Opens with a double-click, with no errors in the console.
- Every link goes somewhere. In-page links land on the right section.
- Nothing loads from outside unless they asked for it.

## Put it online

Ask what they already have, then give only the steps that fit.

**They pay for hosting already**
1. Rename the file to `index.html`.
2. Open the hosting company's control panel, then its file manager.
3. Upload it into the site's main folder, often called `public_html` or `www`. Keep a copy of any file it would replace.
4. Open the address on a phone and check it.

**They have no hosting**
1. Any host that accepts plain files will do, and several have a free plan. Look up two or three that are current, and compare free limits and what their own domain costs to connect.
2. Create the account themselves, then upload the file as `index.html`.
3. To use their own domain, add the records the host shows them at the company where they bought the domain. It can take from a few minutes to a day or two.
4. Make sure the address starts with `https`.

**Their site runs on a website system**
1. Keep the page as the design and the text, and rebuild it with that system's blocks, or paste it into a custom HTML block if their plan has one.
2. Test on a draft page before replacing the live one.

**After it's live**
- Try the main action once for real: call the number, send the form, follow the booking link.
- Look at it on one phone that isn't theirs.
- Keep the file. It's the master copy for later changes.
