# How deduction and mystery games make clues land

Research for issue #67, input to "Which kind of discovery lands: deduce, assemble or read?" (map #58).
Design patterns only. Nothing here proposes recreating any of these games.

Sources are tagged **[dev]** (the developer's own words) or **[2nd]** (a critic, wiki or guide describing the game). Where the only source is secondary, the claim is flagged.

## TL;DR

1. **Never confirm one answer on its own.** Every game that checks answers batches the check (Obra Dinn: three fates at once; Golden Idol: a whole sentence of blanks). One-at-a-time checking turns deduction into cycling through options. Pope said so directly.
2. **Give a soft "you're close" signal.** Golden Idol added "two or fewer slots are incorrect" because all-or-nothing feedback frustrated players. It costs some difficulty and length, and they accepted that.
3. **Answers come from a closed vocabulary the player collected.** Obra Dinn's catalogue of deaths, Golden Idol's word bank, Heaven's Vault's candidate glyph meanings. Picking from a list you built is controller-friendly and stops "the right idea, the wrong spelling".
4. **Not checking at all is a valid choice.** Heaven's Vault and Her Story mostly never say "correct". Confidence comes from things lining up across many fragments. Ingold: confirming each word would have let players brute-force it.
5. **Cap what one action can reveal.** Her Story shows only five clips per search, so no single lucky query spills the plot.

## Pattern by pattern

### 1. How clues are presented

| Game | Presentation | Source |
|---|---|---|
| Obra Dinn | A frozen moment of death you can walk round, preceded by audio. Every detail is visible; nothing is hidden behind interaction. Pope: "I didn't want to hide things from the player." | [dev] [Game Developer](https://www.gamedeveloper.com/design/for-lucas-pope-i-return-of-the-obra-dinn-i-was-a-bunch-of-appealing-design-problems); [2nd] [Wikipedia](https://en.wikipedia.org/wiki/Return_of_the_Obra_Dinn) |
| Golden Idol | One static scene per case; clicking objects and people reveals text and collects key words. Scenes contain "only... the contents that were either necessary to the solution or create interesting misdirections" (Andrejs Kļaviņš). | [dev] [Game Developer](https://www.gamedeveloper.com/design/case-of-the-golden-idol) |
| Her Story | Short video clips behind a keyword search over transcripts. Barlow ran "a lot of maths" on word frequency so he could "sculpt" which words connect which clips. | [dev] [PocketGamer.biz](https://www.pocketgamer.biz/feature/62104/making-of-her-story/), [Game Developer](https://www.gamedeveloper.com/audio/road-to-the-igf-sam-barlow-s-i-her-story-i-) |
| Outer Wilds | Environmental text and "trailmarkers and some things more cryptic", avoiding "explicit signs as much as possible"; the ship log records "rumours" as a web of leads. | [dev] [Mobius blog](https://www.mobiusdigitalgames.com/blog/the-intentionality-of-wandering); [2nd] Edge review (ship log as "an ever-expanding web of rumours") |
| Heaven's Vault | Inscriptions in a constructed language whose words are built from a small set of primitives, so solving one word sheds light on others "like a crossword". | [dev] [Game Developer](https://www.gamedeveloper.com/business/road-to-the-igf-inkle-s-i-heaven-s-vault-i-); [2nd] [Emily Short](https://emshort.blog/2019/07/23/heavens-vault-inkle/) |
| Shadows of Doubt | Evidence windows styled as case files, pinned to a corkboard; strings between items show how incriminating (colour, white to red) and how reliable (width) a link is. | [dev] [DevBlog #4](https://colepowered.com/?p=33958) |

Common threads:
- **Scarcity is curated, not random.** Golden Idol cuts anything that is neither needed nor a deliberate red herring, and removed a clue in testing because it made other parts "superfluous" ([dev] [Game Developer](https://www.gamedeveloper.com/road-to-igf-2023/-the-case-of-the-golden-idol-i-used-frequent-testing-to-improve-its-mystery-solving)). Pope admits his rarer clues were "easy to overlook" and too few, so many players guessed ([dev] [Automaton interview, 2019](https://automaton-media.com/articles/interviewsjp/20190719-97599/2/), Japanese).
- **Fragments can be met in any order.** Barlow: "whatever the order you discover the pieces in, there's always a bunch of different ways to view them" ([dev] Game Developer, above). Golden Idol: "Some of these can only be figured out sequentially, but some in parallel."
- **Context does part of the work.** In Golden Idol the sentence around a blank is "not completely blank - it offers a lot of grammatical and semantic context" ([dev]).
- **Give the player somewhere to hold it.** Pope added the logbook midway through development after realising how hard it is to track 60+ people told out of order; it also became the tutorial ([dev] Automaton). Shadows of Doubt's alpha found "too much information is being presented to the player at once" ([dev] [DevBlog #25](https://colepowered.itch.io/shadows/devlog/267393/shadows-of-doubt-devblog-25-closed-alpha-conclusions)).

### 2. How the player commits an answer

- **Fill slots from a collected list.** Obra Dinn: pick a name from the crew list and a cause from a catalogue ([2nd] Wikipedia). Golden Idol: drag words you collected into blanks in a sentence. Kļaviņš: they dropped open-ended sentence building because "here is a bunch of phrases, where do you think they fit?" tested better ([dev]).
- **Choose between candidates.** Heaven's Vault splits an inscription into words and offers a few candidate meanings for each; options drop away as you learn more ([2nd] [Game Developer](https://www.gamedeveloper.com/design/how-inkle-developed-its-own-ancient-language-for-i-heaven-s-vault-i-)).
- **Free-text query, no commit.** Her Story has no answer box. The player's "answer" is the theory in their head; the game ends via a chat prompt asking whether they are finished once enough has been seen ([2nd] [Wikipedia](https://en.wikipedia.org/wiki/Her_Story_(video_game))).
- **Go there and act on it.** Outer Wilds has no answer entry; understanding is shown by doing something you could not have done without it (knowledge as progression, [dev] Beachum: "the sole purpose of exploration is to answer questions about the world you're in", [Game Developer](https://www.gamedeveloper.com/design/road-to-the-igf-alex-beachum-s-i-outer-wilds-i-)).
- **File a case.** Shadows of Doubt has a Resolve screen where each objective takes a piece of evidence ([2nd] player guide only; no developer source found).

### 3. How the game confirms it

- **Batched confirmation with ceremony.** Obra Dinn confirms fates three at a time (two at a time at the very end) ([dev] Automaton; [2nd] Wikipedia).
- **Partial-credit signal.** Golden Idol: early builds said only correct or incorrect, which frustrated players on bigger scenes, so they added smaller intermediate puzzles (e.g. naming people) and the "two or fewer slots are incorrect" indicator. Kļaviņš: "this reduced the difficulty and length of the game", a trade they took ([dev] [Game Developer](https://www.gamedeveloper.com/design/case-of-the-golden-idol)).
- **Confirmation by consistency.** Heaven's Vault does not mark a word right on first use; reviewers report a word is confirmed once it reads correctly in a second context, and Aliya will sometimes swap out a guess that "definitely looks wrong" ([2nd] [Thinky Games](https://thinkygames.com/games/heavens-vault/), [Wireframe](https://wireframe.raspberrypi.com/articles/heaven's-vault-review); no developer source for the exact rule).
- **The world reacts instead of a tick.** Heaven's Vault's dialogue responds to the player's own translation: "ideally, you never get a response that doesn't make sense" (Ingold, [dev]). Outer Wilds confirms by the thing working when you get there.
- **No confirmation.** Her Story never tells you the theory is right ([dev] Barlow on ambiguity: "When a player's imagination adds the detail, the story becomes a lot more powerful", [Game Developer](https://www.gamedeveloper.com/design/-powerful-stories-require-ambiguity-a-story-about-i-her-story-i-)).

The aim, in Kļaviņš's words, is the moment when "players would suddenly get an insight with a loud 'Aha!'" ([dev]). Confirmation exists to stamp that moment, not to grade it.

### 4. How it prevents brute-forcing

- **Batch the check.** Pope: "If results were revealed immediately, players could enter answers in order until correct" and "as soon as people get stuck, they try to cheat." A friend talked him out of pairs: "it has to be three." His claim: with threes, filling blanks by guessing is harder than solving properly ([dev] Automaton, translated).
- **Don't check at all.** Ingold: confirming translations meant "players would have brute-forced them, and never looked at the construction of each word" ([dev] [Game Developer](https://www.gamedeveloper.com/business/road-to-the-igf-inkle-s-i-heaven-s-vault-i-)).
- **Cap what one try yields.** Her Story shows only the first five clips (oldest first) per search, pushing players to specific names and places ([2nd] [BFI](https://www.bfi.org.uk/features/her-story-10-years), [PocketGamer.biz](https://www.pocketgamer.biz/feature/62104/making-of-her-story/)). Barlow also noted a quarter of players watched every clip anyway ([2nd] PC Gamer, via search; not read in full).
- **Accept some leakage.** Golden Idol's team admit that once slots can't each be validated, "an option to brute force solutions appears"; they softened rather than sealed it ([dev]). Pope admits many players guessed their way through crew names ([dev]).

### 5. How it handles being wrong

- **Silent wrong.** Obra Dinn and Golden Idol never say which answer is wrong; you just don't get the batch. Nothing is lost; you revise and resubmit.
- **Wrong is fiction, not failure.** Ingold: "We're not at school here! We're not filling in an exam!" and "you can't ever know if you've interpreted a find, or a culture, correctly" ([dev] [TheSixthAxis](https://www.thesixthaxis.com/2018/04/27/interview-talking-with-inkles-about-deciphering-ancient-language-in-heavens-vault/), Game Developer). Wrong translations still feed dialogue and can be corrected later.
- **Wrong as a nudge.** Golden Idol's "two or fewer" turns a fail into a warmer/colder hint.
- **Death and reset, knowledge kept.** Outer Wilds resets the world but not what you know; Beachum frames peril as what keeps exploration from feeling passive ([dev]). Not a cosy fit.

## Fit with Deadcast's three discovery modes

| Mode | Patterns that suit it | Watch out for |
|---|---|---|
| **Deduce** (fill in, game checks) | Closed word bank built from what was fished; several slots checked together; a "close" signal (e.g. one or two wrong); small intermediate checks before the big one; silent wrong with free retry. | Too few slots per check and it becomes cycling. One-slot mysteries need the check batched with other slots or not checked at all. |
| **Assemble** (fragments into a whole) | Order-independent fragments (Her Story); batched confirmation when a section is complete; consistency as confirmation (a fragment is "confirmed" when it fits two neighbours). | If fragments only fit one way, snapping is the brute force. Shape or slot cues must not give the answer away. |
| **Read** (words hidden in hex) | Heaven's Vault-style: the player's reading is accepted, confirmed later by recurrence in another dump; the world responds to what they read. Primitives that recur (a hex pattern meaning the same thing in several places) give the crossword effect. | Scanning a grid with a cursor can be brute-forced by selecting everything. Cap or cost selections, or only reward words the player can then use. |

## Controller on a TV

- **Pick from lists, don't type.** Every answer UI here that works without a keyboard picks from a finite, player-collected set (Obra Dinn catalogue, Golden Idol word bank, Heaven's Vault candidates). Her Story's free-text search is the one pattern that does not travel.
- **Drag is awkward on pads.** A review of The Rise of the Golden Idol on Switch reports interface bugs with Joy-Cons that did not occur with touch ([2nd], via search; not read in full). Prefer "select slot, then select word" over dragging.
- **Keep the word bank short and legible at distance.** Golden Idol's scene-limited vocabulary keeps lists manageable; at TV distance that matters more.
- **A notebook screen is not optional.** Pope added his logbook mid-development because players lost track; Shadows of Doubt's alpha hit information overload. One persistent screen holding what the player has caught does that job.

## Gaps

- No developer source found for Shadows of Doubt's Resolve screen or wrong-answer handling, or for Heaven's Vault's exact confirmation rule.
- No GDC talk transcript read in full (Outer Wilds talks by Alex and Kelsey Beachum are on the GDC Vault, video only).
- The Pope interview is Japanese; quotes above are translations.
