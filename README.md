# Face Recognition PCA + ANN — Legacy Pointer

<!-- live-demo:start -->

[![STREAMLIT_SIGN_IN](https://img.shields.io/badge/STREAMLIT_SIGN_IN-OPEN-087F6D?style=flat-square)](https://appapppy-82gfkkrhjfskrpay5mtyqz.streamlit.app/)

**Hosted app requires Streamlit sign-in** — [Open link →](https://appapppy-82gfkkrhjfskrpay5mtyqz.streamlit.app/)

<!-- live-demo:end -->


[![GitHub repository](https://img.shields.io/static/v1?label=GitHub&message=kalyan870%2Fface-recognition-pca-ann-legacy&color=181717&style=flat-square&logo=github)](https://github.com/kalyan870/face-recognition-pca-ann-legacy) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://appapppy-82gfkkrhjfskrpay5mtyqz.streamlit.app/)

This repository is a legacy project pointer. The maintained implementation, setup guide, model files, and architecture notes live in the canonical repository:

**[Open FaceRecognition-PCA-ANN](https://github.com/kalyan870/FaceRecognition-PCA-ANN)**

> **Hosted demo status (checked 24 Dec 2026):** The linked Streamlit app is asleep due to inactivity. This repository is a legacy pointer to the canonical PCA + ANN implementation.

## Project overview

The canonical app uses PCA (eigenfaces) to reduce face-image dimensions and an artificial neural network to classify enrolled identities. It includes a Streamlit interface, dataset preparation scripts, and model artifacts.

## Architecture

![face-recognition-pca-ann-legacy architecture map](docs/images/facerecognition-pca-ann-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/facerecognition-pca-ann-architecture.svg)


```mermaid
flowchart LR
    A[Face images] --> B[Dataset preparation]
    B --> C[PCA feature extraction]
    C --> D[ANN training]
    D --> E[Saved model artifacts]
    F[Streamlit app] --> G[Uploaded image]
    G --> C
    C --> H[Identity prediction]
    E --> H
```

The diagram summarizes the canonical project; this pointer repository does not contain the application source or models.

## Run and demo

Use the canonical repository's [README setup instructions](https://github.com/kalyan870/FaceRecognition-PCA-ANN#run-locally) and its hosted [Streamlit demo](https://appapppy-82gfkkrhjfskrpay5mtyqz.streamlit.app/). The hosted demo currently redirects unauthenticated visitors to Streamlit sign-in; the canonical repository includes local setup instructions.

## Repository status

No code is duplicated here. Keeping one maintained implementation avoids divergent setup instructions and model files.
