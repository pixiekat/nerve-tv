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
| `Rewind and Be Kind` | **Rewind & Be Kind** | The main 80s pop shelf (Paula Abdul, Belinda Carlisle, Genesis) | Mike & Chris (Vinyl Countdown energy) |
| `Mall Madness` | **Mall Madness** | Teen-pop mall tour (Tiffany, Debbie Gibson, NKOTB) | TBD |
| `Hair and Flair` | **Hair & Flair** | Glam and hair metal (Warrant, Skid Row, Honeymoon Suite) | Stella / Roxxy |
| `Couples Skate` | **Couples Skate** | Power ballads and slow dances, roller-rink lights down | TBD |
| `The Espresso Bar` | **The Espresso Bar** | Singer-songwriters and coffeehouse (Sophie B. Hawkins, Jewel, Michelle Branch, Anna Nalick) | Natasha |
| `Butterfly Clips` | **Butterfly Clips** | Late-90s and TRL-era pop | TBD |
| `Flannel Season` | **Flannel Season** | Grunge and 90s alt (Nirvana, Veruca Salt, Bush) | Elle D |
| `Locobazooka` | **Locobazooka!** | Hard rock and nu metal (Godsmack, Drain STH, Kittie, Disturbed) | Roxxy, The Metal Mistress |
| `Swiss Army Romance` | **Swiss Army Romance** | Emo and Tooth & Nail (Dashboard Confessional, Underoath, MxPx) | Zombie Boy George |
| `Summersault` | **Summersault** | Can-con (Matthew Good, Finger Eleven, Our Lady Peace) | Rayna |
| `Boiz in Makeup` | **Boiz in Makeup** | Glam, androgyny and industrial goth-pop (Placebo, Orgy, Vast) | Carrie Webb |
| `Columbia House Club` | **Columbia House Club** | 90s country (Blackhawk, Neal McCoy, Clint Black, Reba) | TBD |
| `Live at the Centrum` | **Live at the Centrum** | Full concerts and live sets | Danielle |
| `Al TV` | **Al TV** | Novelty and parody ("Weird Al" Yankovic) | TBD |

> **Folder names vs. display names:** folder names leave out `&` and `!` so they
> stay easy to type in a shell. The "pretty" names (with `&` and `!`) go in
> Jellyfin collection names and ErsatzTV channel graphics.

---

## Directory layout

```
Media/
└── NerveTV/
    ├── .editorconfig                   # formatting rules for text files
    ├── .gitignore                      # allowlist: text + artwork only, no media
    ├── folder.png                      # library artwork (NerveTV logo)
    ├── README.md                       # you are here
    ├── Rewind and Be Kind/
    │   ├── folder.jpg                  # strand title card
    │   ├── Martika - Toy Soldiers.mp4
    │   ├── Martika - Toy Soldiers.nfo
    │   ├── Martika - Toy Soldiers.en.vtt
    │   └── Martika - Toy Soldiers-poster.jpg
    ├── Mall Madness/
    ├── Hair and Flair/
    ├── ...
    └── Al TV/
```

Each strand folder gets its own `folder.jpg` title card, so browsing in Jellyfin
feels like flipping through programme idents.

---

## File naming

**Base pattern:**

```
Artist - Title.ext
```

**Alternate versions.** This matches the film library's house rule, where the
unsuffixed file is the main or original version:

```
Artist - Title - <Version>.ext
```

```
"Weird Al" Yankovic - The Night Santa Went Crazy.mp4                  # original video
"Weird Al" Yankovic - The Night Santa Went Crazy - Animated Version.mp4
"Weird Al" Yankovic - The Night Santa Went Crazy - Lego Version.mp4
```

**Sidecar files.** These share the video's base name:

| Suffix | What it is |
|---|---|
| `.nfo` | Metadata (see below) |
| `-poster.jpg` | Thumbnail or poster |
| `.en.vtt` | English subtitles or captions |
| `.en.default.vtt` | English subtitles, marked as the default track |
| `.en.sdh.vtt` | *(proposed)* SDH captions with sound cues, for hard-of-hearing viewers |

**Live sets** add the venue and year:

```
Artist - Live at <Venue> (<Year>).ext
Green Day - Live at Jaded in Chicago (1994).mp4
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
type:musicvideo AND library_name:"NerveTV" AND path:"Locobazooka"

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

The `NerveTV/` folder is also a git repo, so everything **except the media**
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
`Columbia House Club/`) needs a `.gitkeep` to exist in the repo:

```bash
# add a .gitkeep to every empty folder (skipping .git itself)
find . -type d -empty -not -path './.git*' -exec touch {}/.gitkeep \;
```

### Checking what git sees

```bash
# show everything ignored, to confirm the media is excluded
git status --ignored

# explain WHY a file is or isn't ignored (shows the matching rule)
git check-ignore -v "Mall Madness/Tiffany - I Think We're Alone Now.mp4"
```

### Repo on a mounted Storage Box

Running git directly on a network mount (sshfs, CIFS) works, but it can be slow
and fussy about locks and permissions. A tidy alternative is to keep the
`.git` folder on local disk and point it at the mounted folder:

```bash
# one-time setup: git metadata lives locally, the work tree is the mount
git init --separate-git-dir="$HOME/repos/nervetv.git" /path/to/storagebox/media/NerveTV
```

Git leaves a small `.git` *file* (not a folder) in `NerveTV/` that points at the
local repo, so every normal command still works from inside the folder.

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

## Housekeeping and TODO

- [ ] Rename `MusicVideos/` to `NerveTV/` and re-point the Jellyfin library
- [ ] Map old folders to new strands (`We Love The 80s` → `Rewind and Be Kind`, etc.)
- [ ] Fix `Green Day  Jaded in Chicago - 1994` (double space and naming)
- [ ] Add the missing `-poster.jpg` for Sophie B. Hawkins
- [ ] Rename Weird Al alternate versions to the ` - <Version>` pattern
- [ ] Make a `folder.jpg` title card for each strand
- [ ] Confirm or replace the proposed hosts
- [ ] Decide whether full concerts stay here or get their own library
- [ ] `git init` the folder (see [Version control](#version-control)) and add `.gitkeep`s
- [ ] Run `git status --ignored` once to confirm no media is staged
- [ ] Build one collection per strand in ErsatzTV
- [ ] Set up the 1.0 channel: a single flood · shuffle item
