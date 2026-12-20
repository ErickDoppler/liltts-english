# liltts-english

English for [liltts](https://github.com/skypro1111/liltts) by skypro1111: a text front end (Python and JavaScript),
an installer that adds it to a copy of liltts, and a browser demo. The voice models and audio samples are at
https://huggingface.co/erickdoppler/liltts-english

There are two English models. Neither has emotions or style tags, both are mono 24 kHz and run on the processor, and
each is a model of its own next to the Ukrainian one.

| | **v2** | **first model** |
|---|---|---|
| voices | 6: `am_eric`, `am_liam`, `af_bella`, `af_heart`, `af_river`, `af_sarah` | 247, named `L<reader id>` |
| learned from | speech made with [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | LibriTTS-R recordings of real readers |
| liltts commit | `cbd180b` | `679f22a` |
| files on Hugging Face | folder `v2/` | top folder |

In the browser and in `voices.json` the v2 voices are called Eric, Liam (men), Bella, Heart, River and Sarah (women).

## Python, v2

```
git clone https://github.com/skypro1111/liltts
git -C liltts checkout cbd180b
git clone https://github.com/ErickDoppler/liltts-english
python liltts-english/install.py liltts liltts-en
pip install -e liltts-en huggingface_hub
hf download erickdoppler/liltts-english v2/liltts-english-v2.pt --local-dir .
liltts speak --checkpoint v2/liltts-english-v2.pt --text "Hello there." --voice af_heart --output hello.wav
liltts speak --checkpoint v2/liltts-english-v2.pt --text . --output . --list-voices
```

`install.py` leaves your liltts folder as it is and writes a new one. It was tested with the commits named above;
later liltts changes may need changes here.
Use a separate Python environment: a copy made this way reads English and no longer Ukrainian.
On Windows set `PYTHONUTF8=1` first, or printing the sound symbols can fail.

## Python, first model

The same steps with `git -C liltts checkout 679f22a`, the file `liltts-english.pt` and a voice such as `L1088`.

## Browser

Fetch the model files. For v2:

```
hf download erickdoppler/liltts-english v2/model.onnx v2/voices.json v2/cmudict.dict.gz --local-dir dl
```

and copy the three files from `dl/v2` into `web/model/`. For the first model:

```
hf download erickdoppler/liltts-english model.onnx voices.json cmudict.dict.gz --local-dir web/model
```

Put ONNX Runtime Web 1.20.1 (`ort.wasm.min.js`, `ort-wasm-simd-threaded.mjs`, `ort-wasm-simd-threaded.wasm`) into
`web/vendor/ort-1.20.1/`; liltts' own `web/fetch_assets.sh` fetches the same three files. Then serve the `web` folder
over `localhost` or HTTPS, for example `python -m http.server 8000 --directory web`.

In your own page: load `en-frontend.js`, call `EnFrontend.install(dictionaryText)` once, then
`EnFrontend.phonemize(text, symbols)`, which gives `ids` and `stress` for the model's `tokens` and `stress` inputs.
`web/worker.js` shows the whole call. The v2 voices take little or no notice of the `pitch_shift` input.

`english.py` and `en-frontend.js` must read a text the same way. Change both or neither.

## Training further

The first model: `libritts.py` makes the recording lists from [LibriTTS-R](https://www.openslr.org/141/), and training
follows the liltts instructions in the installed copy (set the path of `facebook/wav2vec2-lv-60-espeak-cv-ft` as they
describe). v2 was trained with the Voice Trainer of
[Dopplers LLM Play](https://github.com/ErickDoppler/Dopplers-LLM-Play) (folder `trainer/`).

## Licence and credits

- The code here: Apache-2.0 (`LICENSE`), Copyright 2026 Erick Doppler.
- liltts: skypro1111, Apache-2.0 code, MIT weights. Vocoder of v2: Vocos, MIT.
- `cmudict.dict`: the CMU Pronouncing Dictionary, BSD 2-clause (`cmudict.LICENSE`).
- The first model learned from LibriTTS-R by Koizumi et al., CC BY 4.0.
- v2 learned from speech made with Kokoro-82M (Apache-2.0). The sentences came from
  [Tatoeba](https://tatoeba.org) (CC BY 2.0 FR), LibriTTS-R transcripts (CC BY 4.0) and Project Gutenberg books.
