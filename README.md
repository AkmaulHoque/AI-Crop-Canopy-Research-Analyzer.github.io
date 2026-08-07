# AI Crop Canopy Research Analyzer — GitHub Pages Edition

Static GitHub Pages build of the browser-based crop canopy-cover analyzer. The application performs image/camera analysis in the browser and can use a locally selected custom YOLO segmentation model exported to ONNX.

## What changed for GitHub Pages

- `index.jsp` was converted to root-level `index.html`.
- `save_image.jsp`, `WEB-INF/`, `META-INF/`, and Tomcat/WAR requirements were removed.
- Server-side saving was replaced by a browser-generated ZIP containing:
  - annotated canopy image (`PNG`)
  - binary crop mask (`PNG`)
  - original image/frame (`JPG`)
  - analysis report (`JSON`)
- ONNX Runtime Web WASM assets are explicitly loaded from the jsDelivr CDN, so project-subdirectory hosting works correctly.
- `.nojekyll` is included so GitHub Pages serves the files directly without Jekyll processing.

## Files to upload to GitHub

Upload the **contents** of this folder to the repository root:

```text
index.html
README.md
404.html
.nojekyll
.gitignore
assets/
  app.js
  style.css
```

Do not upload the outer ZIP as the only repository file; `index.html` must be visible at the publishing root.

## Enable GitHub Pages

1. Open the GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main**.
5. Select folder **/(root)**.
6. Click **Save**.

For the current repository name `AI-Crop-Canopy-Research-Analyzer.github.io`, the expected project-site URL is:

```text
https://akmaulhoque.github.io/AI-Crop-Canopy-Research-Analyzer.github.io/
```

For a cleaner URL, rename the repository to `AI-Crop-Canopy-Research-Analyzer`; the expected project-site URL then becomes:

```text
https://akmaulhoque.github.io/AI-Crop-Canopy-Research-Analyzer/
```

The account-level root URL `https://akmaulhoque.github.io/` is reserved for the repository named exactly `akmaulhoque.github.io`.

## Browser requirements

- Modern Chrome, Edge, Firefox, or Safari.
- HTTPS is required for browser camera access; GitHub Pages provides HTTPS.
- Internet access is required to load ONNX Runtime Web and JSZip from jsDelivr.
- A custom crop-specific YOLO segmentation `.onnx` file is selected locally by the user; this build does not upload the model to a server.

## Research workflow

1. Open the site.
2. Select the crop-specific YOLO-seg ONNX model.
3. Start the camera or upload an image.
4. Adjust model confidence, mask threshold, NMS IoU, ROI, and overlay settings as needed.
5. Review canopy cover and image-derived descriptors.
6. Use **Save complete dataset** for one ZIP, or use the individual export buttons.

## Accuracy note

No segmentation system can guarantee 100% accuracy on unseen field images. For research use, train and validate on representative crop-specific ground-truth masks and report independent-test metrics such as mask mAP, IoU/Dice, precision, recall, and canopy-cover error.

## Local testing

Because browsers apply security rules to local files, test through a local HTTP server rather than double-clicking `index.html`:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/`.
