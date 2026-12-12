# NerveTV

> [!NOTE]
> NerveTV is part of a **fictional** broadcasting universe (see `pixiekat/nerve-fm-docs`).
> The artists and videos are real. The channel, its studio and its strands are not.

> *"you're watching... NERVE.. TV."*

NerveTV is the music video library for the Jellyfin server, and the source for a
NerveTV channel in ErsatzTV. The folders are laid out as **programme strands**,
like the shows on an early MTV or MuchMusic, not as dry genre buckets.

---

## Contents

- [In-universe](#in-universe)
- [How the library is organised](#how-the-library-is-organised)
- [Strands](#strands)
- [Directory layout](#directory-layout)
- [File naming](#file-naming)
- [NFO metadata and tags](#nfo-metadata-and-tags)
- [Collections and playlists](#collections-and-playlists)
- [ErsatzTV](#ersatztv)
- [Version control](#version-control)
- [Accessibility](#accessibility)
- [Checking for gaps](#checking-for-gaps)
- [Housekeeping and TODO](#housekeeping-and-todo)

---

## In-universe

NerveTV broadcasts from the cellar of the DeAngelis building on Tremont Street,
across the old fallout shelter from the Rock Cafe studio. It was kept small and
intimate on purpose: a few small sets, a green screen, and VJs who actually love
the music.

**Video lineage:**

```
80s mail-order camcorder tapes
  └─> 90s "Nerve TV" (30-min raw VHS show, locally syndicated)
        └─> nervefm.com (out of the Underground / Ethan & Jared)
              └─> Nerve Digital (Rayna, creative director)
                    └─> NerveTV
```

**On air (canon):** Zombie Boy George presents. Rayna steers it as creative
director of Nerve Digital, bringing her MuchMusic background.

---

## How the library is organised

This library has three layers. Each layer does one job:

| Layer | Purpose | Rule |
|---|---|---|
| **Folder (strand)** | The one "home" a video lives in | One video, one folder. Pick where it *belongs most*. |
| **Tags** | Cross-cutting themes (decade, mood, holiday...) | As many as fit. Lowercase, from the vocabulary below. |
| **Collections and playlists** | What actually goes to air | Built from folders and tags in Jellyfin or ErsatzTV. |

Folders give the library its personality. Tags make it reusable. A Martika
video lives in **Rewind & Be Kind**, but tags can still put it in a
power-ballad block or a number-ones countdown.

---

## Strands

> ✳ **Proposed host** entries are suggestions only, **not canon**. Confirm them,
> swap them or delete them.

| Folder | Strand | What lives here | Proposed host ✳ |
|---|---|---|---|
| `rewind-and-be-kind/` | **Rewind & Be Kind** | The main 80s pop shelf (Paula Abdul, Belinda Carlisle, Genesis) | Mike & Chris (Vinyl Countdown energy) |
| `mall-madness/` | **Mall Madness** | Teen-pop mall tour (Tiffany, Debbie Gibson, NKOTB) | TBD |
| `hair-and-flair/` | **Hair & Flair** | Glam and hair metal (Warrant, Skid Row, Honeymoon Suite) | Stella / Roxxy |
| `couples-skate/` | **Couples Skate** | Power ballads and slow dances, roller-rink lights down | TBD |
| `the-espresso-bar/` | **The Espresso Bar** | Singer-songwriters and coffeehouse (Sophie B. Hawkins, Jewel, Michelle Branch, Anna Nalick) | Natasha |
| `butterfly-clips/` | **Butterfly Clips** | Late-90s/early-00s teen pop and girl groups (Dream, Willa Ford) | TBD |
| `trl-jamz/` | **TRL Jamz** | R&B and hip-pop crossover from the countdown era (Eve, Blu Cantrell). **Bridge strand:** pairs with Yo! Nerve Raps *or* Butterfly Clips | TBD |
| `yo-nerve-raps/` | **Yo! Nerve Raps** | 90s hip-hop (Onyx, The Notorious B.I.G., Warren G and Nate Dogg, Bone Thugs-n-Harmony) | TBD |
| `flannel-season/` | **Flannel Season** | Grunge and 90s alt (Nirvana, Veruca Salt, Bush) | Elle D |
| `locobazooka/` | **Locobazooka!** | *(planned)* Hard rock and festival-era metal (Godsmack, Drain STH, Kittie). May fold into Nerve Loud | Roxxy, The Metal Mistress |
| `nerve-loud/` | **Nerve Loud** | The heavy shelf: nu metal and beyond (Korn). Pairs with Flannel Season for a mega block | TBD |
| `breaking-music/` | **Breaking Music** | *(planned)* New releases, a rolling "just added" shelf. Early-morning slot, between Travis's overnight and the E&J cold open | Travis |
| `sk8er-boi/` | **Sk8er Boi** | Pop-punk era (MxPx, Blink-182, Sum 41, New Found Glory, Avril) | TBD |
| `swiss-army-romance/` | **Swiss Army Romance** | Emo and Tooth & Nail (Dashboard Confessional, Underoath, MxPx) | Zombie Boy George |
| `summersault/` | **Summersault** | Can-con (Matthew Good, Finger Eleven, Our Lady Peace) | Rayna |
| `boiz-in-makeup/` | **Boiz in Makeup** | Glam, androgyny and industrial goth-pop (Nine Inch Nails, Placebo, Orgy, Vast) | Carrie Webb |
| `columbia-house-club/` | **Columbia House Club** | 90s country (Blackhawk, Neal McCoy, Clint Black, Reba) | TBD |
| `180-minutes/` | **180 Minutes** | Single live performances: TV spots, in-studio and acoustic sets (The Verve Pipe on *The Jenny McCarthy Show*). A nod to *120 Minutes*, only longer | **Danielle** (canon) |
| `live-at-the-centrum/` | **Live at the Centrum** | Full concerts | TBD |
| `al-tv/` | **Al TV** | Novelty and parody (Weird Al Yankovic) | TBD |

### Strand combinations

Strands are building blocks; **shows** are mixes of them. Some strands exist
specifically so they can combine cleanly with others.

| Block | Strands | Notes |
|---|---|---|
| **Alt Nation** | `flannel-season` + `summersault` + `boiz-in-makeup` + `locobazooka` | 90s alternative rotation |
| **Flannel + Loud** | `flannel-season` + `nerve-loud` | Grunge into nu metal, the mega block |
| **Hip-Hop & R&B** | `yo-nerve-raps` + `trl-jamz` | No teen pop: that's why TRL Jamz is its own strand |
| **True TRL** | `butterfly-clips` + `trl-jamz` + `sk8er-boi` | The real countdown: boybands, R&B and pop-punk sharing one Top 10 |
| **Warped Tour** | `sk8er-boi` + `swiss-army-romance` | Pop-punk into emo |
| **80s Saturday Night** | `rewind-and-be-kind` + `mall-madness` + `hair-and-flair` | |
| **Late-Night Wind-Down** | `couples-skate` + `the-espresso-bar` | |
| **Live from the Café** | `the-espresso-bar` + `180-minutes` | Coffeehouse videos interleaved with live performances |

```text
# example: Hip-Hop & R&B block
type:musicvideo AND library_name:"NerveTV" AND (path:"yo-nerve-raps" OR path:"trl-jamz")
```

### Weekend late night

| Night | Show | Strands | Host |
|---|---|---|---|
| **Saturday** | **Live and Loud** (4 hours, uncensored) | `nerve-loud` + `locobazooka` (+ `hair-and-flair` for an 80s hour) | **VJ Nikki** (canon) + special musical guests |
| **Sunday** | **180 Minutes** (alt rock, pre-taped) | `180-minutes` live performances woven into `flannel-season` + `boiz-in-makeup` + `summersault` | **Danielle** (canon) |

> *Live and Loud:* "Saturday nights is the time to get loud with the best in
> metal; hosted by VJ Nikki and special musical guests. Live, loud, uncensored
> hard rock and metal for four hours."

**Uncensored means `explicit` is allowed here.** Live and Loud is the one block
that *doesn't* filter out the `explicit` tag. Every other block uses the
daytime-safe pool.

```text
# Live and Loud: no explicit filter, still skips photosensitivity risks
type:musicvideo AND library_name:"NerveTV" AND (path:"nerve-loud" OR path:"locobazooka")
  AND NOT tag:"flashing lights"
```

> **Folder names vs. display names:** folders use **kebab-case** (lowercase,
> hyphens, no `&` or `!`), matching the `nerve-tv` root, so they're quick to
> move between in a shell. The pretty names live in Jellyfin collections,
> metadata and ErsatzTV channel graphics. Folders are backstage only.
>
> **Files keep their spaces** (`YYYY - Artist - Title.ext`), since that's what
> scrapers and NFO matching expect.

---

## Directory layout

```
media-storagebox/
└── nerve-tv/
    ├── .editorconfig                   # formatting rules for text files
    ├── .gitignore                      # allowlist: text + artwork only, no media
    ├── folder.png                      # library artwork (NerveTV logo)
    ├── README.md                       # you are here
    ├── rewind-and-be-kind/
    │   ├── folder.jpg                  # strand title card
    │   ├── 1989 - Martika - Toy Soldiers.mp4
    │   ├── 1989 - Martika - Toy Soldiers.nfo
    │   ├── 1989 - Martika - Toy Soldiers.en.vtt
    │   └── 1989 - Martika - Toy Soldiers-folder.jpg
    ├── mall-madness/
    ├── hair-and-flair/
    ├── ...
    └── al-tv/
```

Each strand folder gets its own `folder.jpg` title card, so browsing in Jellyfin
feels like flipping through programme idents.

---

## File naming

**Base pattern:**

```
YYYY - Artist - Title.ext
```

```
1987 - Tiffany - I Think We're Alone Now.mp4
1989 - Martika - Toy Soldiers.mp4
1989 - Paula Abdul - Cold Hearted.mp4
```

**Why the year comes first:**

- `ls` sorts **by era first, then alphabetically by artist** within each year,
  so every strand browses like a timeline.
- The year is the **single's release year**, not the album's and not the chart
  peak (e.g. Paula Abdul "Straight Up" is 1988, even though it hit No. 1 in
  1989). It's easy to look up and doesn't drift.
- It matches the NFO's `<year>`, so there's one fact to keep consistent.
- Every video should have an NFO, so Jellyfin takes the display title from
  `<title>` and the year prefix never leaks into the on-screen name.

**Alternate versions.** This matches the film library's house rule, where the
unsuffixed file is the main or original version:

```
YYYY - Artist - Title - <Version>.ext
```

```
1996 - Weird Al Yankovic - The Night Santa Went Crazy - Animated Version.mp4
1996 - Weird Al Yankovic - The Night Santa Went Crazy - Home Video Version.mp4
1996 - Weird Al Yankovic - The Night Santa Went Crazy - Lego Version.mp4
```

> Versions keep the **original** video's year, even if the version itself came
> later, so they sort together next to the original.

**Sidecar files.** These share the video's base name:

| Suffix | What it is |
|---|---|
| `.nfo` | Metadata (see below) |
| `-folder.jpg` | Thumbnail (see note below: **not** `-poster.jpg`) |
| `.en.vtt` | English subtitles or captions |
| `.en.default.vtt` | English subtitles, marked as the default track |
| `.en.sdh.vtt` | SDH captions with sound cues, for hard-of-hearing viewers (language first, then flags) |

> **Why `-folder.jpg` and not `-poster.jpg`?** In the Jellyfin music videos
> library, `-folder.jpg` is what makes the thumbnail show up when browsing.
> With `-poster.jpg`, the item shows as plain text. Don't "tidy" these back.

**Live sets** use the year of the performance and add the venue:

```
YYYY - Artist - Live at <Venue>.ext
1994 - Green Day - Live at Jaded in Chicago.mp4
```

---

## NFO metadata and tags

Minimal template:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<!--
  NerveTV music video NFO
  - title/artist/year: core identity
  - genre: broad genre, Jellyfin-facing
  - tag: NerveTV theme vocabulary (lowercase; see list below)
-->
<musicvideo>
  <title>Toy Soldiers</title>
  <artist>Martika</artist>
  <album>Martika</album>
  <year>1989</year>
  <genre>Pop</genre>

  <!-- cross-cutting themes: these feed collections and ErsatzTV blocks -->
  <tag>1980s</tag>
  <tag>power ballad</tag>
  <tag>number one</tag>
</musicvideo>
```

### Tag vocabulary

Keep tags **lowercase** and **from this list**, so queries don't silently miss
something because of `Power Ballad` vs `power ballad`. Add new tags here first.

| Group | Tags |
|---|---|
| Decade | `1960s` `1970s` `1980s` `1990s` `2000s` `2010s` `2020s` |
| Mood and format | `power ballad` `slow dance` `party` `acoustic` `live` `unplugged` |
| Chart | `number one` `one-hit wonder` `deep cut` |
| Seasonal | `christmas` `halloween` `summer` `pride` |
| Scene | `canadian` `boston` `grrrls to the front` `queer anthem` `eurovision` |
| Station | `wall signature` *(artist signed the Wall)* `rock cafe` `woodstock 94` |
| Content | `explicit` `censored edit` `flashing lights` |

> **Content tags matter.** `flashing lights` lets a channel skip
> photosensitivity-risky videos (strobe-heavy 90s edits especially), and
> `explicit` keeps daytime blocks clean.

---

## Collections and playlists

Collections are built from tags across strands. Some examples:

| Collection | Built from |
|---|---|
| NerveTV - Couples Skate Hour | `tag:"power ballad" OR tag:"slow dance"` |
| NerveTV - Douze Points | `tag:eurovision` |
| NerveTV - Wall of Fame | `tag:"wall signature"` |
| NerveTV - Holiday Request Line | `tag:christmas` |
| NerveTV - Daytime Safe | everything `NOT tag:explicit AND NOT tag:"flashing lights"` |

Playlists are for hand-built, ordered sets: countdowns, themed hours, specials.

---

## ErsatzTV

### How strands map onto ErsatzTV

Each strand folder becomes a **programme** on the NerveTV channel. During its
slot, the programme **floods** its pool of videos in shuffled order.

| Library | ErsatzTV piece | Setting |
|---|---|---|
| Strand folder | Collection (smart collection by path, or hand-picked at 1.5) | one per strand |
| Programme slot | Schedule item pointing at that collection | fixed start time |
| "Flood randomly" | Playout mode | **Flood** |
| Order within the slot | Playback order | **Shuffle** |
| Gaps before a handover | Filler preset | **Tail filler** (VJ bumpers, idents) |

**Why these settings:**

- **Flood** keeps playing videos until the next item's fixed start time, then
  hands over. The schedule only needs start times.
- **Shuffle, not Random.** Random can repeat a video minutes later. Shuffle goes
  through the whole pool before repeating, which matters while strands are small.
- **Flood never cuts a video off.** It won't start one that would overrun, so
  small gaps appear before each handover. **Tail filler** fills them and becomes
  part of the station's look ("coming up next", NerveTV idents, VJ links).
- **Duration** mode is the alternative ("an hour of X, then whatever's next")
  for a floating, un-clocked schedule.

### Draft 2.0 grid

```text
06:00  The Espresso Bar      flood · shuffle   # gentle morning wake-up
09:00  Rewind & Be Kind      flood · shuffle
12:00  Mall Madness          flood · shuffle   # lunch-hour food court
15:00  Butterfly Clips       flood · shuffle   # after-school TRL slot
18:00  Flannel Season        flood · shuffle
21:00  Couples Skate         flood · shuffle   # lights down
22:00  Locobazooka!          flood · shuffle   # late-night loud hours
01:00  Boiz in Makeup        flood · shuffle   # overnight goth hours
```

> Strands with only a handful of videos will loop visibly. Keep their slots
> short, or merge them into a neighbour until they grow.

### Build ladder

| Version | Shape |
|---|---|
| **1.0** | Whole library on one flood · shuffle item (playlist channel) |
| **1.5** | Hand-picked collection per strand |
| **2.0** | Clocked grid above: one flood · shuffle item per strand |
| **3.0** | VJ bumpers as tail filler, graphics-engine "now playing" lower thirds, tag-built specials |

### Smart collection queries

```text
# one strand (by folder): the backbone of each programme
type:musicvideo AND library_name:"NerveTV" AND path:"locobazooka"

# a themed special from any strand
type:musicvideo AND library_name:"NerveTV" AND tag:"power ballad"

# daytime-safe pool
type:musicvideo AND library_name:"NerveTV" AND NOT tag:explicit AND NOT tag:"flashing lights"
```

> **TODO:** confirm the exact field names (`path:`, `tag:`) against the
> ErsatzTV search docs for the installed version.

**Specials and holidays:** tag-built collections (a Wall of Fame hour, the
Holiday Request Line) use the same flood · shuffle setup, dropped in through an
alternate schedule.

**Graphics engine idea:** a lower-third "now playing" bug showing
`Artist — "Title" (Year)`, in the classic MTV bottom-left format.

---

## Version control

The `nerve-tv/` folder is also a git repo, so everything **except the media**
gets versioned: READMEs, notes, NFOs, captions and artwork. The videos never
leave the Storage Box.

### How the `.gitignore` works

It's an **allowlist**: ignore everything, then let specific file types back in.

```gitignore
*            # 1. ignore everything...
!*/          # 2. ...but keep walking into folders
!*.md        # 3. ...and let these back in
```

That's safer than listing media extensions to ignore. A new `.mkv`, `.webm` or
`.m4v` can never sneak into a commit, because anything not on the allowlist is
ignored by default.

**Tracked:** `.md` `.txt` `.nfo` `.vtt` `.srt` `.jpg` `.jpeg` `.png`, plus the
dotfiles (`.gitignore`, `.gitkeep`, `.editorconfig`).

**Not tracked:** everything else (`.mp4`, `.mp3`, `.mkv`, etc.).

### Empty strands and `.gitkeep`

Git doesn't track empty folders, so a strand with no videos yet (e.g.
`columbia-house-club/`) needs a `.gitkeep` to exist in the repo:

```bash
# add a .gitkeep to every empty folder (skipping .git itself)
find . -type d -empty -not -path './.git*' -exec touch {}/.gitkeep \;
```

### Checking what git sees

```bash
# show everything ignored, to confirm the media is excluded
git status --ignored

# explain WHY a file is or isn't ignored (shows the matching rule)
git check-ignore -v "mall-madness/1987 - Tiffany - I Think We're Alone Now.mp4"
```

### Repo on a mounted Storage Box

The files live on the Storage Box (rclone-mounted), but the git history lives on
local disk on **Naelaedra**. Running git directly on a network mount is slow and
fussy about locks, so the two are split:

| Path (Naelaedra) | Holds |
|---|---|
| `~/mnt/media-storagebox/nerve-tv/` | **The files** (working tree) plus a tiny `.git` *file* pointing at the history |
| `~/webdev/projects/github/pixiekat/nerve-tv/.git` | **Only the history.** No files ever live here. |

```bash
# ── one-time setup ──────────────────────────────────────────────────────────
GD=/home/katy/webdev/projects/github/pixiekat/nerve-tv/.git   # history
WT=/home/katy/mnt/media-storagebox/nerve-tv                   # files

# 1. history stays local, files stay on the mount
git init --separate-git-dir="$GD" "$WT"

# 2. IMPORTANT: tell the history where its files are. Without this, running git
#    from the webdev folder thinks the (empty) webdev folder is the working
#    tree and reports every file as deleted.
git --git-dir="$GD" config core.worktree "$WT"
```

**Rules of thumb:**

- **Work from the mount** (`~/mnt/media-storagebox/nerve-tv`) on Naelaedra.
- **Don't run git over SSH on the Storage Box.** The `.git` pointer holds a
  Naelaedra path, and the box's restricted shell has no git anyway.
- **Tyrande has no repo.** Jellyfin there reads and writes the same files
  through its own mount. Anything it changes shows up on Naelaedra as an
  ordinary modified file, after rclone's directory cache catches up (about
  5 minutes by default).
- **Morning check:** `git status` shows whether Jellyfin's overnight jobs
  rewrote any NFOs. `git restore` undoes them, `git diff` shows what changed.

---

## Accessibility

- **Captions first.** Every video should have a `.vtt` where one exists. Lyrics
  captions are good; SDH (with sound cues) is better.
- **Photosensitivity.** Tag strobe-heavy videos `flashing lights` and exclude
  them from default blocks.
- **Loudness.** Music videos from different eras vary wildly in volume. Consider
  normalising audio in ErsatzTV so a 1985 video and a 2005 video sit at the
  same level.
- **Readable on-screen text.** Lower thirds should be large, high-contrast and on
  screen long enough to read (around 6 seconds or more).

---

## Checking for gaps

A read-only check that lists videos missing an NFO, thumbnail or captions, plus
strands with no title card. Run it from the `nerve-tv` root.

```bash
#!/usr/bin/env bash
# ---------------------------------------------------------------------------
# nervetv-check.sh: list videos missing an NFO, thumbnail or captions
# Read-only: it never changes anything.
# ---------------------------------------------------------------------------
shopt -s nullglob

echo "Checking NerveTV strands............"
for video in */*.mp4; do
  base="${video%.mp4}"                      # path without the extension
  missing=()
  [[ -f "$base.nfo" ]]        || missing+=("nfo")
  [[ -f "$base-folder.jpg" ]] || missing+=("thumbnail")
  vtts=("$base".*vtt)                       # any caption file, any flags
  (( ${#vtts[@]} ))           || missing+=("captions")
  (( ${#missing[@]} )) && printf '  %-70s %s\n' "$video" "${missing[*]}"
done

for strand in */; do
  [[ -f "$strand/folder.jpg" || -f "$strand/folder.png" ]] \
    || echo "  no title card: $strand"
done
echo "Checking NerveTV strands............ done!"
```

---

## Housekeeping and TODO

- [ ] Rename `MusicVideos/` to `nerve-tv/` and re-point the Jellyfin library
- [x] Map old folders to new strands (`We Love The 80s` → `rewind-and-be-kind/`, etc.)
- [x] Fix `Green Day  Jaded in Chicago - 1994` (double space and naming)
- [x] Rename existing videos (and their sidecars) to `YYYY - Artist - Title`
- [x] Rename Weird Al alternate versions to the ` - <Version>` pattern
- [ ] Rename remaining `-poster.jpg` thumbnails to `-folder.jpg`
- [ ] Rename Blondie's `.sdh.en.vtt` to `.en.sdh.vtt`
- [ ] Decide whether Locobazooka stays its own strand or folds into Nerve Loud
- [ ] Make a `folder.jpg` title card for each strand
- [ ] Confirm or replace the proposed hosts
- [ ] Decide whether full concerts stay here or get their own library
- [ ] `git init` the folder (see [Version control](#version-control)) and add `.gitkeep`s
- [ ] Run `git status --ignored` once to confirm no media is staged
- [ ] Build one collection per strand in ErsatzTV
- [ ] Set up the 1.0 channel: a single flood · shuffle item
