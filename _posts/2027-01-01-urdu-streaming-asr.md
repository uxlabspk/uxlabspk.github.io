---
title: "How I Built a Live Urdu Speech Recognizer That Runs in Your Browser"
excerpt: "A 4.6M-parameter model that writes Urdu while you speak, handles English words in the middle of a sentence, and needs no server. Here is how it works, what it was trained on, and how it compares with Whisper."
category: "AI Experiments"
author: "Muhammad Naveed"
reading_time: "9 min read"
featured_image: "/uploads/urdu-asr/urdu-streaming-asr-cover.svg"
date: 2027-01-01 12:00:00 +0000
layout: post
---

Say "میرا mobile خراب ہے" to most small speech models and you will get nonsense back. They are weak at Urdu, and weaker still when an English word appears halfway through the sentence, which is how many of us in Pakistan speak every day.

I wanted something different: a model that writes Urdu **while you are still talking**, copes with mixed Urdu and English, and is small enough to run on an ordinary device without sending your voice anywhere.

The result is **Urdu Streaming ASR**. The speech model has 4.6 million parameters and takes up 18 MB. You can [try it in your browser](https://huggingface.co/spaces/prog-naveed/urdu-streaming-asr) right now. It downloads about 29 MB once, and after that your voice never leaves your device.

## What it does

- Writes live, in steps of 320, 640 or 1280 milliseconds
- Understands Urdu, and Urdu mixed with English
- Runs on a normal CPU, in Python or in a web page
- Works without a server

It does not add punctuation, and it writes numbers as words.

## The architecture

![Five steps from sound to Urdu text: sound picture, shrink, nine Conformer blocks, letter scores and word check](/uploads/urdu-asr/urdu-asr-architecture.svg)

The model is a **causal Conformer trained with CTC**. In plain words, this is what happens to your voice:

1. **Sound becomes a picture.** The audio is cut into 25 ms windows, one every 10 ms, and each is described by 80 frequency bands.
2. **The picture shrinks.** Two convolution layers reduce it to one frame per 40 ms, so there is less to process.
3. **Nine Conformer blocks listen.** Each block mixes attention, which looks across time, with convolution, which catches short sounds. This is where 95% of the parameters are.
4. **Each frame votes for a letter.** The output has only 45 symbols: 44 characters and a "blank" that means "nothing new yet". Larger models often choose from thousands of word pieces, and predicting letters keeps this last layer tiny.
5. **A language model checks the words.** It knows 80,000 Urdu words and which ones tend to follow each other.

| Part | Parameters |
|---|---|
| Convolution front end | 222,032 |
| 9 Conformer blocks (width 144, 4 heads) | 4,350,672 |
| Letter output | 6,525 |
| **Total** | **4,579,229** |

### Inside the encoder

![Detailed architecture: on the left, audio passes through log-mel features, two causal convolutions, a linear projection, nine Conformer blocks, the CTC output layer and beam search. On the right, one Conformer block is opened up into feed-forward, chunked self-attention, causal convolution, feed-forward and LayerNorm, with skip connections](/uploads/urdu-asr/urdu-asr-architecture-detailed.svg)

The encoder is everything between the sound features and the letter scores. For one 640 ms piece of speech, 64 frames of 80 numbers go in, and 16 frames of 144 numbers come out.

All nine Conformer blocks have the same design. Each one contains, in order:

1. **Feed-forward layer.** It widens every frame from 144 to 576 numbers and back again. Only half of its result is added.
2. **Chunked self-attention.** Four heads compare each frame with the rest of the current piece and the 64 frames before it. Rotary positions tell the model how far apart two frames are, so it can keep listening without running out of position numbers.
3. **Causal convolution.** A depthwise convolution looks at 15 frames, the current one and the 14 before it, to catch short sound patterns.
4. **A second feed-forward layer**, the same as the first, followed by a final LayerNorm.

Each of the four parts has a skip connection, which adds its input back to its output. This makes a deep network easier to train.

I used LayerNorm in the convolution part, where the original Conformer uses BatchNorm. LayerNorm works on one frame at a time, so it behaves the same in training and in live use.

To work live, each block only has to remember two things: the last 64 frames for attention and the last 14 for convolution. That memory has a fixed limit, so it does not keep growing as you talk.

There is no separate neural decoder. One small layer turns each frame into 45 letter scores, and the beam search does the rest.

## Making it live

![A timeline of 640 ms pieces: the model sees the current piece and four past pieces, but nothing that has not been heard yet](/uploads/urdu-asr/urdu-asr-live-streaming.svg)

Many speech models hear the whole recording before they write a word. That usually makes them more accurate, but it is useless for live captions.

Streaming has to be designed in from the start. Three choices made it possible:

- **Convolutions only look backwards.** They never use sound that has not arrived.
- **Attention has a short memory.** It sees the current piece and about 2.5 seconds before it.
- **Normalization is fixed.** Many systems adjust the volume using the whole clip. A live system has not heard the whole clip, so I use fixed values from the training data.

During training, the piece size changes at random. One model therefore supports several speeds, and you can choose between a faster response and slightly better accuracy.

Waiting longer helps less than I expected. On FLEURS, moving from 640 ms to 320 ms raised the word error rate by only 0.3 points, from 24.5% to 24.8%.

## The data

The final training run used about **163,000 clips** from two public datasets.

| Dataset | What it adds | Clips, approx. |
|---|---|---|
| [Common Voice 25, Urdu](https://commonvoice.mozilla.org) | Volunteers reading sentences aloud | 113,500 |
| [UrduSpeech](https://huggingface.co/datasets/ASLP-lab/UrduSpeech) | Natural speech: dramas, vlogs, interviews and more | 49,500 |

Reading and talking are very different. People reading aloud are slow and clear. People talking join words together, drop sounds and change their minds. A model trained only on reading struggles with real conversation, so both datasets matter.

The language model learned from **Urdu Wikipedia** and the training sentences. Text that overlapped my Common Voice and UrduSpeech test sentences was left out.

## Handling code switching

![The same sentence before and after: English words mobile phone and doctor are rewritten in Urdu script](/uploads/urdu-asr/urdu-asr-code-switching.svg)

More than half of the natural-speech clips I looked at had English words in their transcripts. At first I removed them, because the model only writes Urdu letters. That was a mistake. I was deleting exactly the kind of speech I wanted it to understand.

The fix was to write everything in **one script**, the way Urdu newspapers and shop signs already do:

- *mobile* becomes موبائل
- *doctor* becomes ڈاکٹر
- *discount* becomes ڈسکاؤنٹ

The transcripts contained more than 13,000 different English words, so I used two methods:

1. **A hand-made list of 1,398 words** with settled spellings, including names and abbreviations such as پی ٹی آئی.
2. **Pronunciation rules for the rest.** The CMU Pronouncing Dictionary says how a word sounds, and a set of rules turns those sounds into Urdu letters.

Together they covered over 99% of the English used. Clips where more than half of the words were English were still left out.

On a test set of mixed speech, word error fell from 53.8% to 41.4% after I added these clips and trained for longer. Mixed speech is still the hardest case, but it is no longer hopeless.

## Training for bad microphones

My old microphone hummed and sounded muffled. When I read the same test sentences into it and into a better one, the better microphone gave clearly better text.

Most people do not own a good microphone, so I damaged half of the training clips on purpose. Some were muffled, some had background noise or electrical hum, and some were recorded "too loud". The model learned to cope: in the final tests, a simulated bad microphone added less than 4 points of error.

## What the language model fixes

The speech model often hears the right sounds but spells them wrongly, or puts a space in the wrong place. A simple 3-gram language model repairs much of this.

| FLEURS, live at 640 ms | Word error |
|---|---|
| Speech model alone | 35.8% |
| With the language model | **24.5%** |

One bug taught me a lot here. At first, the decoder scored a word only when a space followed it. It discovered that it could avoid the check by *never writing a space*, and glued whole phrases together. Now every letter is checked as the word is being written.

## Benchmarks

### Accuracy

I ran every model on the same clips with the same text clean-up. English words were converted to Urdu script for all of them, so Whisper was not punished for writing "mobile" in English letters.

![Bar chart of word error rate on FLEURS Urdu: Whisper large-v3 Urdu-tuned 18.0%, Whisper large-v3 19.2%, ours 24.5%, Whisper medium 28.4%, Tiny Urdu ASR 34.0%, Whisper small 41.5%](/uploads/urdu-asr/urdu-asr-fleurs-benchmark.svg)

| Model | Size | Live | FLEURS | Natural speech | Mixed with English |
|---|---|---|---|---|---|
| Whisper large-v3, Urdu-tuned | 1,550M | No | 18.0% | 17.9% | 37.0% |
| Whisper large-v3 | 1,550M | No | 19.2% | 20.9% | 47.0% |
| **Urdu Streaming ASR** | **4.6M + LM** | **Yes** | **24.5%** | **29.7%** | **40.0%** |
| Whisper medium | 769M | No | 28.4% | 30.0% | 66.8% |
| Tiny Urdu ASR | 4.5M + LM | No | 34.0% | 26.7% | 31.7% |
| Whisper small | 244M | No | 41.5% | 53.8% | 95.9% |

*Word error rate, lower is better. LM means language model. FLEURS has 299 clips and was not used in training. The last two columns use 292 and 282 clips from UrduSpeech's own benchmark. My model trained on other UrduSpeech clips, which helps it there. Each column comes from fewer than 300 clips, so treat small gaps with care.*

Three things stand out:

- On FLEURS, it makes fewer errors than Whisper medium, which is 167 times larger.
- The largest Whisper models are still clearly better on FLEURS and natural speech.
- [Tiny Urdu ASR](https://huggingface.co/zafar205/tiny-urdu-asr), a model of similar size, beats mine on natural and mixed speech. It does not write live, but I have work to do there.

### Speed on a CPU

I measured speed in two places.

**On my laptop, with an AMD Ryzen 5 processor**, the live demo needed about **20 ms of work for every 640 ms of speech**, including the language model. That is roughly 30 times faster than real time, with no graphics card.

**On a Kaggle cloud CPU, limited to 2 threads**, I timed several models on the same clips:

| Model | Time to process 1 minute of speech |
|---|---|
| Tiny Urdu ASR + LM | 0.9 s |
| **Urdu Streaming ASR + LM** | **2.2 s** |
| Whisper tiny | 9.9 s |
| Whisper base | 13.0 s |
| Whisper small | 34.3 s |

Kaggle does not promise a particular processor and I did not record which one I got, so use this table to compare the models with each other, not as exact times for your computer.

## Try it

The easiest way is the [live demo](https://huggingface.co/spaces/prog-naveed/urdu-streaming-asr). To use it in Python, download the [model](https://huggingface.co/prog-naveed/urdu-streaming-asr) and run:

```bash
pip install -U huggingface_hub
hf download prog-naveed/urdu-streaming-asr --local-dir urdu-streaming-asr
cd urdu-streaming-asr
pip install -r requirements.txt
```

```python
from urdu_asr import UrduASR

asr = UrduASR()
print(asr.transcribe("recording.wav"))

# Live: feed audio as it arrives (float32, 16 kHz, mono)
live = asr.stream()
for piece in microphone_pieces:
    print(live.feed(piece))
print(live.finish())
```

## Where it still fails

It makes plenty of mistakes, and I would rather say so here than have you find out the hard way:

- In natural conversation, about 3 words in 10 are wrong.
- Fast speech, noisy rooms, poetry and unusual names are hard.
- Two people talking at once will confuse it.
- Similar sounds get mixed up, such as گ and ک, or پ and ب.

Please do not use it where a mistake could hurt someone, such as medical or legal work.

## What comes next

I am working on natural and mixed speech first, because that is where the model is weakest. After that comes a proper Android version, which was the reason for keeping it this small.

If you speak Urdu, you can help. [Try the demo](https://huggingface.co/spaces/prog-naveed/urdu-streaming-asr), then tell me which words it got wrong. Those mistakes will shape what I train on next.

## Credits

The model is free for non-commercial use under CC BY-NC 4.0. It would not exist without the Common Voice volunteers, the [UrduSpeech authors](https://arxiv.org/abs/2605.17846), Wikipedia's writers, and the teams behind FLEURS, the CMU Pronouncing Dictionary and ONNX Runtime. Tiny Urdu ASR inspired part of the recipe.
