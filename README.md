# Image Processing with Python and OpenCV: Workshop Materials

Slides and code from the "Image Processing using Python-OpenCV" workshop, originally presented by Taha S. Soltani (2018).

## Files

- `slides.pdf`: workshop slides (338 pages, in English and Persian)
- `OpenCV_Workshop_Codes.ipynb`: code examples from the workshop

## Topics

- NumPy basics and linear algebra
- Reading, displaying and saving images and video
- Drawing, mouse events and trackbars
- Thresholding, filtering and geometric and morphological transformations
- Edge detection, contours and histograms
- Template matching, Hough transforms and segmentation
- Feature detection and matching

## Getting started

```bash
pip install numpy matplotlib opencv-contrib-python notebook
jupyter notebook OpenCV_Workshop_Codes.ipynb
```

## Notes

- The sample images and videos (such as `messi5.jpg` and `vtest.avi`) are not included. Many are in the [OpenCV sample data](https://github.com/opencv/opencv/tree/4.x/samples/data); otherwise, use your own files.
- Some examples may need changes to run on recent library versions. SURF is not available in the standard pip packages.
- OpenCV windows need a local desktop environment, so they will not work in Google Colab as written.

## Credits

The workshop materials are by Taha S. Soltani. I attended the workshop and am sharing them for learning purposes.
