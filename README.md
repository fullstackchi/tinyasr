# tinyasr

**Tiny** **A**utomatic **S**peech **R**ecognition library for running new trained Zipformer2 and Zapformer models, aimed to bring accurate on device speech recognition with small to download models.

- Small multilingual [models](#models), benchmarked on FLEURS and Common Voice.
- Punctuation, capitalization and word timestamps.
- Divides long text (>300 characters) into paragraphs using small 700KB `tinypar` model.
- RNN-T and TDT transducers, stateless or LSTM-hybrid decoders; greedy or beam search (width 4 by default).
- Live streaming with re-decodes of the open sentence, or a full-context pass over a finished recording.
- Built-in Silero VAD and end-of-turn head.
- SIMD on ARM (`i8mm`, `dotprod`, plain NEON), x86_64 (AVX-512 VNNI, AVX-VNNI, AVX2 or AVX), and WASM (SIMD128; relaxed SIMD); int4 weights stay int4 in memory (~46 MB loaded for a 38 MB model).
- Multi-threading supported.
- Zero dependencies.

### Building (Native)

```bash
cargo build --release --features c-api
# library will be built at target/release/libtinyasr.a
# include headers are at include/tinyasr.h
```

### Models

WER %, second pass (beam 4) / streaming (greedy)

| Model | Size (gzip) | Language | FLEURS | Common Voice |
|---|---|---|---|---|
| `en-ru-uk` (63M) | 30.2 MiB | English | 7.62 / 10.46 | 13.53 / 17.54 |
|  |  | Russian | 5.47 / 7.22 | 4.89 / 7.04 |
|  |  | Ukrainian | 6.13 / 8.22 | 7.78 / 10.29 |
| `uz` (64M) | 30.7 MiB | Uzbek (Latin) | 10.06 / 12.95 | 7.05 / 9.32 |
|  |  | Uzbek (Mixed) | 9.69 / 12.67 | 6.81 / 9.24 |
|  |  | Uzbek (Cyrillic) | 9.95 / 12.86 | 6.93 / 9.36 |
| `uz-latn` (64M) | 28.5 MiB | Uzbek (Latin, single-language) | 10.06 / 12.95 | 7.05 / 9.32 |

`uz-latn` is the `uz` model trimmed to its Latin-Uzbek block only (no English, mixed or Cyrillic blocks): identical uz-Latn output, a smaller download. The shipped `uz` / `en-ru-uk` files requantize the decoder embedding, LSTM and joiner projections from int8 to int4 (group 32, MSE-tuned scales; the joiner output stays int8) — measured on the FLEURS uz test set (862 clips, beam 4) that costs ~0.2% WER (10.18% → 10.34%) for ~6% less size. Latin-Uzbek output written with Turkish-style letters (ş/ç/ğ/ö) is folded to sh/ch/gʻ/oʻ by the library.

### License

tinyasr, including the model files in `models/`, is released into the public domain under the [Unlicense](LICENSE). Anyone is free to use, modify and redistribute it for any purpose, commercial or non-commercial, without any conditions.

Models were trained primarily on [YODAS v3](https://huggingface.co/datasets/espnet/yodas3) (ESPnet, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)), a corpus of Creative Commons-licensed YouTube audio; see the dataset card for per-source attribution. Voice activity detection uses [Silero VAD](https://github.com/snakers4/silero-vad) (MIT).
