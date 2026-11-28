# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"Clan Spam Filter", a RuneLite Plugin Hub plugin (Hub id `guild-spam-filter`) that hides clan broadcasts
(`ChatMessageType.CLAN_MESSAGE`) the player doesn't care about. Messages typed by clanmates (`CLAN_CHAT`) are never
touched. Every filter is off by default, and threshold settings hide only broadcasts *below* the threshold.

## Commands

```
./gradlew build                                                        # compile + all tests
./gradlew test --tests "com.GuildSpamFilter.GeneralFiltersTest"         # one test class
./gradlew test --tests "com.GuildSpamFilter.GeneralFiltersTest.hidesEasyCombatTasks"   # one test
```

- On Windows from PowerShell use `.\gradlew.bat`. There is no linter or formatter.
- `./gradlew run` starts RuneLite with the plugin (via `GuildSpamFilterTest.main`, a launcher, not a unit test) in
  `--developer-mode --debug`. Debug logging shows every broadcast as `Checking broadcast: ...`, which is the way to
  capture real broadcast wording.
- `build.gradle` compiles with `options.release.set(11)` like the Plugin Hub, so Java 12+ APIs fail locally too. The
  `java { sourceCompatibility }` block only tells IntelliJ which language level to use.
- Gradle wrapper 8.10 and Lombok 1.18.30 are required on JDK 21+ (Gradle 7.4 cannot run on JDK 22, and Lombok
  older than 1.18.30 fails with `NoSuchFieldError ... JCImport qualid`).

## Architecture

All logic lives in `GuildSpamFilterPlugin`:

- **Hook:** `onScriptCallbackEvent` handles RuneLite's `chatFilterCheck` event, fired by the game's chat script for
  every message, including all old messages when `client.refreshChat()` runs. Int stack: `[size-3]` = show flag
  (set to `0` to hide), `[size-2]` = message type, `[size-1]` = message id. Object stack `[size-1]` = message text.
- **Pipeline:** `shouldFilterMessage` turns the message into the text the chat box shows: `fillInTemplateTags` fills
  in the game's template tags (see Broadcast wording), then `Text.unescapeJagex` removes every other tag (`<img=N>`
  icons, and tags other plugins add, like Chat Notifications' `<colHIGHLIGHT><u>name</u><colNORMAL>`), and anything
  up to the first `|` is removed. It checks the always-included players first, then ORs the `filterX` methods; the
  first match hides the message. Every filter, custom filters included, sees this text without tags. Only the
  Leagues filter looks at the raw message, for `<img=22>`.
- **Parsing:** `indexOf`/`substring`, not regex. Numbers are read with `readNumber`, which keeps only the digits
  (so `2,000,000` and `2.000.000` both work, in case Jagex ever switches to dots), ignoring "coins" and punctuation,
  and returns -1 instead of throwing. The `N x` quantity check in `readLoot` accepts both separators too. The rule
  is: if a filter is on and the broadcast can't be parsed, hide it. As a safety net, `onScriptCallbackEvent` catches any exception from the filters, shows that
  broadcast and logs one debug line quoting it.
- **Threads:** filtering runs on the client thread. `onConfigChanged` is called on the Swing thread, so it does its
  list updates inside `clientThread.invoke`, together with the chat refresh.
- **Always-included players** (`isBroadcastMessageForPlayer`): the game writes spaces in names as non-breaking spaces,
  so spaces in the configured name act as wildcards, and the name must end at a space character ("Bob" must not
  match "Bobby").
- **Settings:** config group `GuildSpamFilterConfig.GROUP` (`"GuildSpamFilter"`). The list settings (personal
  bests, custom filters, always-included players) are read by `readList`, which splits on commas and new lines and
  trims spaces, so `a,b`, `a, b` and `a,\nb` are the same list. Custom regex filters are one per line instead, since
  regular expressions contain commas; they're kept in a map keyed by the expression, since `Pattern` has no
  `equals`, so repeated lines are dropped. Invalid ones are skipped and logged. Custom filters, regex filters and
  list entries treat non-breaking spaces as normal spaces (`withNormalSpaces`). The lists are cached and only
  reloaded in `onConfigChanged`, which matches on the settings' `keyName`s and ignores other plugins' groups. `startUp`,
  `shutDown` and `onConfigChanged` all call `client.refreshChat()` on the client thread, so existing chat is
  refiltered.
- **Saved names never change:** users' settings are saved under the config group, each `@ConfigItem`'s `keyName`,
  and enum constant names (`ALL`, `ELITE`, `EXCLUDE_ALL_EXCEPT`). Renaming any of them silently resets that setting
  for every user. Java method and class names can be renamed freely, which is why some `keyName`s no longer match
  their methods (e.g. `alwaysIncludedPlayerNames()` is saved as `excludedPlayerNames`).
- **Tier thresholds:** `AchievementDiaryTier` / `CombatAchievementTier` are the dropdown options (`ALL` hides every
  tier). Easy is deliberately not offered as a threshold; broadcast tiers are resolved by `getAchievementDiaryTierId`
  / `getCombatAchievementTierId`, which treat Easy as id 0 and unknown words as -1. Don't use `Enum.valueOf` on
  broadcast text.
- **Raid loot:** `raidItemIds` maps every item on the collection log's Raids tab to its item id (built in
  `loadCollectionLog`). The value comes from `ItemManager.getItemPrice` (GE price), looked up when the broadcast
  arrives, not from the coin value in the broadcast. Don't cache prices at load time: that runs at the login screen,
  possibly before RuneLite has fetched prices. Untradeable items (`ItemComposition.isTradeable()`) are valued at
  their high-alch value (`getHaPrice()`) instead. If a tradeable item's price is 0 (prices not fetched yet) the coin
  value in the broadcast is used, and loot with neither is hidden. Items not on the Raids tab are never filtered by
  "Filter Raid Drops", except The Fractured Archive's joke `Cabbage` loot, which is valued at its high-alch value
  (its id is found by name). Two settings hide loot whether or not raid drops are filtered: `filterCabbageRaidLoot`,
  and `filterUntradeableRaidLoot` (untradeable items on the Raids tab only). They come before `filterRaidDrops` in
  the pipeline, so when they're on, the high-alch value and threshold don't matter. The settings' tooltips describe all
  this, so keep them in sync. Since RuneLite 1.13.0, `getItemPrice` returns `long`.
- **Loot parsing:** raid loot and regular drops share `readLoot`, which strips an `N x ` quantity and a trailing
  `(N coins)` or `(very valuable)`, but keeps brackets that belong to the name (`(uncharged)`, `(e)`). A
  `from <boss>` after the value is stripped first. Regular drops use the broadcast's coin value; without one they
  fall back to the GE price found by exact name through `ItemManager.search` (tradeable items only) times the
  quantity, and are hidden if that fails too. A threshold at
  `Integer.MAX_VALUE` (the default) hides everything, including values above it (`isBelowThreshold`).
- **Collection log:** `CollectionLogHandler.readData(client)` reads the game cache, the same data the in-game
  collection log uses: enum `2102` → tab structs (param `682` name, `683` enum of pages) → page structs (param `689`
  name, `690` enum of item ids) → `client.getItemDefinition(id).getName()`. RuneLite has no named constants for these
  ids; they match the `collection-log` (evansloan) and `kill-clog` Hub plugins. Cache reads need the client thread
  and a loaded game, so `startUp` schedules `loadCollectionLog` with `clientThread.invoke(BooleanSupplier)`; returning
  `false` retries every tick until `GameState` reaches `LOGIN_SCREEN`. In the real client (with `--debug`) it
  logs `Loaded 1738 collection log items in 5 tabs, including 84 raid items` (October 2026, after The Fractured
  Archive added 17 raid items).
  `CollectionLogTab.lowercaseItemNames` is lowercase, and `filterCollectionLogByTab` compares lowercase item names
  and switches on the tab name constants in `CollectionLogTab` (`BOSSES`, `RAIDS`, `CLUES`, `MINIGAMES`, `OTHER`),
  which must match the game's tab names exactly. Always use the constants; test fakes deliberately spell the names
  out.

## Tests

JUnit 4 + Mockito 5 (test-only). Test classes mirror the config sections (`GeneralFiltersTest`,
`CollectionLogFiltersTest`, `SkillingFiltersTest`, `PvmFiltersTest`, `PvpFiltersTest`, `MiscellaneousFiltersTest`),
plus `MessageHandlingTest` and `CollectionLogHandlerTest`.

- `FilterTestBase` injects mocks into the real plugin with Guice and calls `startUp()`. The config mock uses
  `CALLS_REAL_METHODS`, so every setting has its real default until stubbed. Both `clientThread.invoke` overloads
  run immediately, and `FakeCollectionLog` installs a small collection log using the real cache ids.
- `FilterTestBase` fails any test where the plugin logs above debug level, or logs one of the problem messages in
  its `PROBLEMS` list (a filter crash, an invalid regex, an unknown collection log tab, no raid items) that the
  test didn't expect. A test that expects one calls `assertLoggedProblem(text)`. Add new problem messages to
  `PROBLEMS`.
- `isHidden(message)` simulates the `chatFilterCheck` stacks. For the list settings use `setCustomFilters`,
  `setCustomRegexFilters`, `setAlwaysIncludedPlayers` or `setPersonalBestList`: they fire `ConfigChanged`, because
  stubbing the getter alone doesn't update the cached sets. `listsOf(a, b)` gives every separator a user might type.

## Broadcast wording

Filters depend on Jagex's exact wording, which changes occasionally (see git history).

RuneLite's screenshot plugin saves screenshots under `~/.runelite/screenshots/<player>/`, chat box included, so
real clan broadcasts can be read from them. Tests use these real lines (with the date seen) wherever one exists.

Since about 19 November 2026 the game sends some broadcasts (drops, XP milestones, pets, quests) as templates that
the chat box fills in, so the plugin sees tags where screenshots show numbers and names:
`Playername1 received a drop: <int_0=14><int_0:spacer> x Runite ore<int_0=142926> (<int_0:spacer> coins) from Zalcano.`
`<int_0=N>` and `<str_quest_name_0=...>` set a value and show nothing, `<int_0:spacer>` (with thousands separators)
or `<str_quest_name_0>` show it, and `<switch,int_p1,his,her,their>` shows the option the value picks. Values can
be set again, so `fillInTemplateTags` fills them in from left to right. Read as plain text, every templated drop
was worth 0 gp. RuneLite has no API for this yet. The lines below are what the chat box shows, after filling in.
Screenshots can't show the templates; to see them, use `./gradlew run` and read the `Checking broadcast:` lines.

- **Drops and raid loot:**
  - `Biceps Btw received a drop: Viggora's chainmace (u) (3,950,787 coins).`
  - `EricTonysson received a drop: 4 x Dragon platelegs (644,156 coins).`
  - `Touch Hogs received a drop: Virtus robe top (29,728,557 coins) from The Leviathan.` (boss drops name the boss
    after the value; seen November 2026)
  - `Biceps Btw received a rare drop: Magma mutagen` (no full stop; only seen in 2022)
  - `Corydonn received special loot from a raid: Kodai insignia (47,809,774 coins).`
  - `Biceps Btw received special loot from a raid: Archivist's folio (inert).` (no value)
  - `Uganda Ulrik received special loot from a raid: Fragment of whispering wind.` (untradeable, no value)
  - `Smallman26 received special loot from a raid: Cabbage.`
  - `Voliz received special loot from a raid: 77 x Ascension shards (very valuable).` (a quantity, and "very
    valuable" instead of a value; for a week in October 2026 every Fractured Archive drop was broadcast like this)
- **Skilling:** `Csurma has reached Agility level 99.` (the `level of 90` form is never used for skills),
  `Radmer has reached a total level of 2000.` (no thousands separator; milestones start at 100),
  `Biceps Btw has reached the highest possible total level of 2376!`,
  `Snorhax has reached 95,000,000 XP in Firemaking.`
- **Combat:** `snolpiksvin has reached combat level 100.`,
  `Nuclear Pimp has reached the highest possible combat level of 126!`,
  `Biceps Btw has completed a grandmaster combat task: Whispered.` (lowercase tier),
  `Biceps Btw has unlocked the Grandmaster tier of rewards from Combat Achievements!`
- **PvP:** `Crunch704 has defeated dahlinho and received (27,735,720 coins) worth of loot!`,
  `CyborgC7pher has been defeated by tom is bald in The Wilderness and lost (316,298 coins) worth of loot.`, and
  without loot `Latryy has been defeated by Iron TimPvm in The Wilderness. Clearly Latryy struggles with clicking.`
- **Personal bests:**
  `Smallman26 has achieved a new The Fractured Archive (team size: 3) Normal mode Overall personal best: 30:28.20`,
  and without "has" or a full stop:
  `Kroghs achieved a new personal best deep delve at the Doom of Mokhaiotl: Level 28`
- **Quests:** `alandouze has completed a quest: The Writing's on the Wall` (no full stop)
- **Clan and other:** `MindMySnipe has expelled SuckUduck from the clan.` (never "kicked"),
  `Biceps Btw has died and lost their hardcore ironman status.`,
  `Biceps Btw received a new collection log item: Viggora's chainmace (u) (1114/1717)` (no thousands separator in
  the slot count, no full stop)
- **Not filtered by anything** (only custom filters catch them): `CasperWolffU has left the clan.`,
  `Tuborg x has earned the Adamant rank!`, `Biceps Btw received a clue item: Flared trousers (3,176,869 coins).`,
  `Biceps Btw received an item: Ancient blood ornament kit`, and Leagues broadcasts without the `<img=22>` icon,
  if any (`Jern Lem has unlocked their tier 7 League relic!`).
- **Also checked by the `better-clan-broadcasts` plugin:** `has completed a quest:`, `has a funny feeling like`,
  `has been invited into the clan by`, `has completed the <Tier> <Area> diary.`,
  `To talk in your clan's channel, start each line of chat with // or /c.`
- **Not verified against a real broadcast:** pets, achievement diaries and new members (tests
  use the wording above), and a rare drop newer than 2022.

## Plugin Hub and releases

- `runelite-plugin.properties` has `build=standard`: the Hub replaces `build.gradle` and `settings.gradle` with its
  own template (RuneLite client, Lombok 1.18.30, JetBrains annotations, `--release 11`) and only packages the `main`
  source set. Tests and test dependencies are never built there, and runtime dependencies beyond RuneLite's can't
  be added without a Hub dependency-verification PR. The Hub also rejects classes newer than Java 11, classes in the
  `net.runelite` package, and the APIs in `disallowed-apis.txt` in the `runelite/plugin-hub-tooling` repo.
- The Hub rebuilds every plugin for each RuneLite release. If this plugin fails to compile, it silently stops being
  served for that client version. To diagnose, check `~/.runelite/logs/client.log` for a missing
  `Loading external plugin "guild-spam-filter"` line, or look for `guild-spam-filter` in the Hub's public list,
  `https://repo.runelite.net/plugins/manifest/<RuneLite version>_full.js` (a 4-byte signature length and the
  signature, then JSON). Then build against `latest.release`.
- The version players see comes from `version=` in `runelite-plugin.properties`. With `build=standard` the Hub
  ignores `build.gradle`'s version, and without the property it shows the first 8 characters of the commit hash.
- **Release steps:**
  1. Bump `version` in both `runelite-plugin.properties` and `build.gradle`.
  2. Merge into `master` through a pull request (`master` has a branch protection rule requiring PRs).
  3. Update the Plugin Hub through the fork `andreasx23/plugin-hub`. Keep the fork's `master` identical to
     `runelite/plugin-hub`'s: RuneLite squash-merges Hub PRs, so commits made on the fork's `master` never reach
     upstream and pile up in every later PR (it once reached 74 commits for a one-line change). For each release:
     - Sync the fork's `master` (GitHub's **Sync fork**), then create a branch from it, e.g.
       `guild-spam-filter-1.9.4`.
     - In that branch, change only `commit=` in `plugins/guild-spam-filter` to the full 40-character hash on this
       repo's `master`. Copy it after merging, since squash and rebase merges change the hash.
     - Push the branch and open the PR from it into `runelite/plugin-hub:master`. It should show 1 commit and
       1 changed file.
     - The Hub's CI builds the plugin against the current RuneLite release. Check that it passes, then delete the
       branch once RuneLite merges the PR.

## Conventions

- Allman braces, 4-space indentation, standard Java naming (camelCase methods and fields, no `_` prefixes, no
  `Enum` suffix on types).
- **Log only with `log.debug`**, never `info`, `warn` or `error`: the plugin's logs are only for `--debug`
  sessions, and the tests fail on anything higher. Use SLF4J `{}` placeholders, never string concatenation.
  Problems that silently disable a filter (see `PROBLEMS` in `FilterTestBase`) are debug lines too. Each broadcast
  is logged once as `Checking broadcast: …`, and a filter that hides it logs one
  `Hiding … (<setting name as shown in the panel>: <value>)` line with the reason. A broadcast with no `Hiding` line
  was shown, so don't add "detected" lines.
- Lowercase with `toLowerCase(Locale.ROOT)`, never plain `toLowerCase()`: the default locale is the player's
  computer's, and in Turkish `"I".toLowerCase()` is a dotless `ı`, so "Infernal" would not match a custom filter
  "infernal". Broadcast numbers use commas whatever the locale, and `readNumber` ignores every non-digit, so don't
  parse them with `NumberFormat`. `MessageHandlingTest.worksTheSameWithAnyLanguageOnThePlayersComputer` runs
  under Danish and Turkish.
- Spell names out instead of abbreviating (`personalBestMode`, not `pbMode`; `alwaysIncludedPlayerNames`, not
  `alwaysIncludedPlayerIgns`). The exceptions are the game terms the settings panel itself uses: XP, GP, PvM and PvP.
- `.idea/` is tracked. IntelliJ rewrites `.idea/compiler.xml` and `.idea/misc.xml` (Lombok processor path, Java
  language level) when it reloads the Gradle project; commit those alongside the change that caused them.
- Git runs with `core.autocrlf`, so "LF will be replaced by CRLF" warnings are expected.
