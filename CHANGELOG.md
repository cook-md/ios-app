# Changelog

What changed in each release of the app, newest first. Internal engineering
notes stay in the private repository; this file is generated from it.

## [0.21.0] - 2026-12-29

### Added

- Colours in the editor: ingredients, cookware, timers, sections and the meals
  of a meal plan each have their own while you write, so a missing brace shows
  at once.

  <img src="changelog/0.21.0/editor-colours.png" alt="A recipe in the editor with its ingredients, cookware and timers in colour" width="300">
- Suggestions while you write: type `@` or `#` in the editor and tap a name
  above the keyboard. Recipes offer the ingredients and cookware you already
  used and the products of your aisles; meal plans offer your recipes first, so
  nobody has to type where a recipe is. In a meal plan the row above the
  keyboard has `-`, which begins a recipe's line, and `\`, which ends a meal's,
  in the place of `#` and `~`.

  <img src="changelog/0.21.0/editor-suggestions.png" alt="A recipe suggested above the keyboard while writing a meal plan" width="300">
- Take a copy of all your recipes: Export all recipes, in Settings under Recipe
  Storage, puts them in one .zip with their photos, meal plans and folders. Save
  it to Files or send it wherever you like. It's there when your recipes are kept
  in the app itself.

  <img src="changelog/0.21.0/export-all-recipes.png" alt="Export all recipes in Settings, under the current folder" width="300">
- Nutrition for every recipe: with Cook Basic or Cook Pro, a recipe without
  nutrition values gets them worked out from its ingredients, in the Nutrition
  tab on its page. They are an estimate, and the tab says how many ingredients
  were counted. Your recipe stays as you wrote it.
- See a recipe's nutrition: a recipe that has nutrition values shows them in a
  new Nutrition tab on its page. Add them to a recipe of yours with
  `nutrition:` at the top of its text. You can turn the tab off in Settings,
  under Features.

  <img src="changelog/0.21.0/nutrition-tab.png" alt="A recipe's Nutrition tab with energy, protein, fat and more for one serving" width="300">
- Turn off what you don't use: Settings has a new Features card with a switch
  for the shopping list, meal plans and favourites. Turning a feature off hides
  it. Nothing is deleted: meal plans you already have stay among your recipes,
  and everything comes back when you turn the feature on again.

### Changed

- When a site won't let us import a recipe from its link, such as NYT
  Cooking, the import screen now offers **Open in browser**: the page opens
  right there, and you tap **Clip Recipe**.
- If you have free sync from before Cook had plans, you can now get Cook Basic
  or Cook Pro in the app when you tap something your account doesn't have. Your
  free sync and imports stay yours, even if you cancel later.
- "Meal plan has been updated", "Ingredients have been added to the shopping
  list" on a meal plan, and "… isn't here yet" for a link to a recipe you
  don't have now show in the bar at the bottom, as every other message does,
  instead of a black box in the middle of the screen.
- Meal plans no longer have a scale button. A plan shows the portions written
  in it, and you can still scale each recipe on its own page. A plan you had
  scaled is back to its written portions.

## [0.20.0] - 2026-12-25

### Added

- Sort your shopping list into the aisles of your store with CookBot, which comes
  with Cook Pro. Look through its suggestion, move what belongs elsewhere, and
  save. When it finds another name for something you have, such as spring onion
  and green onion, your list shows the two as one, unless you keep them separate.

  <img src="changelog/0.20.0/aisle-setup.png" alt="Suggested aisles, with the line Same as Green onion under Spring onion" width="300">
- Prefer to set your aisles up yourself? When you have none yet, the shopping
  list says how to write them down.
- Put an item in the right aisle straight from the shopping list: hold one that
  is under Other and choose the aisle. Cook remembers it for next time.
- Add to the shopping list with Siri. Say "Add to my shopping list in Cook" and
  then what you need, such as "2 liters of milk and 3 lemons", or "Add
  ingredients for Pancakes to my shopping list in Cook" for a whole recipe or
  meal plan. Both are in Shortcuts too.

### Changed

- Cook no longer adds a ready-made list of aisles to a recipes folder that has
  none. If you have one, it stays as it is.
- Clear the shopping list from the new "…" menu: Clear all.

### Fixed

- Adding a recipe no longer replaces a shopping list that could not be read,
  for example while iCloud is still downloading it.
- A recipe whose name ends in braces, such as "Cake {gf}", no longer empties
  the shopping list or turns into another recipe on it.

## [0.19.0] - 2026-12-23

### Added

- Cook speaks Italian, Dutch and Swedish: the app, its widgets, the share
  sheet and the Siri phrases follow your phone's language, or the one you
  choose for Cook in the Settings app.

### Changed

- The shopping list understands more of what you type. "Parsley 2 bunches",
  "2 cans chopped tomatoes" and "2 cucchiai di olio" are now read as a name and
  an amount, in English, German, French, Dutch, Spanish, Italian, Portuguese
  and Swedish. It still works offline.

### Fixed

- The links at the foot of the Cook Cloud plans page go one under another when
  they do not fit on one line, as in German, French and Russian.
- A timer no longer vanishes a moment after it is started. It could drop
  out of the list and show up under Recents as finished, while its alarm
  went on counting and rang later for a timer no screen listed; this was
  seen on the day Cook's alarms were first allowed. A timer now ends only
  when its own time is up.
- An alarm that is ringing shows the timer's name and "Time's up!" on the
  Lock Screen and a bell in the Dynamic Island. Before, it could be an empty
  black box, and an empty black gap in the Dynamic Island.
- Opening Cook while several alarms ring stops all of them, not only the
  first, so none is left ringing or as an empty box on the Lock Screen.
- A running timer no longer rings twice after Cook was closed and opened
  again: it keeps the alarm it had instead of getting a second one.
- The first timer started after you allow Cook's alarms gets its alarm too.
  Before, that one timer could be left without it.
- A free trial of one day reads "Free for 1 day" on the Cook Cloud plans page,
  in every language, and in Russian a trial of a week reads "7 дней".
- Signing in, the countdown to sending the code again says "1 second", not
  "1 seconds".

## [0.18.0] - 2026-12-17

### Added

- Make a meal plan in the app: tap "+" and New meal plan. It opens on the
  coming week with breakfast, lunch and dinner for each day, ready to fill in,
  and shows up above your recipes once you save it.

  <img src="changelog/0.18.0/meal-plan-editing.png" alt="The editor with a new meal plan: a dated week with breakfast, lunch and dinner for each day" width="300">
- Change a meal plan you have: Edit meal plan in its "…" menu, or Edit when
  you long-press it in the list. A plan with a mistake in its text has the
  button next to the mistake.
- Open a meal plan (`.menu`) someone sent you: from Files, Mail or AirDrop it
  shows as a plan, with its days and meals, and a tap opens a recipe you have.
  To keep it, choose Import a file in the "+" menu; it goes into Plans.

  <img src="changelog/0.18.0/meal-plan-files.png" alt="A meal plan sent by a friend, with its days, meals and recipes" width="300">
- Files, Mail and Messages preview a meal plan as they do a recipe.
- A link in a recipe's note can open another of your recipes, such as
  `[Spinach pie](<./Spinach pie.cook>)`, on the recipe's page and while you
  cook. A link to an email address opens a new message. Touch and hold a note
  to see the address each web or email link leads to.

  <img src="changelog/0.18.0/note-links.png" alt="A pizza dough recipe whose note links to a shaping guide and to a spinach pie recipe" width="300">
- Export a recipe from its "…" menu: as a PDF to print or send, with its
  photos, or as text to paste into a message or a note. Both use the servings
  you picked.

  <img src="changelog/0.18.0/recipe-export.png" alt="The recipe's menu with Export as PDF and Export as Text" width="300">
- Export a meal plan as a PDF from the "…" at the top of the plan, to print
  it or put it on the fridge.
- Add your own photos to a recipe: open its "…" menu and tap Add photo to take
  one or choose one from your library. While cooking, Add photo in the "…" menu
  adds a photo to the step on screen. You can replace or delete a photo there
  too.

  <img src="changelog/0.18.0/recipe-photos.png" alt="A recipe's menu with Add photo open" width="300">

### Changed

- The "+" menu has a line between making a recipe or a meal plan yourself and
  the ways to bring one in.
- Cook now speaks to you the same way on every screen in German, French,
  Russian, Spanish and Brazilian Portuguese. German always says "du" and
  French always says "vous", where some screens used to switch. Each
  language now uses one word for each thing: Settings, Done, Delete versus
  Remove, a subscription plan, the shopping list. Its typography is
  corrected too: ellipses, French spacing before "?" and "!", and the
  quotation marks each language uses.
- Fixed translations that said the wrong thing. A Russian sign-up line
  said you agree to the privacy policy. A Portuguese subscription line had
  lost "renews automatically". A French time left came out ungrammatical
  for times in hours. "Timer ID" was left in English. A Russian count of
  21 servings came out as "one serving". The Cook Cloud plan screen's
  title is no longer cut off in French, Russian and Portuguese, and Settings
  calls the service Cook Cloud everywhere, not "Cookcloud".

- The app calls itself Cook everywhere, as on your home screen: on the welcome screen, when you share a recipe or photos to it, and when you turn on sync.
- Clearer words in German and French: the shopping list's Aisle tab is "Abteilung", Start cooking is "Kochen starten" in onboarding too, and the timer that rings next is "Prochain". A Time's up card left for more than a day says "2 days ago" in every language, and German gets the grammar right ("vor 2 Tagen").

### Fixed

- A link to a recipe with an accent in its name opens it, from another recipe
  or from a meal plan. Before, the app could say the recipe was not there.
- Search finds recipes whether or not you type the accents: "crepes" finds
  "Crêpes", and "crêpes" finds "Crepes".
- Photos of a recipe with an accent in its name show, and can be replaced or
  deleted, also when the files came from another device or program.
- A recipe with a long block of details at the top, such as nutrition values,
  shows its title, time and tags in the recipe lists.
- Finishing a recipe in cooking mode while one of its timers is still running now asks whether to stop the timers or keep them going. Before, the finished recipe stayed in Kitchen among the recipes being cooked. Kept timers go on in Kitchen, each on its own with the recipe's name, and the recipe moves to Recents. Stopped timers come back with Undo, along with the recipe.

  <img src="changelog/0.18.0/finish-asks-about-timers.png" alt="Cooking mode asking “Stop this recipe’s timers?” with Stop timers, Keep timers and Cancel" width="300">
- A meal plan linked from a recipe opens as a plan, with its days. It used to
  open as a recipe, with Start cooking.
- A link to a meal plan opens the plan, not a recipe page with its text.
- A recipe with a mistake in its text, such as a pan or an ingredient with no
  name, no longer closes the app. Its page says what is wrong and on which
  line, shows the text so you can still read it, and has a button to edit it.
  Meal plans do the same.

  <img src="changelog/0.18.0/recipe-mistakes.png" alt="A soup recipe saying that a pan on line 8 has no name, with its text below" width="300">
- Bold, italics and links in a recipe's notes look as they should, without
  the asterisks and brackets around them.
- A recipe photo that was replaced, here or on another of your devices, shows
  in the recipe lists and in Kitchen instead of the old one.

## [0.17.0] - 2026-12-13

### Added

- Kitchen now keeps the recipes you are cooking. Tap **Start cooking**, and
  when you swipe the recipe down, the recipe waits in Kitchen: its photo,
  where you are (the section, or the start of the step) and a bar for how
  far you have got, with its timers under it. Tap it to go back to the page
  you left, at the same scale, also after you close the app. **Start
  cooking** on the recipe's page goes on from there too. Looking at a
  timer's step does not move your place.
- **Finish cooking**, in cooking mode's **…** menu, or **Finish** on the
  last step, finishes the recipe and moves it to **Recents**, with how long
  you cooked it; **Undo** on the recipe's page brings it back. It leaves the
  recipe's timers running: a recipe that still has timers keeps a card for
  them in Kitchen until they are done, and moves to Recents then.
- When the food is ready, hold the recipe's card and choose **Finish
  cooking**: the recipe moves to Recents, its running and paused timers
  stop, and **Undo** brings the recipe and those timers back. **Finish all
  recipes**, in the **…** menu, asks first, then finishes every recipe in
  Kitchen and stops their timers; timers you started in Kitchen keep
  running.
- Tap a recipe in Recents to open its page and cook it again. A recipe you
  have not touched for 36 hours moves to Recents as "Not finished", and its
  paused timers stop. A recipe with a timer still running stays in Kitchen.
  To take a recipe off Recents, swipe it left and tap **remove**, or hold it
  and choose **Remove from Recents**; **Undo** brings it back. The app still
  remembers that you cooked it, and the next time you cook it, it comes
  back to Recents when you finish.

  <img src="changelog/0.17.0/kitchen-active-recipes.png" alt="Kitchen with Nut roll being cooked at Assembly and Carbonara at a later step, each with a bar part filled, and Soft egg in Recents, cooked for 1 min" width="300">
- The screen stays on while you cook: while Cook is open and in front,
  on any screen of the app, the screen does not turn off. To let it turn
  off as usual, tap the sun at the top right of Kitchen, beside "…"; a
  note at the bottom says so, and a second tap keeps it on again. Cook
  remembers your choice. Cooking mode keeps the screen on by itself, as
  before.

  <img src="changelog/0.17.0/kitchen-display-on.png" alt="Kitchen with two timers running, the filled sun at the top right beside …, and the note Screen stays on while you cook" width="300">

### Changed

- Cooking mode's top now names the recipe, and under it the section and
  the step you are on, with a thin line for how far you have got. In a
  recipe with sections, tap it to jump to another section.
- The **…** button at the top right has **All ingredients**, every
  ingredient of the recipe at once as its page lists them, each once with
  its amounts added up, and **Finish
  cooking**, which takes you back to the recipe's page with **Undo**. The
  last step has a **Finish** button that does the same.
- Cooking more than one recipe? A button with a pot at the top left lists
  them: tap one to switch to it, at its place. The recipe you leave waits
  in Kitchen.
- **Done** and **Back** are gone from cooking mode: swipe the recipe down
  to leave it, and it waits in Kitchen. On a phone turned sideways, where
  the recipe cannot be swiped down, a back arrow is still there.

  <img src="changelog/0.17.0/kitchen-cooking-bar.png" alt="Cooking mode for Nut roll with the menu of its sections open under the recipe's name, Dough checked" width="300">
- A time in a recipe's step is now a button: tap it and its timer starts at
  once, counting down right there in the step. Tap it again to pause or go
  on, or touch and hold it for **Pause**, **+1 min** and **Stop**
  (**Resume** and **Stop** while it is paused); Stop puts the time back,
  ready to start again. When its time is up and Cook shows the Time's up
  card, the time says **Time's up** too, and a tap on it stops the alarm, as
  **Stop** on the card does.
- The sheet with a wheel that a time in a step used to open is gone, and
  with it choosing another length before you start. A range ("10–15 min")
  starts at its shorter time; when Cook shows the Time's up card, the card
  offers the rest. For a little longer, start the time and use **+1 min**;
  for another length, start a custom timer in the Timers sheet, where
  **Edit timer** can change it.
- A step's text in cooking mode has more room between its lines, and starts
  at the same left edge as the step's ingredients.
- The timers button in cooking mode now shows the time left on this
  recipe's next timer, and from two timers a small badge with how many are
  going, paused ones included. It opens a new **Timers** sheet: quick
  timers, a custom timer with a name, this recipe's running and paused
  timers with the next one on top, and the recipe's other times, each ready
  to start. In a recipe with no times and nothing going, it opens ready to
  set a custom timer. Touch and hold a timer there to pause or resume it, add a
  minute, or stop it; a timer you started yourself has **Edit timer** and
  **Delete** in place of Stop, and for a few seconds **Undo** brings a
  deleted one back. The old list's round arrow and its swipe to delete are
  gone: stop or delete a timer from its touch-and-hold menu.

  <img src="changelog/0.17.0/kitchen-cooking-timers.png" alt="Cooking mode for Nut roll on Step 2, with 30 min counting down in the step's text and the timers button showing its time" width="300">
- The Timers tab is now **Kitchen**. Start a timer from the chips at the top:
  1, 5 or 10 minutes, or Custom for any length and a name of your own;
  tap Custom again to put it away.

  <img src="changelog/0.17.0/kitchen-tab.png" alt="The Kitchen tab with one running timer in the Next up card" width="300">
- A recipe's timers share one card under the recipe's name. For a recipe you
  are not cooking, tap the name to open it in cooking mode at the step of the
  timer that rings first, with the amounts at the scale you last used; a
  timer with no step opens the recipe's own page. The timer that rings
  first is marked "Next up". The list is put in order, soonest first, each
  time you come back to Kitchen and when its top timer goes, so nothing
  jumps while you touch it: a new timer joins at the bottom, and the top
  row, the one large row, turns grey when you pause it.
- A timer you started in Kitchen, or from cooking mode's quick timers, moves
  to Recents when it finishes, and one tap starts it again. Swipe a timer
  left to delete it (to stop it, for a timer written in a recipe).
- A timer is called by the name its recipe gives it (a timer the recipe
  calls "bake" shows as "Bake"), else by its section, else by the start of
  its step. One you start yourself is "Quick timer" or the name you typed.
  Notifications and alarms name your own timers together with their length.
  Pause and resume are on each row; a timer no longer has a screen of its own.
- In the timer wheel, in Kitchen and in cooking mode, VoiceOver now names
  the columns: hours, minutes, seconds.
- Touch and hold a timer in Kitchen for a menu: pause it, give it one more
  minute with **+1 min**, open its step in the recipe, or delete it (stop
  it, for a timer written in a recipe).

  <img src="changelog/0.17.0/kitchen-timer-actions.png" alt="A timer in Kitchen held down, with a menu of Pause, Edit timer, +1 min and Delete" width="300">
- Set a timer a little wrong? Hold a timer you started yourself and choose
  **Edit timer** to add or remove time without starting over. The timer
  keeps running while you choose, and you cannot remove it down to nothing
  by accident. For a timer low on the screen, the list moves up so the whole
  panel is in view.
- Deleted the wrong timer? **Undo** shows at the bottom of Kitchen for a few
  seconds and brings the timer back with the clock where it should be: the
  time it was away is counted. Undo goes when you leave Kitchen.
- The new **…** button at the top of Kitchen has **Delete all timers**, for
  clearing up when the cooking is done: every running and paused timer goes,
  Recents stays, and Undo brings all of them back.
- With VoiceOver or Switch Control, the menu's actions are offered by name on
  each timer's row, with no need to touch and hold.
- When a timer runs out while Cook is open, a dark card comes up at the
  bottom of the screen, on whatever screen you are on, in place of the
  sheet that covered everything. The screen under it stays usable: you can
  keep scrolling, tapping and typing beside the card. Tap **+1 min** to
  give the timer one more minute, or **Stop**. Stop puts a timer from a
  recipe's text back on its step, ready to start again; a timer you set
  yourself, in Kitchen or in cooking mode, stays in Recents. On iOS 26, if
  you allowed Cook to use alarms, Cook leaves its timers to the system's
  alarms: no card comes up, and Kitchen marks no recipe.
- A timer from a range in a recipe ("25–30 minutes") says "check it" and
  also offers the rest of the range, such as **+5 min**.
- On a card for a recipe's timer, tap the top of the card to open the
  recipe, at the timer's step when it has one (not while you are writing a
  recipe). The card stays up until you answer it, and rings while Cook is
  open.
- When several timers run out, they wait on one card: the first to run out
  is on top, marked "1 of 2" when two are waiting, and answering it brings
  up the next. One bell rings for all of them.

  <img src="changelog/0.17.0/kitchen-times-up-card.png" alt="Kitchen with a running Quick timer and Tea and Eggs in Recents; at the bottom a dark card reads Eggs, time's up, Your timer, 1 of 2, with +1 min and Stop, and a second card's edge shows under it" width="300">
- In Kitchen, a recipe whose timer has run out is marked "Time's up" and
  comes first until you answer its card. The Undo toast and the end of the
  list stay above the card.

- With no recipes yet, My recipes now says to tap **+** to add your first
  recipe, or to start with the sample recipes. It used to say that recipes
  arrive by syncing from a computer.

- The offer at the end of onboarding now leads with the Cook Basic free trial
  instead of Cook Pro, and names the plan: "Try Cook Basic free for 7 days",
  with Basic's price after the trial. Cook Pro is still one tap away under
  "Explore plans".

- When you cook several recipes, the list behind the pot at the top left of
  cooking mode keeps the same order whichever recipe is open: the recipes in
  the order you started them, the one on screen checked. Choosing another
  recipe there now takes you straight to the step you left it at, without the
  recipe sliding down and back up.

- In Kitchen, recipes you're cooking with no timer running stay in the order
  you started them: opening one and closing it no longer moves it to the top.

- A recipe you're cooking, opened from Kitchen, from a timer or from a link to
  a step, now slides up already in cooking mode, instead of showing the recipe
  first and then moving on to the step.

### Fixed

- On a phone turned sideways, a recipe's page now has a close button at the
  top left. Before, it could not be closed without turning the phone back.
- VoiceOver now names cooking mode's **Previous step** and **Next step**
  arrows, and says when one is dimmed.
- Two equal times in one step ("boil 5 min … rest 5 min") are now two
  separate timers. Before, only the first could be tapped, and both were one
  timer, so the second could not be started while the first ran.

- Ingredients ticked off on a mise en place page stay ticked when you switch
  to another recipe and back, or close the recipe and continue it from
  Kitchen.

- On a mise en place page you can tick an ingredient by tapping anywhere on its
  row, not only on its name, box or quantity.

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
