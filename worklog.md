# Context-Fabric Web App — Worklog

## Date: 2026-04-12

## Summary
Built a complete Context-Fabric single-page web application — a graph-based corpus exploration tool for annotated text. The app features a dark-themed, modern developer-tool aesthetic with cyan/teal accents.

## What was built

### 1. Project Setup
- Initialized fullstack development environment with Next.js 16, TypeScript, Tailwind CSS 4, and shadcn/ui
- Configured dark theme as default with custom CSS variables

### 2. Logo Generation
- Generated a minimalist abstract logo for Context-Fabric using AI image generation
- Saved to `/public/logo.png` (1024x1024)

### 3. Layout & Global Styles (`src/app/layout.tsx`, `src/app/globals.css`)
- Root layout with dark class on HTML, Geist Sans/Mono fonts, custom metadata
- Custom dark color palette: deep navy backgrounds (#0b1120, #111827), cyan accents (#06b6d4, #22d3ee)
- Custom scrollbar styling, animated gradient, grid pattern background, glow effects
- Word highlight animation for search results

### 4. Mock Search API (`src/app/api/search/route.ts`)
- POST endpoint accepting Context-Fabric query DSL
- Built-in corpus data for Genesis 1:1-3 (Hebrew Bible) with 24 words across 3 verses
- Query parser supporting patterns: `verse word lex=BR>`, `book=Genesis chapter=1`, `word sp=verb`
- Returns matching verses with highlighted word indices
- Handles word-level filtering (lex, morph, sp, gloss) and chapter/book-level filtering

### 5. Main Page (`src/app/page.tsx`) — All 6 Sections

#### Header / Navigation
- Sticky header with backdrop blur
- App logo + name with version badge
- Desktop nav: Explorer, Query Lab, API Reference (smooth scroll)
- Mobile hamburger menu

#### Hero Section
- Large headline with gradient text animation
- Subtitle explaining Context-Fabric
- Two CTA buttons: "Try Query Lab" and "Explore Corpus"
- Feature pills (Query DSL, Graph Navigation, etc.)
- Ambient glow background effects

#### Corpus Explorer Section
- Collapsible tree structure: Hebrew Bible → Genesis → Chapter 1 → Verses → Words
- Each word node shows annotations (lex, morph, gloss) with color-coded badges
- Word detail panel on the right (click any word to see full annotations)
- Verse preview with interactive word chips that highlight matching lexemes

#### Query Lab Section (Main Feature)
- Code editor textarea with terminal-style frame
- Pre-filled example query: `verse word lex=BR>`
- Run Query button with loading state
- Keyboard shortcut: ⌘+Enter to run
- Sidebar with 5 example queries (click to load)
- Query history sidebar (auto-tracked, clearable)
- Results panel showing:
  - Matched verses with reference badges
  - Hebrew text with highlighted matched words
  - Annotation table for each result (Word, Translit, Lex, Morph, Gloss)

#### API Reference Section
- Installation instructions (`pip install context-fabric`)
- 5 API method documentation cards:
  - `cfabric.Fabric(path)` — Loading
  - `CF.loadAll()` — Loading
  - `api.S.search(query)` — Search
  - `api.T.text(result)` — Text
  - `api.T.features(result)` — Features
- Each card has description + Python code example with syntax highlighting
- Quick Start complete example card
- Copy-to-clipboard button on all code blocks

#### Footer
- Logo + tagline
- Links: GitHub, PyPI, Documentation
- Copyright notice

## Technical Decisions
- Used shadcn/ui components: Button, Badge, Card, Collapsible
- React state management with useState/useCallback for interactivity
- All query parsing and filtering done server-side in the API route
- Responsive design with mobile-first approach (grid layouts adapt from 1 to 4 columns)
- Smooth scroll navigation between sections
- Custom CSS animations for gradient text, word highlights, and loading states

## Files Modified/Created
- `src/app/layout.tsx` — Updated with dark theme
- `src/app/globals.css` — Custom dark theme + animations
- `src/app/page.tsx` — Complete single-page application (all 6 sections)
- `src/app/api/search/route.ts` — Mock search API with corpus data
- `public/logo.png` — Generated logo image

## Quality
- `bun run lint` passes with zero errors
- App compiles and renders successfully on port 3000

---

## Date: 2026-04-12 (Session 2)

## Summary
Rebuilt the entire Context-Fabric web app to use REAL BHSA (Biblia Hebraica Stuttgartensia Amstelodamensis) data from the ETCBC database — 426,590 annotated Hebrew words across 39 books with full morphological analysis.

## What was built

### 1. API Routes (5 new routes)

#### `/api/books` (`src/app/api/books/route.ts`)
- Returns the complete list of 39 books with chapter/verse counts
- Includes corpus stats from feature-meta.json

#### `/api/book` (`src/app/api/book/route.ts`)
- Returns full book data (chapters → verses → words) with all annotations
- Query: `?name=Genesis` — reads from `public/data/books/{name}.json`

#### `/api/verse` (`src/app/api/verse/route.ts`)
- Returns a single verse with full word-level morphological annotations
- Query: `?book=Genesis&chapter=1&verse=1`

#### `/api/search` (`src/app/api/search/route.ts`) — **MAJOR REWRITE**
- Complete query engine with Context-Fabric DSL parser
- Supports: lexeme (`lex=`), POS (`sp=`), verbal stem (`vs=`), tense (`vt=`), gender (`gn=`), number (`nu=`), gloss (`gloss=`), book (`book=`), chapter (`chapter=`) filters
- Searches across all 39 books using pre-built search index files
- Returns paginated results with highlighted word indices (max 500 matches)
- Pre-parses queries to load only relevant book files

#### `/api/lexicon` (`src/app/api/lexicon/route.ts`)
- Serves all 8,769 unique lexemes with pagination
- Supports search (by lexeme, Hebrew, or gloss), sorting (by occurrences, lexeme, gloss, POS)
- Query: `?search=king&page=1&limit=50&sort=occurrences&order=desc`

#### `/api/stats` (`src/app/api/stats/route.ts`)
- Returns corpus statistics and complete feature metadata (value mappings)

### 2. Global Styles (`src/app/globals.css`) — Updated
- Added Hebrew RTL text direction class (`.hebrew-text`) with proper serif font stack
- Added 15 POS color classes: `.pos-verb` (blue), `.pos-subs` (green), `.pos-nmpr` (purple), `.pos-art` (gray), `.pos-prep` (orange), `.pos-conj` (yellow), `.pos-prps` (pink), `.pos-advb` (violet), `.pos-adjv` (cyan), `.pos-intj` (amber), `.pos-nega` (red), `.pos-prde` (teal), `.pos-prin` (rose), `.pos-card` (sky), `.pos-ordn` (emerald), `.pos-default` (gray)
- Added `.word-highlight` animation for search results (amber pulse)
- Added `.stat-card` entrance animation
- Added `.verse-row` hover effect

### 3. Main Page (`src/app/page.tsx`) — Complete Rewrite (7 sections)

#### Header / Navigation
- Sticky header with backdrop blur, scroll-spy highlighting active section
- 4 nav links: Explorer, Query Lab, Lexicon, API Reference
- BHSA stats badge: "BHSA · 426K words · 23K verses · 39 books"
- Mobile responsive hamburger menu

#### Hero Section
- Headline: "Explore the Hebrew Bible" with gradient text
- ETCBC BHSA attribution badge
- 4 animated stat cards: 426K Words, 23K Verses, 8.7K Lexemes, 39 Books
- CTA buttons: "Start Exploring" and "Query Lab"

#### Corpus Explorer Section
- Grid of all 39 books as clickable cards with display names (Genesis → Genesis, Jesaja → Isaiah, etc.)
- 3-panel layout: Chapter grid → Verse list → Word analysis
- Hebrew text displayed RTL with POS color-coded word chips
- Word annotation table (Word, Lex, POS, Gloss)
- Back navigation from book → all books

#### Query Lab Section (MAIN FEATURE)
- Query editor with dark terminal-style frame, ⌘+Enter shortcut
- 8 clickable example queries (Qal perfect, proper nouns, Elohim in Genesis, wayyiqtol, feminine singular nouns, Hiphil verbs, gloss search, Niphal perfect)
- Query syntax reference card
- Full-text search results showing Hebrew text with POS color coding and amber highlights for matched words
- Expandable results with word-by-word annotation tables (word, lex, POS, gloss, stem, tense)
- Pagination with 25 results per page, max 500 total matches
- Search message showing match count and books searched

#### Lexicon Section
- Searchable, sortable table of all 8,769 lexemes
- Columns: Lexeme (transliterated), Hebrew, Gloss, POS (color-coded), Frequency
- Click a lexeme to jump to Query Lab with pre-filled search
- Pagination (50 per page)

#### API Reference Section
- Updated with BHSA-specific Python examples
- 4 API method documentation cards with syntax-highlighted code
- Quick Start example with verb stem counting
- Installation instructions

#### Footer
- ETCBC BHSA credit with external link
- CC BY-NC 4.0 license
- Context-Fabric branding

### 4. Layout (`src/app/layout.tsx`) — Updated
- Updated metadata for BHSA corpus explorer
- Enhanced description and keywords

## Data Architecture
- `public/data/books.json` — Book list with stats
- `public/data/books/{BookName}.json` — Full word-level data per book (39 files)
- `public/data/search/{BookName}.json` — Compact search index per book (39 files)
- `public/data/lexicon.json` — All 8,769 unique lexemes
- `public/data/feature-meta.json` — Feature descriptions, value mappings, statistics

## Technical Decisions
- Server-side query parsing and filtering for performance (no client-side data loading)
- Pre-built search index files for fast verse-level filtering without loading full word data
- Lazy loading: books only loaded when selected, search only when queried
- POS color system using CSS classes for consistent visual coding
- RTL Hebrew text with proper Unicode support and serif font stack
- Search limited to 500 matches to prevent memory issues
- Book display name mapping (Latin BHSA names → English names)

## Files Modified/Created
- `src/app/page.tsx` — Complete rewrite (7 sections, ~900 lines)
- `src/app/globals.css` — Added Hebrew RTL + POS colors + animations
- `src/app/layout.tsx` — Updated metadata
- `src/app/api/books/route.ts` — New
- `src/app/api/book/route.ts` — New
- `src/app/api/verse/route.ts` — New
- `src/app/api/search/route.ts` — Major rewrite
- `src/app/api/lexicon/route.ts` — New
- `src/app/api/stats/route.ts` — New

## Quality
- `bun run lint` passes with zero errors
- All API routes tested and working (200 responses)
- App compiles and renders successfully on port 3000

---

## Date: 2026-04-13 (Session 3)

## Summary
Added two major features to the Context-Fabric web app: Chapter Indentation View in the Corpus Explorer and Syntax Tree by Chapter view. Both features allow users to view entire chapters at a glance instead of one verse at a time.

## What was built

### 1. New API Endpoint: `/api/trees/chapter` (`src/app/api/trees/chapter/route.ts`)
- Accepts `?book=X&chapter=Y` query parameters
- Loads the tree JSON file for the given book from `public/data/trees/`
- Filters all verse trees for the specified chapter, sorted by verse number
- Returns `{ book, chapter, verses: TreeVerse[] }`
- Verified: Genesis chapter 1 returns all 31 verse trees correctly

### 2. Chapter Indentation View (Corpus Explorer)
- Added `explorerViewMode` state (`'list' | 'chapter'`) with toggle buttons
- **List mode** (default): Original verse list with truncated Hebrew text
- **Chapter mode**: Full chapter reading view with:
  - Verse numbers in a fixed-width right-aligned column (`w-7 text-right tabular-nums`)
  - Full Hebrew text for every verse flowing naturally with `dir="rtl"`
  - Words color-coded by part of speech using existing `getPosClass()` helper
  - Clicking any verse loads it in the Word Analysis panel (highlighted with cyan border)
  - Scrollable container (`max-h-[500px]`)

### 3. Syntax Tree Chapter View
- Added `treeViewMode` state (`'verse' | 'chapter'`), `chapterTrees`, `chapterTreeLoading`, `expandedChapterVerses` state
- Added `loadChapterTrees()` callback that fetches `/api/trees/chapter`
- Added a "View Chapter" button (outline style, cyan accent) next to the existing "Show Tree" button
- Chapter mode displays:
  - Header with book/chapter badge, verse count, and Expand All / Collapse All toggle
  - Scrollable list of all verse trees (`max-h-[700px]`)
  - Each verse shows: reference badge, full Hebrew text with POS-colored words, phrase type badges, and chevron for expand/collapse
  - Expanded view shows clause-by-clause breakdown with phrase cards (type badges, function labels, Hebrew words with glosses)
  - All verse trees are independently collapsible/expandable

## Files Modified/Created
- `src/app/api/trees/chapter/route.ts` — New API endpoint
- `src/app/page.tsx` — Updated with chapter indentation view and chapter syntax tree view

## Quality
- ESLint passes with zero errors
- API endpoint verified (Genesis 1 returns 31 verse trees)
- Dev server compiles successfully

---

## Date: 2026-04-13 (Session 4)

## Summary
Added a Syntactical Indentation by Chapter view to the Syntax Tree section. This new display mode shows the entire chapter's syntactic structure as a continuously indented hierarchy — verse > clause > phrase > words — making it easy to read the syntactic flow of a chapter at a glance.

## What was built

### Syntactical Indentation Mode (Syntax Tree Section)
- Added `treeChapterDisplay` state (`'cards' | 'indent'`) with a toggle switcher in the sidebar
- **Cards mode** (default): Existing collapsible card-based chapter tree view
- **Indented mode**: New hierarchical indentation view where each verse is displayed with:
  - Verse reference badge and clause count header
  - Flat Hebrew text line (POS color-coded, RTL) for quick reading
  - Indented clause structure below:
    - **Clause level**: Type badge (e.g., `xQtX`) + label (e.g., "X-Qtl-Wayyiqtol") in a cyan-accented bar
    - **Phrase level** (indented `ml-4`): Phrase type badge (VP/NP/PP etc. with color coding), function label (Predicate/Subject/Object), determination status, and slot range
    - **Word level** (indented `ml-8`): Hebrew words with POS colors and glosses in parentheses
    - **Subphrase level** (further indented): Words within subphrases with left-border accent
  - Each verse separated by a subtle border divider
  - Full chapter scrollable in `max-h-[700px]` container

## Files Modified
- `src/app/page.tsx` — Added indentation mode toggle, indented rendering component

## Quality
- ESLint passes with zero errors

---

Task ID: 5
Agent: Main
Task: Add AI Chat mode to Query Lab for natural language querying

Work Log:
- Created `/api/query/chat/route.ts` API endpoint that uses z-ai-web-dev-sdk to translate natural language questions to Context-Fabric DSL queries
- Added comprehensive system prompt with all BHSA features, book names, and query format examples
- API returns: the generated DSL query, human-readable interpretation, and search results (up to 25)
- Modified `src/app/page.tsx` to add a dual-mode Query Lab with DSL Editor and AI Chat toggle
- Added ChatMessage type, chat state management, auto-scroll, and send function
- Chat UI includes: message bubbles, typing indicator, generated DSL display with copy button, results preview with up to 5 verse results
- Sidebar dynamically switches between example DSL queries and example natural language questions based on mode
- ESLint passes with zero errors

Stage Summary:
- New files: `src/app/api/query/chat/route.ts`
- Modified files: `src/app/page.tsx`
- Feature: Users can now query the BHSA database using plain English questions via AI-powered translation to DSL

---

Task ID: 6
Agent: Main
Task: Fix AI Chat query accuracy with validation, auto-correction, and retry

Work Log:
- Identified 5 major accuracy issues in the chat API: wrong feature values (hith vs hit, deity vs god, place vs topo), no book name aliases (Isaiah vs Jesaja), no query validation, no auto-retry on 0 results, no user feedback loop
- Completely rewrote `/api/query/chat/route.ts` with:
  - **Accurate feature values** loaded from actual BHSA database (vs=hit not hith, nametype=topo not place, nametype=god not deity, etc.)
  - **Book name aliases** (30+ mappings: Isaiah→Jesaia, Numbers→Numeri, Song of Solomon→Canticum, 1 Samuel→Samuel_I, etc.)
  - **Query validation** (`validateAndCorrectQuery`) that checks all feature values against the real database values and auto-corrects common AI mistakes
  - **Common corrections dictionary** mapping frequent AI errors to correct values (hith→hit, deity→god, place→topo, etc.)
  - **Auto-retry logic**: if 0 results, tries (1) removing book filter to search all books, (2) broadening gloss to first word
  - **Correction notes** returned to frontend so users see what was auto-fixed
  - **Improved system prompt** with exact valid values, clear formatting, and 40+ translation examples
  - **Lower temperature** (0.05) for more deterministic output
- Updated frontend to show: correction notes (amber warning bar), "Use in DSL" button (opens generated query in DSL Editor), and "No results" message with guidance
- ESLint passes with zero errors

Stage Summary:
- Accuracy significantly improved through validation layer, auto-correction, and retry
- Files modified: `src/app/api/query/chat/route.ts`, `src/app/page.tsx`
- Key fixes: correct BHSA feature values, book name aliases, query validation, auto-retry, user feedback

---

Task ID: 7
Agent: Main
Task: Add detailed morphological analysis display to search results

Work Log:
- Added ps, st, nametype, language, root fields to the BHSA search index parser
- Regenerated all 39 search JSON files with the new fields (41.9 MB total)
- Updated SearchResultVerse interface with ps, st, nametype, language, root arrays
- Created comprehensive label maps for all BHSA features (SP, VS, VT, GN, NU, PS, ST, nametype)
- Added VS_VOICE mapping (Active/Passive/Reflexive derived from verb stem)
- Added VT_MOOD mapping (Indicative/Volitive/Infinitive/Participle/Narrative derived from tense)
- Built new MorphAnalysis component that displays each word as a structured card with:
  - Header: Hebrew word, lexeme, root, gloss
  - Function (POS with color badge + full label)
  - Stem + Voice (for verbs only)
  - Tense + Mood (for verbs only)
  - Person (for verbs only)
  - Gender, Number (always shown)
  - State (for nouns/adjectives)
  - Name Type (for proper nouns)
  - Language
- Replaced flat table in expanded search results with MorphAnalysis cards
- ESLint passes with zero errors

Stage Summary:
- Files modified: bhsa-data/parse_bhsa.py, src/app/page.tsx
- Data regenerated: all 39 search JSON files in public/data/search/
- New component: MorphAnalysis — structured morphological analysis cards
---
Task ID: 1
Agent: main
Task: Add inline morphological analysis display to search results (Function, Stem, Form, Person, Number, Gender)

Work Log:
- Read and analyzed existing codebase: page.tsx (1886→1900+ lines), search API, feature metadata
- Found existing MorphAnalysis component (expandable per-word) in DSL results, but hidden behind click
- Found AI Chat results had NO morphological analysis at all
- Added VS_ACTION constant mapping 20 verb stems to action types (Simple, Causative, Intensive, etc.)
- Created CompactMorphInline component showing structured morph fields for highlighted/matched words
- Component displays: Function (POS + label), Stem (Action, Voice), Form (Tense, Mood), Person, Number, Gender
- Verb-specific fields (Stem, Form/Action/Voice/Mood/Tense, Person) only shown when sp=verb
- Added CompactMorphInline to DSL Editor results (always visible below each verse card for highlighted words)
- Added CompactMorphInline to AI Chat results (same inline display for highlighted words)
- Build passed successfully with no errors

Stage Summary:
- New component: CompactMorphInline at line ~249 in page.tsx
- New constant: VS_ACTION at line ~214 in page.tsx
- DSL Editor results: inline morph now always visible for highlighted words (line ~1130)
- AI Chat results: inline morph now shown for highlighted words (line ~1270)
- Existing expandable MorphAnalysis (all words) preserved in DSL Editor
