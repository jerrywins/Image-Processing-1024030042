# Image Processing Assignments

**Name:** Saumya Agrawal
**Roll No.:** 1024030042
**Department:** Computer Engineering, Thapar Institute of Engineering & Technology

Solutions to the Image Processing lab assignments. Each assignment is a Jupyter notebook in its own folder.

| No. | Topic | Notebook |
|---|---|---|
| 1 | Grayscale to binary image (mean threshold, user threshold) | [Assignment-01](Assignment-01-Grayscale-to-Binary/Assignment-01.ipynb) |
| 2 | RGB to grayscale (mean, user-defined weights) | [Assignment-02](Assignment-02-RGB-to-Grayscale/Assignment-02.ipynb) |
| 3 | Border / padding and image complement (binary and grayscale) | [Assignment-03](Assignment-03-Padding-and-Complement/Assignment-03.ipynb) |
| 4 | Log transform, power law (gamma) transform, contrast stretching | [Assignment-04](Assignment-04-Intensity-Transformations/Assignment-04.ipynb) |
| 5 | Histogram equalization and histogram matching | [Assignment-05](Assignment-05-Histogram-Equalization-and-Matching/Assignment-05.ipynb) |
| 6 | Smoothing: averaging, weighted max(\|x\|,\|y\|), Gaussian filters with padding options | [Assignment-06](Assignment-06-Image-Smoothing/Assignment-06.ipynb) |
| 7 | Sharpening: Laplacian, Sobel, Canny, unsharp masking | [Assignment-07](Assignment-07-Image-Sharpening/Assignment-07.ipynb) |
| 8 | Uniform, Gaussian, Erlang, Exponential and Rayleigh noise from PDFs | [Assignment-08](Assignment-08-Noise-Models/Assignment-08.ipynb) |
| 9 | Local binary pattern; Wiener, median, Gaussian and bilateral denoising | [Assignment-09](Assignment-09-LBP-and-Denoising/Assignment-09.ipynb) |
| 10 | Adaptive median filter vs median filter (PSNR), Otsu thresholding | [Assignment-10](Assignment-10-Adaptive-Median-and-Otsu/Assignment-10.ipynb) |
| 11 | CNN basics, custom CNN and transfer learning (VGG16, MobileNet, ResNet50) on Tiny ImageNet | [Assignment-11](Assignment-11-CNN-and-Transfer-Learning/Assignment-11.ipynb) |

## Running

```bash
pip install -r requirements.txt
jupyter notebook
```

- Put your own image as `input.jpg` in an assignment folder to use it. If no image is found, a standard test image from `skimage.data` is used.
- Assignment 5 also reads an optional `reference.jpg` for histogram matching.
- Parameters asked in the assignment (threshold, weights, gamma, filter size, sigma, padding method, etc.) are entered when the notebook runs.
- Assignment 11 downloads Tiny ImageNet automatically. A GPU (for example Google Colab) is recommended.
