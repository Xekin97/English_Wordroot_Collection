# English Wordroot Collection

[简体中文](README.md) | English

A dataset of English roots, prefixes, suffixes, and other word-forming elements. Each record includes an English meaning and example words for root lookup, vocabulary study, and word selection.

The collection flattens source entries that associate multiple roots with a shared group of examples into separate records, each with its own example list. Related variants may share examples, while roots with the same spelling but different meanings are stored separately and distinguished by `id`.

The dataset contains **8,892 root and affix records**, **34,772 distinct example words or phrases**, and **50,355 root–example relationships**. Examples are deduplicated case-sensitively; an example associated with multiple roots is counted once.

## Data files

| Directory | Contents |
| --- | --- |
| [json/](json/) | Complete root records, including related roots. |
| [csv/](csv/) | Common root fields; files use UTF-8 with BOM. |
| [word-roots/](word-roots/) | A reverse index from words to roots, including root meanings and related examples. |
| [notes/](notes/README.md) | Sources, licenses, and supplementary records (in Chinese). |

The root JSON and CSV files are sorted by root spelling, ignoring case, and then by `id`. They are numbered from `roots-001` to `roots-009`, with at most 1,000 records per file and 892 in the last file. In CSV files, examples are separated by ` | `. Concatenate the JSON arrays in order to obtain the complete dataset. When combining CSV files, keep only one header row.

## Find examples by root

This example reads all JSON shards and finds records whose displayed root is `port`:

```python
import json
from pathlib import Path

roots = []
for path in sorted(Path("json").glob("roots-*.json")):
    roots.extend(json.loads(path.read_text(encoding="utf-8")))

for item in roots:
    if item["root"].casefold() == "port":
        print(item["id"], item["meaning"], item["example"])
```

A `root` value may occur in multiple records; for example, `port` has different meanings. Use `id` when storing or linking records.

## Find roots by word

[word-roots/](word-roots/) maps words, phrases, or grouped names to lists of root records. For example, `airport` maps to `air` and the harbor sense of `port`. A word may map to multiple roots or to different senses of the same spelling. Each reverse-index record contains:

- `id`: the root record's ID.
- `root`: the root spelling.
- `meaning`: the root's English meaning.
- `peers`: the root's complete list of original examples.

The index preserves case, spaces, and punctuation. It does not infer roots for words that are absent from the index and variant table. A small number of names or expressions containing digits are grouped by form: for example, `1,2-didehydrobenzene` is grouped under `didehydrobenzene`, and `50-burger` under `burger`. [word-variants.json](word-roots/word-variants.json) records the original names, while `peers` retains the original examples from the root data. Grouping does not mean that different numeric variants identify the same object or have the same meaning.

The reverse index has 35 JSON shards, each containing at most 1,000 words. [manifest.json](word-roots/manifest.json) records the word count, first and last word, and checksum for each shard. The bounds use Unicode code point order and can be used to locate a shard. This example accepts either an original name or its grouped form:

```python
import json
from pathlib import Path

directory = Path("word-roots")
manifest = json.loads((directory / "manifest.json").read_text(encoding="utf-8"))
variants = json.loads((directory / manifest["variants_file"]["file"]).read_text(encoding="utf-8"))
aliases = {name: key for key, names in variants.items() for name in names}
word = "1,2-didehydrobenzene"
key = aliases.get(word, word)

for part in manifest["parts"]:
    if part["first_word"] <= key <= part["last_word"]:
        words = json.loads((directory / part["file"]).read_text(encoding="utf-8"))
        for item in words.get(key, []):
            print(item["id"], item["root"], item["meaning"], item["peers"])
        break
```

## Root JSON fields

Each JSON shard contains an array of root records.

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Unique record identifier. |
| `root` | string | Displayed root spelling; not necessarily unique. |
| `source_form` | string | Source spelling, which may include hyphens or sense numbers. |
| `meaning` | string | English meaning of the root. |
| `class` | string | Category, such as `root`, `prefix`, `suffix`, or `combining_form`; other values include historical stems and lookup forms. |
| `origin` | string | Etymology or source information. |
| `example` | string[] | Example words or phrases associated with the record. |
| `family_id` | string | Root-family group identifier. |
| `related_root_ids` | string[] | IDs of other records in the same group. |
| `source_entry` | string | Underlying source entry or group name. |
| `pending_family_examples` | integer | Historical count of pending family examples. It has not been fully recalculated and is not a current pending total. |

CSV files contain `id`, `root`, `source_form`, `meaning`, `class`, `origin`, `source_entry`, and `example`. Use JSON for family relationships.

## Usage notes

- `meaning` describes the root. The examples do not identify which sense of the root each word uses, and not every sense of an example word is necessarily related to the root.
- Some examples represent sourced historical relatives or variants and cannot necessarily be segmented directly in modern English. Forms within the same `family_id` are not necessarily interchangeable. See the [example audit index](notes/edge-audit.json) for the sources and scope of individual relationships.
- Examples include proper names, archaic words, and specialist vocabulary. Filter them as needed. The dataset may still contain errors or omissions.
- See [held relationships](notes/held-relations.json) and [relationships with pending source attribution](notes/legacy-pending-relations.json) for unconfirmed source-specific relationships. The same word may have independently supported relationships under other senses.

## Sources

The collection is primarily compiled from [ECDICT](https://github.com/skywind3000/ECDICT), [morphemes](https://github.com/colingoldberg/morphemes), [generated-english-roots-list](https://github.com/WithEnglishWeCan/generated-english-roots-list), [engra](https://github.com/eslsoft/engra), and [LexiRoot](https://github.com/tcyeee/lexiroot).

Additional references include [MorphoLex-en](https://github.com/hugomailhot/MorphoLex-en), [MorphyNet](https://github.com/kbatsuren/MorphyNet), [etymology-db](https://github.com/droher/etymology-db), [Wiktionary / Kaikki.org](https://kaikki.org/dictionary/English/), [Merriam-Webster's Dictionary of Prefixes, Suffixes, and Combining Forms](https://www.spellingbee.com/sites/default/files/inline-files/Merriam-Webster%27s%20Dictionary%20of%20Prefixes%2C%20Suffixes%2C%20and%20Combining%20Forms.pdf), [WHO drug-naming resources](https://www.who.int/teams/health-product-policy-and-standards/inn), and other dictionaries and academic works. See [notes](notes/README.md) for source-specific and supplementary records.

## License

Original curation contributions that this project is entitled to license separately are available under [CC BY-NC 4.0](LICENSE). Attribution, share-alike, and other requirements applicable to upstream sources remain in effect; see the [third-party notices](notes/THIRD_PARTY_NOTICES.md) for sources and their licenses.
