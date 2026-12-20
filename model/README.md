---
language: en
license: mit
library_name: liltts
base_model: skypro1111/liltts
base_model_relation: finetune
pipeline_tag: text-to-speech
tags:
  - liltts
  - onnx
---

# liltts English

An English voice model for [liltts](https://github.com/skypro1111/liltts). 247 voices, about 14 million parameters,
24 kHz mono, runs on the processor and in the browser. Code and instructions: https://github.com/ErickDoppler/liltts-english

## New: v2, six voices (folder `v2/`)

A second English model, built with liltts v2: Eric and Liam (men), Bella, Heart, River and Sarah (women). It learned from
speech made with [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache-2.0), not from recordings of real
people. No emotions or style tags. 24 kHz mono. No formal listening test was made.

Each of them says: "Hello there. The meeting starts at 9:30 on March 3rd. Would you like to hear a story about the
quiet little village?"

| voice | | sample |
|---|---|---|
| Eric | man | <audio controls src="https://huggingface.co/erickdoppler/liltts-english/resolve/main/v2/samples/eric.wav"></audio> |
| Liam | man | <audio controls src="https://huggingface.co/erickdoppler/liltts-english/resolve/main/v2/samples/liam.wav"></audio> |
| Bella | woman | <audio controls src="https://huggingface.co/erickdoppler/liltts-english/resolve/main/v2/samples/bella.wav"></audio> |
| Heart | woman | <audio controls src="https://huggingface.co/erickdoppler/liltts-english/resolve/main/v2/samples/heart.wav"></audio> |
| River | woman | <audio controls src="https://huggingface.co/erickdoppler/liltts-english/resolve/main/v2/samples/river.wav"></audio> |
| Sarah | woman | <audio controls src="https://huggingface.co/erickdoppler/liltts-english/resolve/main/v2/samples/sarah.wav"></audio> |

| file in `v2/` | for |
|---|---|
| `model.onnx`, `voices.json`, `cmudict.dict.gz` | ONNX Runtime, including the browser demo |
| `liltts-english-v2.pt` | Python, and further training |
| `NOTICE.txt` | credits and licences |

Browser demo: in the [GitHub project](https://github.com/ErickDoppler/liltts-english) run
`hf download erickdoppler/liltts-english --include "v2/model.onnx" "v2/voices.json" "v2/cmudict.dict.gz" --local-dir dl`
and copy the three files from `dl/v2` into `web/model`.

Python: v2 needs a liltts v2 copy with the English front end. `install.py` of that project is for the first model
only; use `trainer/english/make_code.py <liltts v2 folder> <new folder>` from
[Dopplers LLM Play](https://github.com/ErickDoppler/Dopplers-LLM-Play), set `LILTTS_CMUDICT` to a `cmudict.dict` file
and `LILTTS_AUTO_STRESS=0`, then `python -m liltts speak --checkpoint liltts-english-v2.pt --voice af_heart ...`.
The voices are called `am_eric`, `am_liam`, `af_bella`, `af_heart`, `af_river`, `af_sarah` there.

Training text: Tatoeba (CC BY 2.0 FR), LibriTTS-R transcripts (CC BY 4.0) and Project Gutenberg books.

The sections below describe the first model (247 voices).

## Listen

Four of the 247 voices say: "Hello there. The meeting starts at 9:30 on March 3rd. Would you like to hear a story
about the quiet little village?"

| voice | | sample |
|---|---|---|
| L1088 | woman | <audio controls src="https://huggingface.co/erickdoppler/liltts-english/resolve/main/samples/L1088.wav"></audio> |
| L6147 | woman | <audio controls src="https://huggingface.co/erickdoppler/liltts-english/resolve/main/samples/L6147.wav"></audio> |
| L6209 | man | <audio controls src="https://huggingface.co/erickdoppler/liltts-english/resolve/main/samples/L6209.wav"></audio> |
| L8088 | man | <audio controls src="https://huggingface.co/erickdoppler/liltts-english/resolve/main/samples/L8088.wav"></audio> |

## Use it

```
git clone https://github.com/skypro1111/liltts
git clone https://github.com/ErickDoppler/liltts-english
python liltts-english/install.py liltts liltts-en
pip install -e liltts-en huggingface_hub
hf download erickdoppler/liltts-english liltts-english.pt --local-dir .
liltts speak --checkpoint liltts-english.pt --text "Hello there." --voice L1088 --output hello.wav
```

On Windows set `PYTHONUTF8=1` first. For the browser, see the GitHub page.

## Files

| file | for |
|---|---|
| `liltts-english.pt` | Python, and further training |
| `model.onnx` | ONNX Runtime, including in the browser |
| `voices.json` | sound symbols, limits, and the voices with their index and gender |
| `cmudict.dict.gz` | the pronunciation dictionary for the browser front end (`cmudict.LICENSE`) |

## How it was made

The Ukrainian base voice of [skypro1111/liltts](https://huggingface.co/skypro1111/liltts) (MIT) was trained further on
LibriTTS-R `train-clean-100`: about 42 hours of speech, 27,423 recordings. 104,000 steps for the base voice, then
20,000 and 20,000 for the two audio stages. The five base voices are removed from this file.

## Limits

- No emotions or style tags.
- English only.
- Words missing from the dictionary are read by simple spelling rules and can come out wrong.
- Quality differs between voices: readers with more recordings had more training. No listening test was made.

## Credits and use

- **LibriTTS-R** by Koizumi et al., [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), https://www.openslr.org/141/,
  made from LibriVox readings.
- **liltts** by skypro1111.
- **CMU Pronouncing Dictionary**, BSD 2-clause.

The voices are modelled on real people who read for LibriVox. They do not endorse this model. Do not use a voice to
pretend to be its reader or anyone else, or to mislead.
