---
name: build-website
description: Build a complete, good-looking website with real text and a phone-friendly layout, as a file the person owns. Use when someone wants to create, make, design or redesign a website, homepage, portfolio, or a site for a business, restaurant, event, club or shop window, even from one line. For a single page built around one action, such as sign-ups for a launch, use build-landing-page. To check or fix a page that already exists, use improve-website.
---

# Build a website

Hand over a finished first version in this conversation, not a plan for one. The person should be able to open it, recognize their business in it and put it online.

## 1. Get the brief

Use everything they already gave: text, links, files, photos, colors. Then ask up to three short questions, all together, only for what you can't sensibly assume:

1. Who is it for, and what should a visitor do there: call, book, visit, buy, write?
2. Which facts must be on it: name, services, prices, hours, place, contact?
3. Is there a style they like or want to avoid?

If they gave enough, or said "just make it", skip the questions, say what you assumed in one line, and build.

## 2. Choose the pages and the look

In three or four lines, tell them the goal, the sections in order, the tone and the design direction. Then go on without waiting, unless they asked to approve it first.

- Start with one page in clear sections. Use several pages only when there is enough real content for each.
- Pick the sections with `references/page-recipes.md`. Each section answers a question a visitor really has. Drop the ones there is no content for.
- Pick one design direction from `references/design-directions.md` that suits the business. Bend it to their own colors and photos when they have them.

## 3. Write the words before the code

- The headline says what this is and for whom, so a visitor gets it in five seconds.
- Write complete, specific text for every section, in their language and in plain words. No filler text, and no empty phrases such as "Welcome to our website" or "We are passionate about".
- **Never invent a fact.** No made-up reviews, clients, numbers, prices, awards, addresses, phone numbers or opening hours. Put a visible placeholder such as `[opening hours]` and collect them for the hand-over.

## 4. Build it

Make one HTML file with its CSS inside, and JavaScript only where it does something useful, such as a phone menu or a filter. It must work when they double-click the file.

- **Structure:** one `h1`, headings in order, real `header`, `nav`, `main` and `footer`, and real links and buttons.
- **Phone first:** no sideways scrolling at 360 px wide, text of at least 16 px, tap targets at least 44 px high, phone numbers that dial when tapped.
- **Easy to read:** text contrast of at least 4.5 to 1, lines of 45 to 75 characters, a visible focus outline, `alt` text on pictures, and no motion for people who turned motion off.
- **Easy to find:** a page title with the name and what it does, a one-sentence description, a title and description for sharing, a small tab icon drawn inline (their logo, or their initial in the brand color), the right `lang`, and `dir="rtl"` for Hebrew or Arabic.
- **Pictures:** use theirs. Without any, design with type, color, shapes and simple inline SVG, or leave a labelled box that says which photo to take. Don't load pictures from other people's sites.
- **Forms:** a page on its own can't receive messages. Use an email or phone link, or a form with a clearly marked place for the address of their form service, and tell them.
- **Nothing hidden:** no trackers, no cookies, and nothing loaded from outside unless they ask for it.

Show it as a page in the conversation if you can. Otherwise save the file and hand it over. Inside an existing code project, follow that project's framework and style instead.

## 5. Check it before you show it

Go through the checks in `references/launch-checklist.md` and fix what fails. If you can open the page or take a screenshot, look at it at phone width and at desktop width. Fix text that overlaps or is cut off, uneven gaps, and anything that looks like a template with the name swapped in.

## 6. Hand it over

Keep this short:

- one line on what you built and the main design choice
- **To fill in:** every placeholder and photo box, including those inside links, such as the number behind a call button
- **To put it online:** the steps from `references/launch-checklist.md` that fit the hosting they have, if any
- two specific changes worth making next

When they ask for a change, change that and keep the rest exactly as it was.
