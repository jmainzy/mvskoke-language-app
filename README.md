# Mvskoke Language App

Language Learning App for the Mvskoke (Muscogee/Creek) Language

## Installation

Download this repo and also the [readalong-flutter](https://github.com/jmainzy/readalong-flutter) repo.

Update the reference for the readalong-flutter repo in pubspec.yaml.

To build, run:
`flutter run`

## Story Word Indexing

If you have an updated lexicon, you'll need to generate generate the sense ID to headword and definition index from a lexicon export:

```sh
python3 tools/build_sense_index.py /path/to/lexicon_search.jsonl
```

To do word indexing, you'll also need to install the `mvskoke-lemmatizer` repo.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install ../mvskoke-lemmatizer
python3 tools/extract_story_text.py path/to/story.readalong
python3 tools/build_story_index.py path/to/story.txt
```

To update the index for the stories:

```
cd tools
source .venv/bin/activate
bash index_readalongs.sh
```

Pass `--lexicon` to that script if needed.
It uses temporary text files and writes a JSON file beside each source. The
extractor and indexers overwrite their output files; save any manual edits
before rerunning. Existing story indexes are not automatically regenerated
and may contain older formats until rerun.

### Corrections:

For per-story corrections, place `story_words.tsv` beside `story.readalong`. Add words and definitions to override.
