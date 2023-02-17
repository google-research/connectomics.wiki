# Segmentation-Guided Contrastive Learning of Representations (SegCLR)

Segmentation-guided Contrastive Learning of Representations (SegCLR) is a method for learning rich embedding representations of cellular morphology and ultrastructure. See the [blog post](https://ai.googleblog.com/2022/11/multi-layered-mapping-of-brain-tissue.html) and the updated [preprint fully describing the method](https://www.biorxiv.org/content/10.1101/2022.03.29.486320) for more details. The embeddings for two large-scale cortical datasets, one from human temporal cortex ([explore in Neuroglancer](https://neuroglancer-demo.appspot.com/#!gs://h01-release/assets/neuroglancer_states/20221109/segclr.json)) and one from mouse visual cortex ([explore](https://neuroglancer-demo.appspot.com/#!gs://iarpa_microns/minnie/minnie65/embeddings_m343/segclr_v2.json)), are publicly released on Google Cloud Storage.

## SegCLR code release and demo notebooks

Open-source release of [SegCLR code](https://github.com/google-research/connectomics/tree/main/connectomics/segclr) to the connectomics repo is in progress. Colab notebooks demonstrating how to use the code are available here:
* [Access SegCLR embeddings](https://colab.research.google.com/gist/chinasaur/63f15b3f37b35b5bb27de31ba0a0087f) from public CSV ZIP releases for h01 (human cortex) and MICrONS (mouse cortex). This notebook shows how to read the data remotely and parse it. It also demonstrates how to run dimensionality reduction to inspect embedding clusters (as in paper figure 4).
* [Run a pretrained SegCLR subcompartment classifier](https://colab.research.google.com/gist/chinasaur/d572ff0b7b36636e7b4d8716219064e5). This notebook shows how to load a pretrained subcompartment classifier model and run it on embeddings for a test cell (as in paper figure 2).

Further demo notebooks will be provided as the code is released.