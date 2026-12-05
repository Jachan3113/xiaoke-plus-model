# xiaoke-plus-model

The line-art model used by [xiaoke-plus](https://github.com/Jachan3113/xiaoke-plus).
`tools/install-lines.ps1` downloads `mle_fp16.onnx` from here and checks its SHA256.

`mle_fp16.onnx` is an fp16 ONNX conversion of MangaLineExtraction
([ljsabc/MangaLineExtraction_PyTorch](https://github.com/ljsabc/MangaLineExtraction_PyTorch), MIT;
weights from [p1atdev/MangaLineExtraction-hf](https://huggingface.co/p1atdev/MangaLineExtraction-hf), MIT).
See `LICENSE` and `NOTICE.txt`.
