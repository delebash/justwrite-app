---
lede: The editor, view modes, AI rewrites
---
# Writing

This is the heart of JustWrite — the dashboard that tells you where you are, the chapter list, the editor itself, and the AI tools that sit inside it. If you only ever read one page of this guide, make it this one.

---

## Home

**Home** is your daily landing page. The sidebar's Manuscript section has a Home item; click it whenever you sit down to write.

What you see at the top:

- **Your manuscript's title** — click to rename inline.
- **A progress ring** — what fraction of your word goal you've hit. The goal is set in **Settings → Project → Goals**.
- **A chapter-status bar** — a horizontal bar showing the proportion of your chapters that are Done, in Revise, in Draft, or still To-do. The deadline you set in Settings appears as a clickable link.
- **Resume writing** — a card that surfaces the chapter you worked on today (or your last-open chapter as a fallback). Click the button to jump straight back into the editor at the right scene.
- **Previously on your novel** — an AI-written orientation paragraph that helps you re-enter the story after time away. See below.

Below those:

- **Today's session** — words written today with a bar toward your **daily target** (Settings → Project; 0 hides it), current writing streak, last 14 days total, and a 14-square activity heatmap. The card has a **Wrap up session** button that generates an end-of-day AI recap — see below.
- **The fortnight** — a 14-day sparkline of your daily word counts.
- **Cadence** — a bar chart of your average word count by day of the week. Your best day is highlighted in gold.
- **Narrative strands** — a row per strand with a progress bar showing how many chapters that strand appears in.

**Why this matters for a writer.** The cadence chart often reveals something surprising — that you actually write more on Sundays than on weekdays, for example, or that your Mondays are wasted. Use that information to plan your week. The strand bars are a quick visual check that your subplots are distributed evenly through the book; if one strand has zero chapters for the last quarter of the book, that's a red flag worth investigating.

### "Previously on your novel"

> *"I closed the laptop two weeks ago mid-chapter. I can't remember what I was building toward, who's mad at whom, or which threads I left dangling."*

When you return to a novel after a break — even a short one — there's a re-entry tax. The story is no longer warm in your head; you have to reload it before you can write. This card hands you that reload, automatically.

When you open Home, JustWrite generates a 150–250 word **briefing** addressed to you ("You left off in the middle of the rooftop confrontation. Elena still suspects Marcus…"). It's grounded in real project state — the chapter you last wrote in, the closing passage of that chapter, your active characters, your open narrative strands, and any **Loose thread** or **TODO** markers in the surrounding chapters. It ends with one concrete next-action suggestion: a scene to write, a thread to pay off, a decision to make.

**How it behaves:**

- **It only runs when there's something to brief on.** A brand-new project with no writing yet doesn't show the card. With no AI provider configured, the card says so instead of writing a briefing.
- **It caches for the day.** The first time you open Home, the briefing is generated and saved. Same-day reloads reuse the cached prose — no repeat AI charges. The cache refreshes automatically the next day, or whenever you write in a different chapter.
- **Dismiss hides it until tomorrow.** Click the **×** in the top-right corner if you don't want the card today. It comes back the next day.
- **Regenerate** asks for a fresh briefing right now — useful if the first one missed the mark or if you've made progress since.
- **Click the meta line** ("3 days ago · Chapter 7 — The rooftop") to jump straight into that chapter.

**Why a writer would use it.** Most writers re-orient by scrolling back and re-reading the last chapter, which is slow and easy to skip on a busy day. A two-paragraph briefing closes the gap in about 20 seconds and explicitly names what's at stake and what's open — including the threads you'd planted and forgotten about. It also catches your own **Loose thread** pins from previous sessions, so the markers you dropped in the heat of drafting actually come back to you when you sit down to write.

The model used is whichever provider you've assigned to **Resume briefing** on the AI Settings page → Routing by feature (or the default preset if none is assigned). The footer of the card names it.

### "Wrap up session" — end-of-day recap

> *"I closed the laptop in the middle of a scene and tomorrow I'll forget half of what I just set up — the foreshadowing, the small promises, the decisions I almost made."*

The mirror image of the resume briefing. Where "Previously on your novel" looks back at where you left off, **Wrap up session** looks at what you just did and helps you hand it off cleanly to tomorrow.

Click **Wrap up session** on the **Today's session** card, then **Generate session recap** (the dialog waits, so you can change the model in its chip first). JustWrite generates a 150–300 word AI recap of today's writing addressed to you ("You wrapped up the rooftop confrontation. Elena chose to keep the locket secret…") and a list of **open threads** — verbatim snippets from today's prose that look like setup-without-payoff.

**For each open thread you can click "Pin"** to drop a **Loose thread** marker directly into the chapter at the exact phrase the AI quoted. The phrase becomes a coloured dotted underline; clicking it later opens the marker popover for editing or resolving. **Pin all** drops markers on every unmarked thread at once. Threads whose snippet can't be located in current prose (because you've since edited that passage) show **Not found** instead of a button.

The recap also persists. Tomorrow's **Previously on your novel** card folds your own wrap-up note into its briefing context, so the AI orienting you back into the story has access to the exact framing you used at the end of the previous session. The two features form a session loop — wrap up at night, get oriented in the morning, with your own words carrying the thread.

**How it behaves:**

- **Eligibility.** The button only enables when you've written at least one word today. Pure-reading days don't have a recap.
- **Caches for the day.** Once generated, today's recap is saved on the project. Re-opening the modal reads from cache; **Regenerate** asks for a fresh pass.
- **Persists across sessions.** Recaps are stored per-day and don't roll back when you undo prose changes — they're append-only by design.
- **Discard recap** in the footer wipes today's saved recap if it missed the mark or you don't want it folded into tomorrow's briefing.
- **Routable** as **Session recap** on the AI Settings page → Routing by feature. A small, fast local model is plenty here.

**Why a writer would use it.** The pieces you forget overnight are exactly the ones you should remember — the throwaway line that's actually a setup, the decision you almost-made-but-deferred, the character moment that didn't get its reaction. The recap catches these and converts them into manuscript-anchored markers so tomorrow's draft inherits the throughline you built today, rather than restarting from scratch.

---

## Chapters

The **Chapters** view is the main writing surface. Open it from the sidebar, or jump straight in from Home's Resume button.

### The view modes

A segmented toggle at the top of the page switches between three modes. They show the same chapter; only the lens changes.

- **Edit** — the writing surface. The default. Inside Edit, with no scene open, the **Card view** button switches the scene-by-scene editor to a corkboard where each scene appears as a card with its **Summary** (or, without one, a small prose excerpt); drag cards to reorder scenes within the chapter. **List view** switches back.
- **Outline** — a tree view of every Part, Chapter, and Scene in your manuscript. Inline-editable titles. Move parts with the row arrows. Click any chapter to open it in Edit mode.
- **Read** — a clean read-only view, no editor chrome. Two sub-scopes: **Chapter** (one chapter at a time with Previous/Next) and **Whole book** (the entire manuscript in one continuous scroll, with the sidebar tracking what scene is visible).

**Why a writer would care.** Outline is your planning lens — sketch chapter and scene titles before you write anything. The Cards style inside Edit is your restructuring lens — physically arrange the order of scenes inside a chapter. Read is your reviewing lens — see what your prose actually sounds like without the formatting clutter. Most writers default to Edit and dip into the others as needed.

An **Ask the book** button sits at the start of the chapter header's action row in all three modes. Click it and the chat panel opens with the question prefilled to the current chapter ("Tell me about chapter 12 — '…'"). Useful for mid-revision questions like "what foreshadowing have I already laid in this chapter?" or "summarise what just happened" without leaving the editor. The same button is available everywhere — the **Chat** icon in the title bar is the global entry, `Ctrl/⌘ + J` toggles the panel from anywhere.

### The Outline tree

In Outline mode you can:

- Inline-rename any Part, Chapter, or Scene by clicking on its title.
- Reorder Parts with up/down controls.
- Move a chapter from one Part to another with a dropdown.
- Add a new Part, Chapter, or Scene with `+` buttons — it appears at once with its name ready to type over (a scene's title is optional).
- Click any chapter to open it in Edit mode.

### Splitting a chapter

> *"This chapter ballooned to 8,000 words while I wasn't paying attention. I need to break it in two without losing the scenes."*

If you imported a long single-blob document, or you wrote a chapter that is now too long, the scene strip has a **Split here** button. Place your cursor where you want the split and click it: the new chapter that comes after opens with its title selected, ready to type. The split happens cleanly; both halves keep their scenes.

---

## The editor

When you click into a chapter, you see the editor: a TipTap-powered rich-text writing surface with a full toolbar.

### Toolbar buttons

From left to right (on a narrow window the toolbar wraps onto more rows):

- **Undo / Redo**
- **Copy / Cut / Paste** — in a browser at a plain `http://` address (another computer on your network), the browser won't let the **Paste** button read the clipboard; it says so, and **Ctrl+V** (**⌘V** on a Mac) pastes as always. A paste keeps its formatting, except black text (a Google Doc's or Word's), which takes the page's ink, so it shows in dark mode too
- **Bold, Italic, Underline, Strikethrough, Superscript, Subscript**
- **Highlight** — multi-colour text highlighting
- **Text colour** — each highlight and text colour has a light and a dark version, so it reads in either mode
- **Font size** — decrease / increase (**A−** / **A+**)
- **Clear formatting**
- **Blockquote, Bullet list, Numbered list, Checklist**
- **Alignment** — left / centre / right / justify
- **Heading levels** (H1 / H2 / H3) — for non-chapter headings inside your prose
- **Link**
- **Image insert** — embed an image inline
- **Table**
- **New scene boundary** (only visible in continuous-chapter mode) — inserts a divider between scenes
- **Inline comment** — attach a private note to selected text; the marked text is visually distinguished and clicking it shows the note in a popover. The arrows beside it step to the previous / next comment
- **Drop marker** (the pin) — see **Dropping markers while you write** below; its arrows step between markers
- **Find / Replace bar** — search within this chapter
- **Focus mode** — distraction-free full-screen writing
- **Writing settings** (the gear) — for every book: font, size, indent, line and paragraph spacing, spell check, and what the editor highlights (see **Prose highlights** below)
- **Print**

### The bubble menu

Select any text and a small floating menu appears next to your selection with the formatting palette — bold, italic, underline, text colour, font size, link, comment. The bubble is formatting only; the AI actions live in the scene strip's **AI** dropdown (see below) and the editor's right-click menu, so they're one click away even when you don't have a selection yet.

### Prose highlights

**Writing settings** can mark three of Analysis' lists as you write: **filter words** (*saw*, *felt*, *noticed* — words that can put the narrator between the reader and the scene), **adverbs** (*-ly* words, with common non-adverbs like *only* left out) and **AI-tell phrases** (the AI-tell scan's list). Each gets its own underline — gold, blue, orange — and hovering a marked word says why it's marked. They're off until you turn them on and never change your text. The lists are English, so they mark English books only: the book's language is **Book language** in Settings → Project.

**Highlight repeated words** marks a word you use again too soon — *"The lantern swung; the lantern died"* — with a green underline on each use. "Too soon" is the setting under it, **within 50 words** to start (about three sentences); change the number to look closer or further. It looks within a paragraph, counts the same form only (*walk* and *walked* are different words), and leaves out the words every page needs — the small ones and the commonest verbs (*the*, *she*, *was*, *said*, *went*, *didn't*…) — and your story bible's names, which you'll repeat on purpose. Like the other three, it marks English books only.

### Spelling

With **Spell check** on (Writing settings), misspelled words get the usual red underline — but never the names in your story bible: every character's name and alias, every location, object and group is left alone, so *Cael* and *Threnn* aren't flagged as typos. In the desktop app the spellchecker checks in your book's language (**Book language** in Settings → Project) and in the language of JustWrite's screens, when your computer has them; in a browser tab it uses the browser's own languages.

For suggestions, right-click in the text: the last item of the editor's menu, **Show browser menu (spell check)**, makes your next right-click the spelling menu — its suggestions, **Add to dictionary**, and cut, copy and paste. In the desktop app this menu is JustWrite's own; in a browser tab it's the browser's.

The names are left alone in the editor only. In the plain boxes outside it — a character's fields, a scene's notes — the spellchecker doesn't know them, so an unusual name gets the red underline there. Right-click it and choose **Add to dictionary** to teach it the name. On Windows and macOS that word goes into your computer's own dictionary, which other programs share; JustWrite never adds words there by itself.

### Dictation

To talk instead of type, use your computer's own dictation: it types into the editor as a keyboard would. On Windows press **Win+H**; on a Mac press the Dictation key or the shortcut set in System Settings → Keyboard → Dictation; on a phone, tap the microphone on the keyboard. JustWrite has no dictation of its own.

### `@`-mentions

> *"I typed a character's name in chapter 12. Three chapters later I've forgotten whether I spelled it consistently — and I can't find all the places she appears."*

Type **`@`** anywhere in the editor and a picker appears. Search across your entire Story Bible — characters, locations, objects, groups. Pick one to insert a linked mention.

A mention is more than text: it tells the rest of the app that this entity appears in this scene. Open the character's page later and you'll see every scene they were mentioned in, with the surrounding prose as a snippet.

### Inline comments

> *"I want to flag this paragraph as 'rewrite this' without stopping to open a note — I'm in the middle of a sentence."*

Highlight any text and click the comment button (or use the bubble menu). Type your note. The text is now visually marked; click it later to read the note. Comments are private — they never appear in exports.

Use comments for notes-to-self ("rewrite this passage"), questions you want to come back to ("verify the timeline here"), or research reminders ("look up Victorian medical practice").

### Continuous-chapter mode

> *"I don't think in scenes. My chapter is one long flow and the scene-by-scene view keeps interrupting me."*

By default the editor shows one scene at a time. The **Continuous** toggle stitches every scene in the current chapter together into one document with visible dividers between scenes. Useful when:

- You think in flowing chapters rather than discrete scenes.
- You want to read or revise a whole chapter top-to-bottom without clicking between scenes.
- You want to merge two scenes (delete the boundary) or split one (insert a new boundary mid-scene).

The **New scene** toolbar button (or Ctrl/⌘ + Shift + Enter) inserts a boundary at the cursor.

### The scene strip

Above the editor, a thin bar shows scene-level controls. From left to right:

- **Previous / Next scene** navigation
- The current scene number and status, colour-coded
- **[AI]** — opens the AI dropdown (Rewrite, Expand, Tighten, Continue, Line edits — see below)
- **Status** select — the scene's status (To-do / Draft / Revise / Done, or whatever you've configured)
- **Split here** — splits the chapter at the cursor; the active scene stays with the original chapter and the rest becomes a new chapter
- **Notes** — opens a scene-focused notes view (just this scene's pinned notes; for the whole-chapter list use the chapter bar's Notes button, described below)
- **Links** — see below
- **+ New scene** — adds a scene to the current chapter (the primary action)
- **Delete scene** — only enabled if there's more than one scene in the chapter

The chapter bar above it holds the chapter-level controls: the **Continuous** toggle and previous/next chapter always, and when no scene is open, **Card view**, the chapter's Status, **Versions**, **Critique**, **Multi-reader panel**, chapter **Notes**, **New chapter**, and **Delete chapter**.

### The Links panel

> *"I wrote a scene with three characters and a location but I have no way to find it later except scrolling — nothing in the app knows they were in this scene."*

Click **Links** on the scene strip to open a modal that records the connective tissue for this scene:

- **Summary** — what happens in the scene and what changes, in a sentence or two: your plan for it. The chapter's **Cards** show it in place of the prose's opening lines, and the AI writing actions read it with the scene. **Summarize this scene** drafts it from the scene's prose; you see the draft beside what's there, edit it, and **Apply** — nothing is saved before, and one Ctrl/⌘ + Z takes it back.
- **POV perspective** — six options from first-person through omniscient
- **POV character** — whose eyes the scene is seen through, or **None**. Picking a character also adds them to the scene's characters. The AI writing actions are told who it is, and Analysis' **POV balance** adds up each POV character's words
- **Characters present** — main and secondary; you can create a new character right here without leaving the scene
- **Locations** — same; inline-create supported
- **Objects** — same
- **When** — when the scene happens: a date and time, picked from a calendar
- **Narrative strands** — which threads this scene belongs to

**Why a writer would bother.** The Links panel is what makes the rest of the app intelligent. Search uses it to find scenes by character or strand. The Strands view shows you which scenes each strand touches. The Cast Presence heatmap in Analysis is built from it. The Relations graph uses it to draw edges. Filling it in is a five-second job per scene; the payoff is everywhere.

### Word and character count

The footer of the editor shows live word and character counts for the active scene (or the whole chapter in continuous mode), updating on every keystroke.

### Find and replace

The **Find / Replace** bar in the toolbar searches within the current chapter and highlights matches as you type. For project-wide replace (renaming a character across the entire book, for example), press **Ctrl/⌘ + Shift + F**, or open Search and click **Replace**.

### Dropping markers while you write

> *"I'm mid-sentence and I just noticed the timeline is wrong here. I don't want to stop drafting — I just need to mark it and keep going."*

The pin icon in the toolbar (or **Alt + M**) drops a marker — a category-tagged pin attached to a span of prose. Use it for "fix later", "verify this fact", "weak prose", "loose thread", and similar notes you don't want to stop drafting to address. The marker shows as a coloured dotted underline; clicking it opens an edit popover where you can change the category, edit the label, or resolve (remove) it.

Markers are the third annotation layer (after Comments and Notes) and they have a specific job: they're the lightweight "drop a pin and keep writing" surface, plus a manuscript-wide timeline view in revision. See the [Markers](markers.md) page for the full workflow.

---

## AI writing actions

If you have an AI provider configured (see [AI providers](ai-providers.md)), the scene strip's **[AI]** dropdown holds a row of AI actions. None of these are required, and they all show you the result as a coloured diff that you accept or reject line-by-line — your prose is never silently overwritten.

### Three variations — see the space before picking

> *"The AI rewrote the paragraph and it's fine. But I have no idea if there's a better version of that paragraph one click away. I just took the one it gave me."*

By default every AI dropdown action returns one result. **Three-alternative streaming** is an opt-in mode that runs three parallel streams instead — same prompt, different temperatures (more conservative ↔ more inventive). The three columns stream live side-by-side; you click **Use this** on whichever reads best and the other two are discarded.

There are two ways to turn it on:

- **AI Settings page → Writing AI tab → Three-alternative streaming.** A single toggle: *"Show 3 variations on every AI action."* Off by default. When on, every Rewrite / Expand / Tighten / Continue / Describe / line edit / Continue-with-direction / Rewrite-with-direction / Write dialogue opens the three-column modal automatically.
- **Shift-click any AI dropdown item.** Per-call opt-in regardless of the toggle. When you trust the prose for most actions but want to see the space on one tough paragraph, shift-click is the escape hatch.

**Why the opt-in.** Variations mode triples the token cost on cloud providers. The toggle lets you choose cost vs. choice once and forget it; the shift-click lets you make the choice case by case. There's no surprise bills surface — the dashboard's Usage page records all three streams independently so the cost is honest.

**Why a writer would use it.** The single most under-used pattern in AI-assisted writing. Picking from three forces you to read the *space* of possible rewrites instead of accepting whatever the model gave you first. Writers who form the habit consistently report cleaner prose; writers who don't, don't notice they're missing it. Try it as the default for a week before deciding whether to keep it on.

The chosen column threads back into the existing accept/reject AI-diff machinery — same UX you use for single-stream results.

### Story context — the AI knows the scene

> *"Continue wrote three good paragraphs — about a character who died in chapter four, in a city the book has never been to."*

**Rewrite, Expand, Tighten, Continue, Describe, Rewrite with direction…, Continue with direction…** and **Write dialogue…** read more than your passage. They're also sent the scene's story context: your premise, genre, world rules, Setting and main cast, then what the scene's **Links** panel ties to it — its point of view, its Summary, the strand beats pinned to it, its notes, the story-bible entries of its characters, places and objects — and how the previous scene ends. Link a character to the scene and the AI knows who they are; leave a scene unlinked and it still runs, on the book's frame and your passage. In continuous-chapter mode it's the scene your cursor is in.

While an action runs, the line under the progress strip names what was sent — **Context:** Premise · Genre · Main cast · Mira · Previous scene. Anything marked **Exclude from AI** is never sent.

**Line edits don't get it.** They rework the style of the text you give them, and the story doesn't change a passive-voice fix — on a local model the extra notes would only cost time.

**AI Settings page → Writing AI tab → Story context** sets how much of the model's context window those notes may take; a crowded scene sends its first pieces — the book's frame first — until that share is used. See [The AI features](ai-features.md#story-context).

### Match my voice — the voice canon

> *"The AI rewrites the scene technically correctly, but it doesn't sound like me."*

JustWrite has a project-level setting called the **voice canon** — a small list of your own chapters that represent how you write at your best. Once you've nominated a few, every Rewrite / Expand / Tighten / Continue / Describe / line-edit pass automatically injects a sample from those chapters plus a measured style summary into the model's instructions. The result matches your sentence rhythm, dialogue ratio, register, and POV distance instead of defaulting to generic LLM prose.

Set it on the **AI Settings page → Writing AI tab → Voice canon**. The picker shows every chapter with prose; tick two or three middle-of-book chapters that read like your voice at its strongest. The settings panel shows the measured style summary it'll inject ("Average sentence ~14 words. Dialogue ~32%. Low filter-word density.") plus a collapsible preview of the full block. Clear or re-pick at any time; the change applies to the next AI action.

**Why a writer would use it.** Surface-level style mimicry is the single most reliable lever to make AI prose stop feeling like AI prose. The model has no innate sense of "your voice" — it has to infer it from the prose you put in front of it. Two pages of your own writing in the system prompt closes most of the gap. Best ship after a complete draft, when you know which chapters you're proud of; less useful in early drafting when your own voice is still settling.



The dropdown groups actions by what they operate on, so you can tell at a glance whether you need to highlight text first:

- **Selection only** — Rewrite, Rewrite with direction…, Expand, Describe, and Research feel…. Greyed out until you select text in the editor.
- **Selection or whole scene** — Tighten. Runs on the selection if you have one, on the entire scene otherwise.
- **From the cursor** — Draft from plan (in a book with AI scene drafting on), Continue, Continue with direction…, Write dialogue…, Unstuck, Next plot beats, and Plot twists. Generate the next paragraphs from wherever the cursor sits; the last three offer ideas to pick from first.
- **Line edits** — surgical, single-issue revisions (Show don't tell, Filter words, Dialogue tags, Sensory grounding, etc.) that run on the selection, or on the whole scene if nothing is selected.

### Whole-passage actions

- **Rewrite** — same meaning, different prose. Useful when you know the scene works but the wording feels stale. *Selection only* — select the whole scene to rewrite it wholesale, or shift-click any AI action for three side-by-side variations to compare.
- **Rewrite with direction…** — same as Rewrite, but you say how first. See below.
- **Expand** — adds sensory detail, interiority, small physical actions. Roughly doubles the length. *Selection only.*
- **Describe** — additive. Treats the highlighted text as a *subject* (a place, person, object, or moment) and writes 1–2 paragraphs of fresh sensory prose **about** it, inserted right after the selection. The original passage stays untouched. Use it when you've named something but haven't brought it to life on the page — highlight "the old market" and get 200 words of sights, smells, and textures dropped in after. *Selection only.*
- **Research feel…** — Describe's structured sibling. Returns a research pack of short concrete sensory phrases the writer browses and selectively drops in. See below.
- **Tighten** — strips filler. Comes back shorter. *Selection or whole scene* — runs on the highlighted text, or the entire scene if nothing is selected.
- **Continue** — generates the next 2–4 paragraphs from the cursor. Useful when you're stuck. *No selection needed.*
- **Continue with direction…** — same as Continue, but you give it a one-line instruction first. See below.
- **Write dialogue…** — an exchange at the cursor between the scene's characters, in their voices. See below.
- **Unstuck — five ways out** — opens a diagnostic modal with five distinct moves the scene could take from here. See below.
- **Next plot beats** and **Plot twists** — Brainstorm's plot ideas from where your prose ends, read with your book and this scene (its Summary, who and what it links, how the previous scene ends). They open on Brainstorm's panel: type a seed prompt to steer them, or leave it empty, and press **Generate**. **Write this** on one drafts the next 2–4 paragraphs in that direction, as Unstuck's does; **More like these** asks for more like the ones you thumbed up. They run on **Brainstorm** on the AI Settings page → Routing by feature.

### Research feel — sensory research pack

> *"I'm writing a Victorian tannery scene and have no clue what it smells / sounds / feels like."*

Describe gives you a paragraph of polished prose about a subject. **Research feel** gives you the *materials* for that paragraph — a structured pack of short sensory phrases across eight categories that you pick from and stack to taste.

Highlight a subject (a place, an object, a moment, an experience) — anything you'd type into a search engine if a search engine could read your scene. Click **Research feel…** in the AI dropdown. JustWrite asks the model for a research pack and shows it as a grid:

- **Smell** — what it smells of, specific and sometimes unpleasant
- **Sound** — background and foreground noise; what the ear actually catches
- **Touch** — surfaces, weight, fabric and air against skin
- **Temperature** — heat, cold, drafts, the body's response
- **Taste** — the mouth as a sense organ (often empty for non-edible subjects)
- **Movement** — bodies in motion, how the space is navigated, what's happening
- **Social** — who is here, what they're doing, the codes they speak in
- **Period detail** — period- or setting-specific texture a modern reader wouldn't know

Each entry is a short concrete phrase, not a finished sentence. Click any phrase to drop it into your manuscript at the end of the selection — additive, your original prose stays untouched. The button turns green to show what you've taken; the rest stays in the modal for browsing. **Regenerate** asks for a fresh pack.

**Why a writer would use it.** Writers under-write smell, sound, touch, and temperature reliably — visual detail comes easy; the other four senses don't. Getting fifteen specific sensory phrases per subject in twenty seconds, then picking three that fit, materially improves prose. The taste and period-detail categories often surprise — they catch things you would not have thought to research.

**The trick is to highlight a SPECIFIC subject**, not a vague one. "The market" produces generic results; "the fish market on a hot July afternoon" produces ones you'd actually want to use. Include the period or modifier in your selection.

**Routable** as **Research feel** on the AI Settings page → Routing by feature. Doesn't need a heavy model — the task is research, not reasoning. A fast local model is usually fine.

### Continue with direction

> *"I know roughly what happens next; I want a 200-word draft I can shape."*

Plain Continue writes whatever it thinks should come next. That works when you're truly stuck, but most of the time you actually know the next beat — you just don't feel like writing it cold. **Continue with direction** is the answer.

Click **Continue with direction…** in the AI dropdown. A small prompt asks for one sentence: "Elena confronts Marcus but he deflects with charm." JustWrite drafts the next 2–4 paragraphs honouring that direction while matching the voice, tense, and POV of what came before. The result lands as an accept/reject diff like any other AI change.

**Why a writer would use it.** This is the single most-used AI feature in working tools like Sudowrite and NovelCrafter because it sits in the sweet spot between dictation (too constrained) and improvisation (too unmoored). You stay the author — the instruction is yours — but you don't have to sit through the friction of actually typing the paragraph. Use it as a momentum tool: type a direction, accept what comes back as a starting point, revise on top of it.

**Routes through the same engine as Unstuck's Write-this buttons** (guidedContinue under the hood). The model used is whichever provider you've pinned for **Writer actions** on the AI Settings page → Routing by feature.

### Rewrite with direction

> *"The paragraph is right, but she's too warm in it. I don't want it different — I want it colder."*

Plain Rewrite decides for itself how to improve a passage. **Rewrite with direction…** asks you first. Select the text, choose it in the AI dropdown, and say in one sentence how it should change — "make her colder — she's already decided", "cut it to the bone", "let him lie in this paragraph". The rewrite keeps the meaning, voice, tense and point of view except where your direction changes them, and lands as an accept/reject diff. Shift-click it for three variations.

### Write dialogue

> *"I know what they argue about. I can't hear how they'd say it."*

Put the cursor where the exchange should start, choose **Write dialogue…** in the AI dropdown, and say what it's about — "Nettle presses Cael about the token; Cael deflects". Name who speaks if it matters. JustWrite writes the exchange from the cursor: mostly dialogue, with brief beats of action between the lines, in the tense and point of view of what came before. It lands as an accept/reject diff like Continue.

**Who speaks, and how.** The voices come from the story context: the characters linked to the scene in its **Links** panel, with what their sheets say about how they talk — register, vocabulary, speech tics, sample lines. The more of a character's **Voice** section you've filled, the more they sound like themselves; a character who isn't linked to the scene isn't in the context, so link them first. See [Story context](#story-context--the-ai-knows-the-scene).

### Draft from plan — a scene from its Summary

> *"I know what this scene has to do. I want a first draft of it to push against."*

**Draft from plan** writes a scene from its plan: the **Summary** in the scene's **Links** panel, read with the story context (the book, the scene's characters, places and objects, how the previous scene ends). In an empty scene a **Draft from plan** button sits above the page; in a scene you've started, it's the first item under **From the cursor** in the AI dropdown and drafts from the cursor to the scene's end, matching the voice, tense and POV of what came before. Without a Summary there's no plan — the item says so. It lands as an accept/reject diff like Continue; shift-click (or the variations switch) gives three drafts to pick from.

**It's off until you turn it on, per book:** **Settings → Project → AI scene drafting**. One book can stay entirely yours while another uses drafting. It runs on its own row on the AI Settings page → Routing by feature, **Scene drafting**, so you can send it to a larger or online model while the other writer actions stay local.

### AI-written text — the AI's words, marked

Text the AI writes — Draft from plan, Continue, Continue with direction…, Write dialogue…, Expand, Describe, an idea's Write this, a drafted document — keeps a mark once you accept it, shown in its own violet ink. AI edits of your own words (Rewrite, Tighten, the line edits, Rewrite with direction…) aren't marked, unless they rewrite text that already was.

- **It stays true as you revise.** Words you type — inside an AI passage too — are yours and lose the colour; the AI's words around them keep it. Deleting AI words removes them; copying and pasting AI text keeps its mark; Undo brings it back.
- **Mark as mine** (AI dropdown → **Clean up**) clears the mark from the selection, or from the whole scene when nothing is selected — for passages you've made your own without retyping them.
- **Highlight AI-written text** in the editor's **Writing settings** turns the colour off; the marks stay.
- **Settings → Project** shows how many of the book's words the AI wrote and are still there — the record you'll want if a publisher asks. **By chapter** under it lists each chapter that has some, with its share of the chapter, and **Copy as text** puts that list on the clipboard to paste into a form. It counts what is still marked, not a history: Mark as mine clears a mark. Read mode and every export show plain text.

### Unstuck — five ways out

> *"I don't even know why I'm stuck. Just give me options."*

**Continue** writes for you. **Unstuck** writes nothing — it diagnoses. When you can feel the scene has stalled but can't see where to push it next, this is the right tool to reach for.

Click **Unstuck — five ways out** in the AI dropdown. JustWrite sends the prose leading up to your cursor to the model and asks for **five distinct moves** — one each from these categories:

- **Goal shift** — the POV character's goal changes mid-scene (they wanted X; now they want Y)
- **Interrupt** — someone or something interrupts the current action
- **Setting** — the scene moves to a different place, or the setting itself shifts (weather, lights, time of day)
- **Reveal** — surface something the POV character doesn't yet know
- **Time cut** — cut to a different moment (later, earlier, or elsewhere)

The model returns five cards — one per category — each with a short headline and a 1–2 sentence direction. The categories are constraints, not suggestions, so you really do get five different shapes of move, not five variations of the same idea.

**Each card has a Write this button.** Click it and JustWrite drafts the next 2–4 paragraphs using that direction (through Continue with direction — your pick is the direction, word for word). The result lands in the editor as a coloured diff you can accept or reject like any other AI change.

**Regenerate** in the modal footer asks for a fresh five if none landed. The modal is dismissible at any time.

**Why a writer would use it.** The hard part of being stuck isn't picking between known options — it's that you can't see what the options ARE. The five-category constraint is the whole point: it stops the model from giving you five flavours of "they keep arguing" and forces it to surface moves you might not have considered. The interrupt option might be the wrong one, but seeing all five at once is often what unlocks the next sentence.

**Routable** as **Unstuck** on the AI Settings page → Routing by feature. The diagnostic itself doesn't need a heavy model — a fast local model is usually fine. The actual prose drafting (the Write-this click) goes through **Writer actions** like any other Continue.

### Line edits

> *"My critique partner flagged passive voice all through chapter 6. I want to sweep just that one issue without touching anything else."*

Each line edit focuses on one craft problem a professional line editor would flag on a final read. Open the scene's **AI** menu and choose a revision under **Line edits**. The edit runs on your selection or, with no selection, on the whole scene.

- **Show don't tell** — trades told-emotion ("she was nervous") for body language, behaviour, and dialogue the reader can feel firsthand.
- **Passive voice** — switches to active where the actor matters; leaves passive in place when the doer genuinely doesn't (crime scenes, mysteries, agentless states).
- **Filter words** — strips the layer of "she saw / he heard / I felt" between the POV character and what they're perceiving.
- **Dialogue tags** — replaces "exclaimed", "retorted", "queried" with plain "said" or action beats; pulls out adverb-glued tags ("said angrily").
- **Sensory grounding** — anchors abstract or interior prose in the body — sight, sound, smell, the feel of the air. Pulls a scene out of pure thought and back into the world.
- **Sentence variety** — breaks long sentences up or joins short ones together when the rhythm has gone monotonous.
- **Prose tightening** — cuts hedges ("just", "really", "very"), filler phrases, and lines that don't move the scene.

**How to use them well.** A small selection gives you a focused, easy-to-review result; running a line edit on a whole scene is the right move when you want one consistent treatment applied throughout (e.g. "strip filter words across this scene"). The output is always a starting point, not an answer — accept the changes you like, reject the ones you don't, and keep moving. If a result feels worse than what you wrote, that's useful information about what makes your prose yours.

### Multi-reader panel

> *"My critique partner is brilliant on prose and useless on marketability. My agent friend is the opposite. I want both reads at once."*

The standard **Critique** button gives one editorial pass. The **Multi-reader panel** button (right next to it in the chapter editor's chapter toolbar) gives four — four distinct readers each react to the chapter through their own lens:

- **Genre-savvy reader** — encountering the chapter cold, reading for the things this genre does well. Cares about hook strength, genre-promise delivery, where they'd put this book on the shelf.
- **Literary critic** — reading for prose craft. Cares about voice, image, sentence rhythm, the work the sentences are doing.
- **Agent's intern** — deciding whether to flag this for their boss. Cares about hook strength, voice that distinguishes the writer, comp-title legibility, clear stakes.
- **Book club reader** — deciding what they'll discuss next month. Cares about character, emotional truth, the choices people make and what those choices reveal.

The four personas run in parallel — one LLM call each, fired concurrently. Each returns 2–3 paragraphs of first-person reaction (in their voice as that reader) plus 1–3 short, concrete suggestions. Each persona is instructed to **stay in their lane** so the four columns read as four perspectives rather than four variants of the same model bias.

The modal renders the four columns side-by-side with a coloured left border distinguishing each persona. Per-column reactions are kept short enough that the writer can read all four in under five minutes. The panel persists on the chapter so re-opening the modal reads from cache; **Re-run panel** regenerates against the current prose; **Clear panel** discards the saved set.

**Why a writer would use it.** Critique partners have biases. Yours might be brilliant on prose and useless on plot, or vice versa. The panel guarantees four different lenses, every time. The biggest value is often in seeing where the personas **disagree** — when the literary critic loves the chapter and the agent's intern would set it aside, you've learned something about the chapter's market position that no single reader would have told you.

**Cost note.** Four LLM calls per panel run. The system prompts are short and the chapter is the bulk of the input, so the cost is ~4× a standard critique. Routable as **Multi-reader panel** on the AI Settings page → Routing by feature.

### Critique and structural analysis

> *"I've revised this chapter three times and I genuinely can't tell if it's good now or if I've just read it too many times to see the problems."*

The **Critique** button in the chapter editor toolbar runs two separate passes on the current chapter:

1. A **critique pass** that returns notes grouped by severity: Flags (problems), Suggestions (improvements), Observations.
2. A **structural pass** that scores Tension (1–10), Hook Quality (1–10), and classifies pacing and ending.

Notes persist on the chapter and can be re-run independently.

Both passes — and every other AI call in JustWrite — show up live in the **AI task panel** behind the sparkle chip in the title bar, with elapsed time, token count, a stuck-vs-streaming indicator, and a Cancel button. You can close the Critique modal and the call keeps running; the notes still land on the chapter when it finishes. See **[AI providers → Watching AI calls](ai-providers.md#watching-ai-calls)**.

### Entity extraction

> *"I imported three chapters from my old draft and new characters appeared in the prose that aren't in my Story Bible yet. I want to find them all without reading every chapter by hand."*

The **Characters**, **Locations**, and **Objects** views each have an **Entity sweep** button. It reads the chapters you tick and proposes the characters, locations and objects that appear in your prose but aren't yet in the Bible — all three kinds, whichever view you start from. Same-name proposals from multiple chapters are merged into one with the originating chapters listed. You review every proposal individually on the next screen; nothing is added without your click. Useful after writing or after importing a draft from elsewhere.

---

## Version History

> *"I'm about to restructure this chapter heavily. If I hate what it becomes, I want to be able to get the original back."*

Click **Versions** in the chapter editor toolbar to save a named snapshot of the current chapter. The dialog shows every snapshot you've ever taken, and you can:

- **Restore** any previous snapshot, replacing the current version.
- **Compare** a snapshot against the current draft, or pick any two with **Compare two saved versions…**.

The diff uses the same red/green visual language as the AI tools, so what's been removed and what's been added is immediately clear.

**Why a writer would use it.** Save a snapshot before any risky revision — a big restructure, an aggressive edit, an AI rewrite. If you regret it, restore. The diff view also makes it possible to see what you actually changed during a revision pass, which is genuinely interesting.

---

## Navigation inside Chapters

The header has a breadcrumb (**Part → Chapter → Scene**) with clickable segments and Previous / Next chapter buttons. Inside the editor:

- **Arrow Left / Right** (in Read mode, Chapter scope) — previous/next chapter
- **Esc** (in Read mode) — exit back to Edit
- **Tab / Shift + Tab** (in lists and paragraphs) — indent / outdent

### A second window

> *"I keep flipping to her character page to check what I wrote about her accent, and losing my place in the chapter every time."*

Open any page in a window of its own and keep it beside the manuscript: a character's sheet, the Outline, a worldbuilding article. From the page you want, press **Ctrl/⌘ + Shift + N**, or choose **Open this page in a new window** in the Command Palette (**Ctrl/⌘ + P**). In a browser tab it opens a new tab instead (the browser may keep that key for itself, so use the palette there).

Both windows show the same book. A change you make in one reaches the other once you've finished typing there — JustWrite waits until your cursor leaves the text, so it never pulls a page out from under you. If you edit the same field in both windows, the last save wins. Closing a second window leaves the others open; closing the main window closes JustWrite and every window it opened.

---

## A typical writing session

A practical rhythm:

1. Open the app. You land on Home — you can see what you wrote yesterday and your streak.
2. Click **Resume writing**.
3. Write. The editor's word count climbs in real time; you don't have to save anything.
4. When you finish a scene, fill in the **Links** panel (characters, location, strand). Five seconds.
5. Open **Outline** to see how this chapter is shaped, or flip Edit into its **Cards** style to drag scenes into a better order.
6. Optional: select a passage you're unhappy with, hit **Tighten** or **Show don't tell** from the scene strip's **AI** dropdown, and see what comes back.
7. End the day. Tomorrow, JustWrite remembers exactly where you stopped.

That's it. Everything else in the app is in service of this loop.

---

## See also

- **[Core concepts](core-concepts.md)** — Parts, Chapters, Scenes, autosave, undo
- **[Story bible](story-bible.md)** — Characters, Locations, Objects, Groups
- **[Plot and time](plot-and-time.md)** — Strands, Plot Board, Events
- **[AI providers](ai-providers.md)** — getting AI features running
- **[Keyboard shortcuts](keyboard-shortcuts.md)** — the full reference

---

## More editor tools worth knowing

- **Typewriter mode.** Inside Focus mode, a second toggle keeps the line you are
  typing vertically centred — the page scrolls under your cursor instead of your
  eyes chasing the cursor down the screen. Long drafting sessions feel
  noticeably calmer with it on.
- **Clean up → Clear all strikethroughs.** Accepting an AI change keeps your
  original as a strikethrough (Writing settings → **Keep original as
  strikethrough when accepting an AI change**); this one item in the AI dropdown
  removes every strikethrough in the scene at once — no hunting.
- **Clean up → Mark as mine.** Clears the AI-written mark from the selection, or
  the whole scene — see [AI-written text](#ai-written-text--the-ais-words-marked).
- **The per-change diff stepper.** When an AI rewrite comes back as a diff, the
  stepper walks change-by-change — accept this one, reject that one — instead of
  the all-or-nothing buttons. The habit worth building: step through the first
  few, then bulk-accept the rest once you trust the pass.

## Entity sweep — resume and concurrency

The whole-book sweep is built for the realistic case: a 40-chapter book, a local
model, and an interruption at chapter 23. Progress persists **per chapter** on
the server as it goes — close the app, come back tomorrow, reopen the sweep and
it resumes, re-running only chapters that are pending, failed, or whose text
changed since. The built-in engine runs one chapter at a time (it is the
bottleneck anyway); any other provider runs four; a per-call watchdog means one wedged chapter
becomes a "failed, retry me" row rather than a hung modal. **Start over** wipes
the draft when you'd rather re-sweep clean.

## Scene notes — the docked panel

Notes about a scene live in a panel docked beside the editor (never an overlay
covering your prose). Click a note to edit in place. The scene strip's **Notes**
opens this scene's notes; the chapter bar's **Notes** the whole chapter's. It's deliberately a side
surface — for "fix the timeline here" and "she still has the locket" reminders —
with one exit, **Manage all notes ↗**, when a reminder grows into a real Note.
