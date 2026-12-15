# anki-repo

Shared Anki packages plus a fast generator that builds them from plain text or JSON.

## Contents

| Path | Description |
| --- | --- |
| `implementation_plan.md` | Spec for the Anki-compatible flashcards workspace |
| `school.json` / `school.apkg` | Single package with a `School` root deck and nested grade/subject subdecks |
| `grade11.json` / `grade11.apkg` | Exhaustive Grade 11 Agriculture deck: 2,188 notes across all 16 units and their numbered topic subdecks |
| `grade11-biology.json` / `grade11-biology.apkg` | Exhaustive Grade 11 Biology deck: 1,600 notes (mixed basic/cloze) across all 6 units and their numbered topic/subtopic subdecks |
| `src/` | Rust implementation of `apkggen` (library + CLI) |
| `tests/cli.rs` | Rust integration tests |
| `apkggen.py` | Original Python implementation, kept as a reference |
| `tests/test_apkggen.py` | Python reference tests |

## Build and run (Rust)

Requires a stable Rust toolchain. SQLite is compiled into the binary, so there is no runtime dependency.

```bash
cargo build --release
./target/release/apkggen cards.txt
./target/release/apkggen cards.json -o decks/example.apkg -d "Example Deck" -t "example,shared"
./target/release/apkggen basic_cards.txt cloze_cards.json -o combined.apkg
./target/release/apkggen cloze.txt -m cloze
```

| Flag | Effect |
| --- | --- |
| `-o, --output PATH` | Output `.apkg` path; defaults to the first input's directory |
| `-d, --deck NAME` | Deck name for every input; overrides a name declared in JSON |
| `-m, --model {basic,cloze}` | Note type for `.txt` input; overrides a model declared in JSON |
| `-t, --tags TAGS` | Comma- or semicolon-separated tags added to every card |
| `--compression {balanced,fast,best}` | Deflate level 6, 1, or 9 (default: balanced) |

With one input the default output is `<input-stem>.apkg`; with several inputs it is `decks.apkg`. Multiple inputs are combined into one package with one deck per file, unless `--deck` merges them all.

## School deck

`school.apkg` is generated from `school.json`. It contains 22 test cards across one root deck and five subdecks, using Anki's `::` hierarchy so the site renders them as a tree:

```text
School
├── School::Grade 9
├── School::Grade 10::Math
├── School::Grade 10::English
├── School::Grade 10::Physics
└── School::Grade 12
```

Rebuild it with:

```bash
./target/release/apkggen school.json -o school.apkg
```

## Grade 11 Agriculture deck

`grade11.apkg` is generated from `grade11.json`, which follows the multi-deck JSON format documented below. It covers all 16 units of the Grade 11 Agriculture student textbook. Deck names use `School::Grade 11::Agriculture::Unit NN::X.Y[::X.Y.Z] Topic`, so Anki renders the grade, subject, units, and numbered topics as nested subdecks. Unit numbers are zero-padded (`01`–`16`), and subtopics such as `1.4.1` sit under their parent topic `1.4`. Cards mix `basic` (explanations, comparisons, why/how) and `cloze` (terms, names, numbers, definitions, steps) notes, chosen by the kind of information. All cards carry the `grade11`, `agriculture`, `ethiopia`, `curriculum` and per-unit tags.

```text
School::Grade 11::Agriculture
├── Unit 01::1.1 Definition of Common Terms Used in Crop Production
├── Unit 01::1.4 Classification of Crop Plants::1.4.1 Major food crops
├── Unit 09::9.4 Milk Production and Processing::9.4.2 Milk processing
└── Unit 16::16.4 Indigenous knowledge in nutrition sensitive agriculture
```

Rebuild it with the Rust binary or the Python reference:

```bash
./target/release/apkggen grade11.json -o grade11.apkg
python3 apkggen.py grade11.json -o grade11.apkg
```

## Grade 11 Biology deck

`grade11-biology.apkg` is generated from `grade11-biology.json`. It covers all 6 units of the Grade 11 Biology student textbook (Biology and Technology; Animals; Enzymes; Genetics; The Human Body Systems; Population and Natural Resources). Deck names use `School::Grade 11::Biology::Unit NN::X.Y[::X.Y.Z] Topic`, with zero-padded unit numbers and numbered subtopics nested under their parent topics. Cards are a mix of `basic` (explanations, comparisons, processes, why/how) and `cloze` (terms, names, numbers, definitions, lists/steps) notes. All cards carry `grade11`, `biology`, `ethiopia`, `curriculum`, and per-unit tags.

```text
School::Grade 11::Biology
+-- Unit 01::1.2 Biology and technology::1.2.1 The benefits of biology to technology
+-- Unit 03::3.2 Properties and functions of enzymes::3.2.2 The function of enzymes
+-- Unit 04::4.7 Non-Mendelian inheritance::4.7.1 Co-dominance, Incomplete dominance and Multiple alleles
+-- Unit 06::6.5 Impact of human activities on the environment::6.5.4 Ozone layer depletion
```

Rebuild it with:

```bash
python3 apkggen.py grade11-biology.json -o grade11-biology.apkg
```

## `.txt` format

Each non-empty paragraph (blank-line separated) is one card. Lines starting with `#` are ignored.

```text
# Capital cities
Capital of Japan::Tokyo

What does HTTP stand for?
HyperText Transfer Protocol

Largest ocean::Pacific Ocean
```

The first line may use `Question::Answer`, or put the question on the first line and the answer on the lines below it. Multi-line answers are joined with `<br>` so they render correctly in Anki. A card missing either side is an error.

For cloze notes, every non-empty line is a card and must contain at least one `{{c1::...}}` marker:

```text
The {{c1::capital}} of Japan is Tokyo.
{{c1::Paris}} is the capital of {{c2::France}}.
```

## `.json` format

Either a bare list of card objects, or an object with a `cards` list plus optional `deck`, `model`, and `tags`:

```json
{
  "deck": "Example Deck",
  "model": "basic",
  "tags": ["example"],
  "cards": [
    { "question": "Capital of Japan?", "answer": "Tokyo", "tags": ["geography"] },
    { "front": "Largest ocean?", "back": "Pacific Ocean" },
    { "q": "Symbol for gold?", "a": "Au" }
  ]
}
```

Accepted field names are `question` / `front` / `q` and `answer` / `back` / `a`. A plain string in the `cards` list is treated as the question for basic notes.

For `"model": "cloze"`, use `text` / `front` / `q` for the cloze text and optional `extra` / `back` / `a` for the answer-side note. Plain strings are treated as cloze text.

```json
{
  "deck": "Cloze Practice",
  "model": "cloze",
  "cards": [
    { "text": "The {{c1::sky}} is blue.", "extra": "During the day" },
    "Anki uses {{c1::FSRS}} scheduling."
  ]
}
```

Per-card `tags` are merged with top-level `tags` and `--tags`. Spaces in tags become underscores.

To define several decks in one file, use a top-level `decks` list. Each entry accepts `name` (or `deck`), `model`, `tags`, and `cards`; top-level `tags` and `model` are inherited. Deck names containing `::` become Anki subdecks:

```json
{
  "tags": ["school"],
  "decks": [
    { "name": "School::Grade 10::Math", "cards": [{ "question": "2 + 2?", "answer": "4" }] },
    { "name": "School::Grade 10::Physics", "cards": [{ "question": "SI unit of force?", "answer": "Newton" }] }
  ]
}
```

## How it works

1. `generate()` reads every input file and parses them in parallel with Rayon. Dispatch is by extension: `parse_txt_bytes()` or `parse_json_bytes()`.
2. The text parser is a single pass over `str::lines()` with a reusable block buffer; comments are skipped and `::` is split with `split_once()`. Cloze ordinals are found with a byte-level scanner, not a regex. JSON is decoded straight from bytes with `serde_json`, keeping field values as borrowed `&str` until a card needs to be owned.
3. Each card is normalized to two fields plus tags. Deck names resolve from `--deck`, then the JSON `deck` field, then the input filename with underscores replaced by spaces. Cards with the same deck name are merged.
4. `write_package()` creates a temporary SQLite database with the Anki 2.1 schema, then writes the `col`, `notes`, and `cards` rows inside one transaction using reused prepared statements. `journal_mode=OFF`, `synchronous=OFF`, and `temp_store=MEMORY` remove transaction overhead for this throwaway database.
5. Note GUIDs are Anki's base91 encoding of the first eight bytes of SHA-256 over `field0__field1`. Model and deck IDs are stable SHA-256-derived integers, so regenerating a deck produces IDs Anki can update cleanly. The base91 conversion uses a fixed stack buffer.
6. Cloze notes produce one card per distinct cloze ordinal (`c1` → `ord 0`, `c2` → `ord 1`), matching genanki and Anki.
7. The database is streamed into a ZIP through 1 MiB buffered readers/writers alongside a `media` manifest of `{}`. No intermediate ZIP is created. The release profile uses `opt-level = 3`, 16 codegen units, `panic = "abort"`, and strips symbols.

The output is Anki-compatible: note GUIDs, `\x1f` field encoding, tags, model JSON, deck JSON, and card rows match the Python/genanki reference for the same input (only timestamps differ). Open the result in Anki with `File > Import`.

## Performance

Measured on 50,000 basic cards on the same machine:

| Implementation | Time | Package size |
| --- | --- | --- |
| Python (`apkggen.py`) | 13.3 s | 12 MB |
| Rust release, balanced deflate | 2.07 s | 2.9 MB |

The main wins are parallel parsing, no regex, borrowed JSON strings, one SQLite transaction with prepared statements, and streaming ZIP output.

## Tests

```bash
cargo test
python3 -m unittest discover -s tests -v
```

The Rust tests cover text and JSON parsing, cloze ordinals, tag merging, error handling, and the SQLite contents of generated packages. The Python suite remains as a cross-check for the reference implementation.
