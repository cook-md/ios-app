# Changelog

What changed in each release of the app, newest first. Internal engineering
notes stay in the private repository; this file is generated from it.

## [0.16.0] - 2026-12-03

### Added

- Your recipes now show in the Files app. With recipes kept in Cook's own storage,
  open Files › Browse and tap **Cook** under Locations: every recipe and photo is
  there as a plain file you can open, edit, copy out or add to. The first time,
  Files asks you to turn the location on. With another recipes folder chosen in
  Settings, the Cook location holds only a note saying that your recipes are in
  that folder.
  
- Opening a recipe from Files that is already in your recipes folder opens the
  recipe itself, instead of offering to save a second copy.
- Photos in HEIC, HEIF, WebP, AVIF and GIF format now sync with Cook Cloud. Before,
  only JPEG and PNG did, so a photo taken on an iPhone and saved next to a recipe
  stayed on that one device.
  

### Changed

- The Cook Pro plan card describes the CookBot allowance as "about 28
  prompts a month" where it said "28 conversations".
  
- A `.cook` file opened from Files, Mail or AirDrop now just shows the recipe:
  the preview no longer has **Save to Drafts**. To add the file to your recipes,
  tap **+** and **Import a file**, or put it in your recipes folder in Files.
  
- A recipe opened from a meal plan opens at the amount the plan asks for:
  `@./Pancakes{4%servings}` shows four servings, `@./Pancakes{2}` twice the
  recipe, and `@./Pancakes{}` follows the plan's own scale. A recipe whose
  amount is in another unit, such as `{1%slice}`, opens as before.
  
- A meal plan shows each recipe by its name alone, without the folders it is
  in, so a line no longer runs out of room.
- What a meal plan says before its first day now sits in a plain card at the
  top, not under an orange day bar with a dot and no name. A day with a name
  but no date no longer ends in a dot.
- A meal plan asking for servings of a recipe (`@./Pancakes{10%servings}`)
  now says "10 servings" next to it instead of "x10", and adds 10 servings'
  worth to the shopping list. Before, it added ten times the recipe. A recipe
  linked with another unit, such as `@./Sauce{150%g}`, now goes on the list
  once instead of 150 times.
  

### Fixed

- On a recipe's "Add to list" sheet, adding only its linked recipes (without
  the recipe itself) now adds the amount the recipe asks for. A link asking
  for 4 servings of a 2-serving sauce adds the sauce twice, not four times.
  A link given in another unit, such as `{150%g}`, adds it once.
  
- A recipe whose photo is a web link no longer holds up the other photos
  in the recipe list while it downloads.
- On a Mac running macOS 15 or earlier, Cook no longer quits as soon as it
  opens.
  
- A recipe previewed from Files, Mail or Messages starts right under the bar at the
  top, with its title sharp. There was an empty band above the title, and on recent
  iOS versions the title was blurred.
- After you edit a recipe, its photo is the one the recipe now has: removing
  or changing `image:` no longer leaves the old photo on screen until you open
  the recipe again.
- In German and French, the recipe list's empty and sync messages now speak to
  you the same way as the rest of the app (du, vous), instead of switching
  between forms from one tab to the next.
- A recipe on the shopping list stays there when you move it to another
  folder or rename it, in the app or in Files, with the same number of
  servings and the same linked recipes.
- Step photos land on the same steps as in Cook Editor and CookCLI. Every
  section counts when numbering `Recipe.Section.Step.jpg`, an opening note or
  a section of notes only included, so the photos of the sections after one
  are no longer shifted. Photos numbered across the whole recipe
  (`Roast Chicken.3.jpg`) show on recipes with sections too.
  
- Signing out, or switching sync to another account, right after a sync no
  longer risks a "database disk image is malformed" error the next time you
  turn sync on.
- A recipe whose photo is a web address downloads it once when you open it,
  not twice, and the recipe list's photos no longer wait for it.

## [0.15.0] - 2026-11-30

### Added

- Choose a recipe's optional ingredients and optional linked recipes when you
  add it to the shopping list. They are listed under "Optional" in the sheet
  that opens from the recipe, unticked, each ingredient with its amount at the
  size you are cooking. Change the recipe's size on the list later and what
  you picked follows it.
- Ranges in a recipe are now real amounts. `@garlic{2-3%cloves}` shows as
  "2–3 cloves", scales with servings (4–6 cloves when doubled) and adds up on
  the shopping list and in mise en place: 2 cloves plus 1–2 cloves is 3–4
  cloves. A range typed with a long dash (2–3) works the same.
- A timer written as a range, such as `~{25-30%minutes}`, counts down from the
  lower end. While it runs, and after it rings, the timer has a "+5 min" button
  that lets it run on to the upper end.
- Add your shopping list to Apple Reminders: the Share button on the shopping
  list has a new "Add to Reminders" item. Everything you have not ticked yet
  goes into a "Cook Shopping List" list in Reminders, one reminder per item
  with the amount as its note, in the order of your aisles. Use it again after
  the list changes and the list in Reminders is brought up to date, with new
  items in their place.
- Add anything to the shopping list, not only recipe ingredients: tap the plus, type
  "Milk 2 l" or "3 lemons", and the amount is picked up as you type. Paste a whole list
  to add it in one go. Items you add yourself join the matching aisle row, and can be
  edited or removed under "Other items" on the Recipe tab. If the same recipes folder is
  on more than one iPhone or iPad, update Cook on all of them before you add your own
  items: an older version of the app damages a shopping list that has them.
  

  <img src="changelog/0.15.0/shopping-list-manual-items.png" alt="Typing Sugar 1.5kg into the shopping list, with 1.5 kg picked up beside it" width="300">
- Share the shopping list as plain text or as a Markdown checklist, not only as
  a PDF: the Share button on the shopping list now opens a menu with the three.
  Text and Markdown go to the share sheet as text, so you can drop the list
  straight into a message or a note, with the items you have already ticked
  marked as done.

### Changed

- The shopping list PDF has a new look: two columns, so a week's shopping
  usually fits one printed page, with each amount lined up on the right and
  the date at the top. Items you have already ticked print ticked and greyed
  out, and the header now carries the app's real name, Cook.

  <img src="changelog/0.15.0/shopping-list-pdf.png" alt="A shopping list PDF with aisles in two columns and three items ticked off" width="400">

### Fixed

- A step timer written as a range no longer shows as "0 minutes" on the recipe
  screen, and a timer with a fraction ("1.5 hours") keeps its half hour there.
- An ingredient or piece of cookware written as optional (`@?chives`,
  `#?whisk`) shows under its own name, without a stray "?" in front.
- Optional ingredients and optional linked recipes are left off the shopping
  list unless you picked them. What you picked in another Cooklang app such
  as CookCLI is listed at the amount you chose there, and a picked recipe
  brings its ingredients.
- When choosing the folder for your recipes hands the app a file instead of
  a folder, the app says so and asks for a folder. Before, it took the file,
  showed an empty recipe list and could not save anything.
- When the app can no longer open the folder your recipes are in, it tells
  you at launch and points you to Settings to choose it again, instead of
  showing an empty recipe list with no explanation.
  
- Adding a meal plan or a recipe to the shopping list no longer freezes the
  app while its recipes are read. With a long plan in a slow folder that
  could last five seconds.
  
- Items written straight into the shopping list by other Cooklang tools now show up in
  the app, and an amount written with one under a recipe reads "2 l" instead of "2%l".
- Two worded amounts for the same ingredient ("a pinch" and "to taste") are now listed
  with a space after the comma.

## [0.14.1] - 2026-11-19

### Fixed

- Signing in with a large recipe library no longer stops at "Unexpected sync
  error" over an empty list. Recipes and photos now arrive in batches and
  show up as they download, and a sync interrupted by leaving the app picks
  up where it stopped instead of starting again.

## [0.14.0] - 2026-11-17

### Added

- Cooking mode now shows a recipe's notes. Each note gets a page of its own,
  in the place the recipe has it: before a step, between steps, or at the
  end. Notes that sit together share one page, and step numbers stay as they
  were. A web address in a note is a link you can tap.
- A Browser tab on Clip Recipe: browse to a recipe — including on sites you
  are signed in to — and clip it straight from the page. Select part of the
  page first to clip only that. "Browse the web" in the plus menu opens it.

  <img src="changelog/0.14.0/clip-recipe-browser.png" alt="A recipe page open in the Browser tab of Clip Recipe, with the Clip Recipe button below it" width="300">
- The app asks for a rating once you have added to the shopping list a few
  times: on the third addition, and once more on the fiftieth.

### Changed

- "Start free trial" at the end of setup now opens the App Store sheet for
  the plan the card names, in one tap. If you close the sheet, you see all
  the plans. Once you have subscribed, setup ends and your recipes open.
  The card also has a sign-in link, Terms of Use, Privacy Policy and
  Restore.
  
- The plans screen now says that sync covers your shopping list as well as
  your recipes.
  
- Siri no longer reads the step aloud when you ask for the next or previous
  one in cooking mode. Say "Read the step in Cook" when you want to hear it.
- The free-trial card at the end of setup now says what the trial gives you:
  "Try all app features free for 7 days".
  

### Fixed

- A section that has only notes and no steps is no longer missing from the
  recipe's steps.
- Sync no longer stops with "Sync error" after you leave the app and come
  back to it. Two sync sessions could end up running at once and block each
  other.
  

## [0.13.0] - 2026-10-14

### Added

- Favourites: tap the heart on a recipe to keep it, and find it on the new
  Favourites tab, as one list or grouped by tag, with its own search. They
  are saved in a `.bookmarks` file at the root of your collection, so they
  travel with your recipes.
- Manage your recipes in the app: create, edit, rename, move and delete
  recipes, move and delete folders, and import a `.cook` file from Files.
  Photos and favourites follow along, and most actions can be undone.
- Search your whole library by title, ingredient or tag, by typing or by
  voice, with recent searches and recently opened recipes ready before you
  type.
- Swipe a recipe or meal plan to add it to the shopping list, favourite it or
  delete it, or hold it for more.

### Changed

- A new look for the recipe list, the recipe screen, meal plans and the empty
  shopping list. Steps sit on cards, and a recipe a step links to opens with
  a tap.
- "+" on the recipes tab opens a menu: create a recipe, import from a link,
  paste text, scan a photo or pick a file.
- Adding a recipe with linked recipes to the shopping list asks which of them
  to include, and the list keeps exactly what you chose.
- The ingredients and cookware tabs are each one list for the whole recipe,
  with linked recipes first.
- The recipe list shows each recipe by the title written in it.
- A shared recipe zip includes the step photos.

### Fixed

- Step photos show on recipes without section headings, named
  `Recipe.2.jpg` or `Recipe.1.2.jpg`.
- Menus and `.webp` / `.heic` photos download from iCloud to your other
  devices like `.cook` files and `.jpg` photos.
- A photo set with `image:` at the top of a recipe shows on its screen again.
- On iPad, recipes and Settings open in a larger window, and opening a folder
  no longer makes the list jump.

## [0.12.0] - 2026-10-07

### Added

- Clip Recipe has a Text tab: paste a recipe from a note, a message or an
  email and it is turned into a Cooklang recipe.
- Share selected text from another app to Cook and it is converted straight
  away. If you're not signed in and hit the import limit, the text is carried
  into the app so you can sign in and finish there.
- Getting started asks three more questions — allergies, how much time you
  have on a weeknight, and what you'd like Cook to help with — so your first
  recipes fit you better. Recipes with an allergen you pick are left out.
- When your starter recipes are ready, a summary shows how many were added,
  what they were matched to and what to try next. If you don't have a plan
  yet, you can look at the plans from there — or start a free trial, when one
  is available to you.

### Changed

- Meal plans are free for everyone: every day opens in full and Add all
  ingredients works, signed in or not.
- Hidden files and folders (names starting with a dot) no longer appear in
  your recipe list or in folder counts.

### Fixed

- Sharing a recipe link to Cook while signed out and hitting the import limit
  now offers to sign in: it opens Cook, which signs you in and imports the
  recipe.
- Opening a folder in a large recipe library no longer freezes the app. Cook
  now reads only the folder you're looking at, and loads each recipe's picture
  as its row appears.
- A folder is no longer hidden when a recipe next to it has the same name.
- Recipes and meal plans whose file extension isn't lowercase, like
  `Pancakes.COOK`, now show up.
- Two recipes in the same folder with the same title no longer collapse into
  one row.
- Cook opens again on iPhones and iPads running iOS 16. It crashed at launch
  while the crash reporter catalogued the app's screens.
- Turning sync on while your recipes live in a custom or iCloud folder no
  longer freezes the app while they are copied over.
- Starting to cook no longer freezes the app while step photos and the aisle
  list are read from a slow folder. Each step's photo appears as you reach it.
- Signing in from the plans screen at the end of getting started brings you
  back to your summary instead of jumping straight to your recipes.
- Tapping "Start cooking" while the plans screen was still opening could stop
  every later plans screen from opening until you relaunched the app. The
  summary now waits for the plans screen to close first.
- The one-time plans offer is no longer used up when the plans could not be
  loaded.
- A recipe with ".cook" in the middle of its name, like `Dr.Cook's Chili.cook`,
  now shows its full name.
- A recipe whose name ends in `.menu` or `.cook` before the extension, like
  `Sunday.Menu.cook`, is found again from the shopping list.
- Opening a recipe that iCloud hasn't downloaded yet no longer freezes the app
  while the file is fetched.

## [0.11.1] - 2026-10-02

### Added

- Siri: move between cooking steps and finish cooking by voice.
- "What's new" in Settings → About opens this changelog.
- Hit the import limit without an account? You can now sign in for free
  to keep importing, and the import picks up where it stopped.

### Changed

- The import gates (photo and social-link imports) use the same wording as the
  web converter.
- Signed-out users are asked to sign in at feature gates instead of being shown
  the purchase paywall.
- Sign-in and import prompts no longer suggest that an account alone
  brings sync, photo imports or meal plans: sync comes with Cook Basic, photo
  and social-link imports with a Cook Cloud plan.

### Fixed

- Changes in a recipe folder are picked up reliably again.
- Turning on sync no longer freezes the app while it checks a large recipe
  folder.
- Importing a recipe after your cook.md session expired no longer fails with a
  message about image clipping: you're asked to sign in again, and the import
  carries on.
- Importing too quickly now tells you how many seconds to wait.
- Importing a social media link while signed out asks you to sign in,
  instead of stopping after the spinner with nothing on screen.

## [0.11.0] - 2026-09-23

### Added

- Quick Look preview for `.cook` files.
- One `cook://` URL scheme: `https://cook.md` recipe links open in the app, and
  `.cook` files open from anywhere (Files, Mail, Messages).
- The onboarding paywall is shown once, on a later day, instead of right after
  the recipe pack.

### Fixed

- Freezes while recipes were being read, and a crash when swiping between
  recipes.
- The shopping list follows recipe references all the way down.

## [0.10.4] - 2026-09-17

### Fixed

- The directory watcher no longer overflows the stack on large libraries.
- A launch crash on iOS 16 caused by Sentry's network swizzling.
- The sync banner's editor links stay on one line.
- The recipe title sits in the same place with and without an image, and the
  recipe page scrolls from anywhere in the header.

## [0.10.3] - 2026-09-14

### Fixed

- A folder's recipe count includes the recipes in its subfolders.

## [0.10.2] - 2026-09-07

### Added

- Cook Cloud paywalls: Cook Pro purchasable in the app, "On this device" and
  "On desktop" cards, two import meters; descriptive bullets with the rationale
  on top.
- Meal plans: display menus and list upcoming meals.
- Shopping list update.
- Persistent log collection with an export in Settings.

### Fixed

- A sync 402 goes to the paywall, not to sign-out.
- Kickstart install failures are shown instead of an empty recipe list.
- Subscription state refreshes when Settings opens, and the cached snapshot
  stays on screen while the refresh is in flight.
- A plan upgrade is re-linked instead of being skipped as a renewal, and the
  receipt-minted session is linked rather than trusted.
