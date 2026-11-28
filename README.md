# EigenVision — PCA-Based Face Recognition (Project Specification)

EigenVision is an educational computer-vision project describing a classical face-recognition workflow based on Principal Component Analysis (PCA), often presented through the *eigenfaces* method.

The project connects linear algebra concepts—mean-centering, covariance matrices, eigenvalues and eigenvectors—to image representation and nearest-centroid classification.

> **Repository status (checked November 28, 2026):** The default branch currently exposes `README.md` and a file named `gridpulse_final.zip`. There is no browsable EigenVision source tree in the repository root, and the archive name does not identify it as a face-recognition project. Verify the archive contents locally before relying on it. The material below documents the intended educational workflow; it is not evidence that the implementation is currently available or has been tested from a fresh clone.

## Learning objectives

- Represent grayscale face images as numerical vectors.
- Understand data centering and covariance matrices.
- Apply PCA to reduce image dimensionality.
- Visualize eigenfaces.
- Project face samples into a lower-dimensional feature space.
- Compare projected feature vectors using Euclidean distance.
- Explore the effect of a threshold when rejecting unknown faces.

## Intended workflow

1. **Collect images:** Capture or import consented face images and organize them by subject.
2. **Preprocess:** Convert images to grayscale, resize to a consistent shape and normalize pixel values.
3. **Center the data:** Subtract the mean face from each training vector.
4. **Compute PCA:** Obtain principal components from a covariance/equivalent sample-space matrix.
5. **Build eigenfaces:** Convert selected principal directions into image-shaped components.
6. **Project samples:** Represent training and query faces in the PCA feature space.
7. **Classify:** Compare a query projection with class representatives using a distance metric.
8. **Reject unknowns:** Apply a threshold calibrated using validation data, not training data alone.

## Mathematical outline

Let each preprocessed face image be flattened into a vector (x_i \in \mathbb{R}^{d}). Stack the vectors as columns in a data matrix (X).

The mean face is:

\[
\mu = \frac{1}{n}\sum_{i=1}^{n} x_i
\]

Center each sample:

\[
A = [x_1-\mu,\ldots,x_n-\mu]
\]

A common sample-space approach forms:

\[
L = A^T A
\]

The eigenvectors of (L) can be mapped back into the image space to obtain eigenfaces. In practice, normalization, eigenvalue ordering, numerical precision and the number of retained components must be handled carefully.

For a projected query vector, a simple baseline classifier can compare Euclidean distances to class centroids. The rejection threshold must be selected on a separate validation set and evaluated on unseen people/images.

## Intended technology

- Python
- OpenCV for image capture and preprocessing
- NumPy for matrix operations
- Matplotlib for eigenface visualization
- PCA/eigenface feature representation
- Euclidean-distance nearest-centroid baseline

These technologies describe the intended implementation. The actual source files and dependency versions need to be published before the setup can be reproduced.

## What must be published

The current repository does not expose the following code files at the root. When ready, publish the actual files and adjust this list to match the implementation:

```text
EigenVision/
├── main.py
├── capture_faces.py
├── preprocessing.py
├── pca_module.py
├── recognition.py
├── visualization.py
├── tests/
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

The top-level archive is currently named `gridpulse_final.zip`. Check its contents and replace it with the correct EigenVision source archive (or, preferably, commit the source directories directly). Do not assume that the archive contains EigenVision until it has been verified.

## Reproducibility checklist

Before calling the project complete, add:

- Exact Python and dependency versions.
- A setup command that works from a fresh clone.
- A small consented sample dataset or a documented data-collection process.
- A clear train/validation/test split, grouped by person where appropriate.
- Unit tests for preprocessing, PCA dimensions, projection and prediction.
- A confusion matrix, accuracy, precision, recall and false-accept/false-reject analysis.
- A documented threshold-selection method.
- Screenshots of the mean face and eigenfaces.
- A comparison with a baseline such as raw-pixel nearest neighbor or another classical method.

Do not report accuracy using training data as though it were unseen test performance.

## Limitations and responsible use

PCA/eigenfaces are useful for teaching dimensionality reduction, but they are sensitive to lighting, pose, expression, image alignment and capture conditions. This is not a modern deep face-embedding system.

Face images are personal data. Collect them only with informed consent, store them securely, provide a deletion path and avoid uploading them to public repositories. This educational project should not be used as the sole basis for identity verification, surveillance or high-impact decisions.

## Current next step

Publish and verify the actual EigenVision source code. Then run the project from a clean environment and replace any aspirational statements in this README with evidence from the implementation and its tests.

## License

No repository-level license is currently present. Add an explicit license before allowing others to reuse or redistribute the code.
