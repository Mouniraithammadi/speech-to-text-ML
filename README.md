# Speech Recognition with Wav2Vec2

This collection explores how to train a model to turn spoken audio into text. The notebooks cover different training dataset sizes.

## Comparing experiments

Start with the smallest dataset and use the same held-out recordings across runs. Record the audio duration, hardware, training time and word error rate for each run.

## Example evaluation

For a reference transcript of “open the blue door” and a prediction of “open the door”, one word was deleted out of four. This illustrative example gives a word error rate of 25%.

## Notebook guide

Start with [the ASR notebook](asr_%281%29_%281%29.ipynb) for speech recognition. [deepSpeech.ipynb](deepSpeech.ipynb) is a separate experiment. Keep generated checkpoints in distinct directories so one run cannot overwrite another.

For a reproducible comparison, use one row per run.

| Checkpoint | Training audio (hours) | Test split | Word error rate | Runtime |
| --- | --- | --- | --- | --- |
| Baseline | — | — | — | — |
| Larger dataset | — | — | — | — |

---

**Topics** · [python](https://github.com/topics/python) · [speech-recognition](https://github.com/topics/speech-recognition) · [wav2vec2](https://github.com/topics/wav2vec2) · [machine-learning](https://github.com/topics/machine-learning) · [jupyter-notebook](https://github.com/topics/jupyter-notebook)
