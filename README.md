# Supertonic 3 voice model files (fp16)

Supertonic 3 voice model files used by an Android English-reading app.

- Original model by Supertone Inc., Copyright (c) 2026 Supertone Inc.
- Original files: [supertone-oss-archive/supertonic-3](https://huggingface.co/supertone-oss-archive/supertonic-3/tree/aafc6e32416a594460b32413efc49d7fe4ce6d46)

This repository is not affiliated with or endorsed by Supertone.

## Modified files

The four `.onnx` files were converted from fp32 to fp16 by Kyumdroid
([Kyumdroid/supertonic-3-quant](https://huggingface.co/Kyumdroid/supertonic-3-quant/tree/d9bfd0a9384b42a76f9256eafdd3d8a5cc4706ba/fp16/onnx)).
The other files are unmodified.

## License

OpenRAIL-M, see [LICENSE](LICENSE).

Use and any further distribution of the model or derivatives is subject to the use-based
restrictions in paragraph 5 and Attachment A of the license, which you must pass on to anyone
you share it with. These include not generating content without disclosing that it is machine
generated, and not impersonating others without their consent.

## Files

The files are attached to the release `supertonic-3-fp16-v1`.

| File | Size (bytes) | SHA-256 |
| --- | ---: | --- |
| duration_predictor.onnx | 2058262 | `6782d75542f88cfa498253f83d169fd025a4e8b8e8813a1272a86d5f6e6393b8` |
| text_encoder.onnx | 18567302 | `5357a4a9f92c5845e3eed5c511daf6e007b77b550dc92226a69d62f98019bd03` |
| vector_estimator.onnx | 128515913 | `bcfaae9a48f18afa3efbf0924c714128428675bfe751ccea4350fd37f0071567` |
| vocoder.onnx | 50773381 | `00862240816739c12af8a77608d78a848e87e0d266a8d9857f1af021071c446e` |
| tts.json | 8253 | `42078d3aef1cd43ab43021f3c54f47d2d75ceb4e75f627f118890128b06a0d09` |
| unicode_indexer.json | 277676 | `9bf7346e43883a81f8645c81224f786d43c5b57f3641f6e7671a7d6c493cb24f` |
| F1.json | 292046 | `bbdec6ee00231c2c742ad05483df5334cab3b52fda3ba38e6a07059c4563dbc2` |
| F2.json | 292423 | `7c722c6a72707b1a77f035d67f0d1351ba187738e06f7683e8c72b1df3477fc6` |
| F3.json | 290794 | `12f6ef2573baa2defa1128069cb59f203e3ab67c92af77b42df8a0e3a2f7c6ab` |
| F4.json | 291808 | `c2fa764c1225a76dfc3e2c73e8aa4f70d9ee48793860eb34c295fff01c2e032b` |
| F5.json | 291479 | `45966e73316415626cf41a7d1c6f3b4c70dbc1ba2bee5c1978ef0ce33244fc8d` |
| M1.json | 291748 | `e35604687f5d23694b8e91593a93eec0e4eca6c0b02bb8ed69139ab2ea6b0a5b` |
| M2.json | 292055 | `b76cbf62bac707c710cf0ae5aba5e31eea1a6339a9734bfae33ab98499534a50` |
| M3.json | 290198 | `ea1ac35ccb91b0d7ecad533a2fbd0eec10c91513d8951e3b25fbba99954e159b` |
| M4.json | 291522 | `ca8eefad4fcd989c9379032ff3e50738adc547eeb5e221b82593a6d7b3bac303` |
| M5.json | 291469 | `dd22b92740314321f8ae11c5e87f8dd60d060f15dd3a632b5adf77f471f77af2` |
