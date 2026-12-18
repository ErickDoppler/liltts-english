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
