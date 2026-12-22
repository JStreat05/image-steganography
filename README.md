# Hidden in Plain Sight: Secret Messages Inside Images

Image steganography that hides a text message inside a photo so that it survives JPEG compression down to quality 50, cropping, and even an Instagram upload.

Team project with Amir Winfield. I built the frequency-domain (DCT) embedding, the error correction, and the robustness experiments. Amir built the LSB baseline evaluation, the steganalysis, and the Instagram test.

## Results
| | LSB (baseline) | DCT (mine) |
|---|---|---|
| Bit error rate after JPEG, quality 50–90 | ~50% (chance) | ≤ 0.3% |
| Image quality (PSNR) | 83 dB | 43 dB |
| Survives 25% crop | yes | yes |
| Survives Instagram upload and download (strength 40 + Hamming(7,4)) | – | **0 bit errors** |

Measured on five Kodak test images. Raising the embedding strength to 40 extends DCT robustness down to JPEG quality 30, at 42 dB PSNR.

## How it works
- **DCT embedding**: hides one bit in each 8×8 luminance block by ordering two mid-frequency DCT coefficients, the same coefficients JPEG keeps.
- **Crop tolerance**: a block order and a repeated length header that still decode after the bottom and right edges are cropped.
- **Error correction**: repetition-3 and Hamming(7,4) codes. They helped less than expected, because JPEG errors arrive as a sharp cliff rather than as scattered bit flips. Embedding strength turned out to be the main lever.
- **Attacks tested**: JPEG at quality 30–90, resizing, Gaussian noise, brightness changes, and cropping.

![Bit error rate vs JPEG quality](report/figures/ber_vs_jpeg.png)

## Try it
```bash
pip install -r requirements.txt
python -m pytest
python -m experiments.demo hide data/covers/cover1.png "meet at noon" data/stego/demo.png
python -m experiments.demo reveal data/stego/demo.png
python -m experiments.run_robustness
```

Figures are regenerated with `python report/make_figures.py`.

## Tech
Python, NumPy, OpenCV / Pillow, SciPy, pytest
