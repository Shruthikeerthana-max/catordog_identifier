# Little Paws — Cat vs Dog Image Classifier

A small, responsive image-classifier project that runs in your browser. It uses a MobileNet vision model to turn images into feature vectors, then trains a two-layer artificial neural network on the cat and dog photos you provide.

## Run it locally

This project does not need Node.js or a build step. To run it from a local web server on Windows:

1. Open PowerShell in this project folder.
2. Run `py -m http.server 8000` (if `py` is unavailable, try `python -m http.server 8000`).
3. Visit [http://localhost:8000](http://localhost:8000).
4. Stop the server with **Ctrl+C** in PowerShell.

Keep an internet connection available while the page loads TensorFlow.js and MobileNet from jsDelivr. Image processing, training, and predictions run in your browser. Images are not uploaded. The trained classifier weights are saved in that browser's local storage; uploaded training photos are kept in memory for the current page session.

## Publish on GitHub Pages

Upload these four files to the top level of a GitHub repository:

- `index.html`
- `styles.css`
- `app.js`
- `README.md`

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select the `main` branch and `/(root)`, then save. GitHub will show the published website URL in the Pages settings. The page still needs an internet connection to load its AI libraries.

For best results, add several varied examples for each class, train, and test with an image you did not use as a training example. With very few examples, predictions can be unreliable. Browser storage is local to the browser and device where you trained.

## How the neural network works

1. MobileNet, a vision model trained on a large image dataset, extracts an image feature vector (its size is detected at runtime).
2. A small neural network (dense 64-unit ReLU layer, dropout, and one sigmoid output) learns to map those features to cat or dog.
3. Training uses binary cross-entropy and the Adam optimizer. The page stores only the trained classifier weights locally.

The feature extractor and TensorFlow.js library load from a CDN, so the first launch needs an internet connection. Image handling, training, and inference happen on the device.
