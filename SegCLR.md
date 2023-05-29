# Segmentation-Guided Contrastive Learning of Representations (SegCLR)

Segmentation-guided Contrastive Learning of Representations (SegCLR) is a method for learning rich embedding representations of cellular morphology and ultrastructure. See the [blog post](https://ai.googleblog.com/2022/11/multi-layered-mapping-of-brain-tissue.html) and the updated [preprint fully describing the method](https://www.biorxiv.org/content/10.1101/2022.03.29.486320) for more details. The embeddings for two large-scale cortical datasets, one from human temporal cortex ([explore in Neuroglancer](https://neuroglancer-demo.appspot.com/#!gs://h01-release/assets/neuroglancer_states/20230118/segclr_v2.json)) and one from mouse visual cortex ([explore](https://neuroglancer-demo.appspot.com/#!gs://iarpa_microns/minnie/minnie65/embeddings_m343/segclr_v2.json)), are publicly released on Google Cloud Storage. SegCLR training data as well as code for training new embedding and classification models are also provided below.


## Code release and demo notebooks

Open-source release of [SegCLR code](https://github.com/google-research/connectomics/tree/main/connectomics/segclr) to the connectomics repo is complete aside from minor updates and bugfixes. **The API may still undergo some changes.**

The following Colab notebooks demonstrate how to use the different code modules:
* [Run a pretrained SegCLR embedding model from TensorFlow 2](https://colab.research.google.com/gist/chinasaur/531fcf0416ef3db474a24d0daf6d3b6f/segclr-run-embedding-model-via-tensorstore.ipynb) to predict embeddings for an arbitrary data cutout using [TensorStore](https://ai.googleblog.com/2022/09/tensorstore-for-high-performance.html). This notebook shows how to instantiate a SegCLR model, load weights from a pretrained model, and run inference. Pretrained SegCLR models can also be [loaded from TensorFlow 1](https://colab.research.google.com/gist/chinasaur/9e42152b756198724ce6fdd07604100b/segclr-run-embedding-model-via-tensorstore.ipynb).
* [Train a SegCLR embedding model](https://colab.research.google.com/gist/chinasaur/d7139adf9fbb8df3f55a00afde2c32fe/segclr-embedding-training.ipynb). This notebook shows how to read positive pair `tf.train.Examples` from a TFRecord table, load the corresponding EM and segmentation data blocks, preprocess and batch them, and use them to train a SegCLR embedding model. By default the demo notebook is set to connect to a Google Colab instance with an NVIDIA T4 GPU, but for large-scale training or fine-tuning a larger GPU cluster should be used.
* [Access precomputed SegCLR embeddings](https://colab.research.google.com/gist/chinasaur/63f15b3f37b35b5bb27de31ba0a0087f) from public CSV ZIP releases for h01 (human cortex) and MICrONS (mouse cortex). This notebook shows how to read the data remotely and parse it. It also demonstrates how to run dimensionality reduction to inspect embedding clusters (similar to paper figure 4).
* [Run a pretrained SegCLR subcompartment classifier](https://colab.research.google.com/gist/chinasaur/d572ff0b7b36636e7b4d8716219064e5). This notebook shows how to load a pretrained subcompartment classifier model and run it on embeddings for a test cell (as in paper figure 2).
* [Train a cell type classifier with out-of-distribution (OOD) detection](https://colab.research.google.com/gist/chinasaur/47b631677d099fa8059a7ce7c323222b). This notebook shows how to load ground truth cell type labels for the mouse cortex dataset, and train a lightweight cell type classifier on top of SegCLR embeddings from scratch (as in paper figure 3). In this demo, the classifier is trained on glia cell types, while the neuron types are only used for evaluation, so the classifier must learn to reject the OOD neuron types. We do this by training a classifier with calibrated uncertainty estimates via [SNGP](https://www.tensorflow.org/tutorials/understanding/sngp) ([SNGP paper](https://arxiv.org/abs/2006.10108), as in paper figure 5).


## Data manifest
All results and training data for the SegCLR paper are released on Google Cloud Storage:
* For the H01 human temporal cortex dataset: `gs://h01-release/data/20230118/` ([console](https://console.cloud.google.com/storage/browser/h01-release/data/20230118))
* For the MICrONS mouse visual cortex dataset: `gs://iarpa_microns/minnie/minnie65/` ([console](https://console.cloud.google.com/storage/browser/iarpa_microns/minnie/minnie65))

To access Cloud Storage, you may use the console links above or the `gsutil` [command-line program](https://cloud.google.com/storage/docs/gsutil), or refer to the Colab demo notebooks for programmatic access via Python.

### Precomputed embeddings
We provide precomputed SegCLR embeddings:
* For H01 (3.9 B embeddings total): [explore in Neuroglancer](https://neuroglancer-demo.appspot.com/#!gs://h01-release/assets/neuroglancer_states/20230118/segclr_v2.json).
* For MICrONS (4.2 B embeddings total): [explore in Neuroglancer](https://neuroglancer-demo.appspot.com/#!gs://iarpa_microns/minnie/minnie65/embeddings_m343/segclr_v2.json).

The precomputed embeddings are available in CSV format stored as sharded ZIP archives. See the [demo notebook](https://colab.research.google.com/gist/chinasaur/63f15b3f37b35b5bb27de31ba0a0087f) for examples of how to read the data from Python. The data are available here:
* H01:
  * Unaggregated embeddings: `gs://h01-release/data/20230118/c3/embeddings/segclr_nm_coord_csvzips/`
  * Aggregated 10 um: `gs://h01-release/data/20230118/c3/embeddings/segclr_nm_coord_aggregated_10um_csvzips`
  * Aggregated 25 um: `gs://h01-release/data/20230118/c3/embeddings/segclr_nm_coord_aggregated_25um_csvzips`
* MICrONS:
  * Unaggregated embeddings: `gs://iarpa_microns/minnie/minnie65/embeddings_m343/segclr_nm_coord_public_offset_csvzips/`
  * Aggregated 10 um: `gs://iarpa_microns/minnie/minnie65/embeddings_m343/segclr_nm_coord_public_offset_aggregated_10um_csvzips/`
  * Aggregated 25 um: `gs://iarpa_microns/minnie/minnie65/embeddings_m343/segclr_nm_coord_public_offset_aggregated_25um_csvzips/`

### Pretrained embedding models
See the [demo notebook](https://colab.research.google.com/gist/chinasaur/531fcf0416ef3db474a24d0daf6d3b6f/segclr-run-embedding-model-via-tensorstore.ipynb) for examples of how to load pretrained embedding models and run them on arbitrary data cutouts. The model checkpoints are stored:
* H01: `gs://h01-release/data/20230118/models/segclr-355200/`
* MICrONS: `gs://iarpa_microns/minnie/minnie65/embeddings/models/segclr-216000/`

Pretrained model checkpoints can also be used as a starting point for fine-tuning of an embedding model on new data. This can be faster and less resource intensive than training an embedding model from scratch (paper supplemental figure 2).

### Embedding model training data
See the [demo notebook](https://colab.research.google.com/gist/chinasaur/d7139adf9fbb8df3f55a00afde2c32fe/segclr-embedding-training.ipynb) for examples of how to run a training loop.

The SegCLR embedding models were trained using the publicly released H01 and MICrONS EM datasets and segmentations:
* [H01](https://h01-release.storage.googleapis.com/landing.html) ([Neuroglancer](http://h01-dot-neuroglancer-demo.appspot.com/#!gs://h01-release/assets/neuroglancer_states/20210729/c3_library.json))
* [MICrONS](https://www.microns-explorer.org/cortical-mm3) ([Neuroglancer](https://ngl.microns-explorer.org/#!gs://microns-static-links/mm3/explore.json))

Additionally, the training pipeline uses an input table of positive pair coordinates derived from skeletonized segmentations:
* H01: `gs://h01-release/data/20230118/training_data/c3_positive_pairs/goog14c3_max200000_skip50.tfrecord-*-of-01000`
* MICrONS:
  * `gs://iarpa_microns/minnie/minnie65/embeddings/training_data/positive_pairs/minnie65_v117_skip200.tfrecord-*-of-01000`
  * `gs://iarpa_microns/minnie/minnie65/embeddings_m343/training_data/positive_pairs/minnie65_v343_skip200.tfrecord-*-of-01000`

### Classification model training data and pretrained models
See the demo notebooks for how to [load and run pretrained classifiers](https://colab.research.google.com/gist/chinasaur/d572ff0b7b36636e7b4d8716219064e5) or [train new classifiers](https://colab.research.google.com/gist/chinasaur/47b631677d099fa8059a7ce7c323222b) on top of SegCLR embeddings.

The ground truth data used to train subcompartment or cell type classification models in the paper are provided here:
* H01: `gs://h01-release/data/20230118/training_data/`
* MICrONS: `gs://iarpa_microns/minnie/minnie65/embedding_classification/training_data/`

For H01 training, some of the ground truth was collected on earlier cutouts of the dataset, prior to the final full aligned dataset and c3 segmentation. These earlier cutouts are provided here:
* `gs://h01-release/data/20230118/training_data/phase1/` ([Neuroglancer](https://neuroglancer-demo.appspot.com/#!%7B%22dimensions%22:%7B%22x%22:%5B3.2e-8%2C%22m%22%5D%2C%22y%22:%5B3.2e-8%2C%22m%22%5D%2C%22z%22:%5B3e-8%2C%22m%22%5D%7D%2C%22position%22:%5B61496.1796875%2C33930.34375%2C1079%5D%2C%22crossSectionScale%22:1%2C%22projectionScale%22:262144%2C%22layers%22:%5B%7B%22type%22:%22image%22%2C%22source%22:%22precomputed://gs://h01-release/data/20230118/training_data/phase1/32nm_raw%22%2C%22tab%22:%22source%22%2C%22name%22:%22phase1_32nm_raw%22%7D%2C%7B%22type%22:%22segmentation%22%2C%22source%22:%22precomputed://gs://h01-release/data/20230118/training_data/phase1/32nm_agglo001_seg%22%2C%22tab%22:%22source%22%2C%22segments%22:%5B%5D%2C%22name%22:%22agglo001_seg%22%7D%2C%7B%22type%22:%22segmentation%22%2C%22source%22:%22precomputed://gs://h01-release/data/20230118/training_data/phase1/32nm_proofread521_seg%22%2C%22tab%22:%22source%22%2C%22segments%22:%5B%5D%2C%22name%22:%22proofread521_seg%22%2C%22visible%22:false%7D%5D%2C%22layout%22:%224panel%22%7D))
* `gs://h01-release/data/20230118/training_data/roi215/` ([Neuroglancer](https://neuroglancer-demo.appspot.com/#!%7B%22dimensions%22:%7B%22x%22:%5B4e-9%2C%22m%22%5D%2C%22y%22:%5B4e-9%2C%22m%22%5D%2C%22z%22:%5B3e-8%2C%22m%22%5D%7D%2C%22position%22:%5B12288.5%2C12288.5%2C165.5%5D%2C%22crossSectionScale%22:1%2C%22projectionScale%22:32768%2C%22layers%22:%5B%7B%22type%22:%22image%22%2C%22source%22:%22precomputed://gs://h01-release/data/20230118/training_data/roi215/4nm_raw%22%2C%22tab%22:%22source%22%2C%22name%22:%22roi215_4nm_raw%22%7D%2C%7B%22type%22:%22segmentation%22%2C%22source%22:%22precomputed://gs://h01-release/data/20230118/training_data/roi215/seg%22%2C%22tab%22:%22source%22%2C%22segments%22:%5B%5D%2C%22name%22:%22seg%22%7D%5D%2C%22layout%22:%224panel%22%7D))
* `gs://h01-release/data/20230118/training_data/roi466/` ([Neuroglancer](https://neuroglancer-demo.appspot.com/#!%7B%22dimensions%22:%7B%22x%22:%5B4e-9%2C%22m%22%5D%2C%22y%22:%5B4e-9%2C%22m%22%5D%2C%22z%22:%5B3e-8%2C%22m%22%5D%7D%2C%22position%22:%5B28674%2C28674%2C620.5%5D%2C%22crossSectionScale%22:4%2C%22projectionScale%22:65536%2C%22layers%22:%5B%7B%22type%22:%22image%22%2C%22source%22:%22precomputed://gs://h01-release/data/20230118/training_data/roi466/4nm_raw%22%2C%22tab%22:%22source%22%2C%22name%22:%22roi466_4nm_raw%22%7D%2C%7B%22type%22:%22segmentation%22%2C%22source%22:%22precomputed://gs://h01-release/data/20230118/training_data/roi466/seg%22%2C%22tab%22:%22source%22%2C%22segments%22:%5B%5D%2C%22name%22:%22seg%22%7D%5D%2C%22layout%22:%224panel%22%7D))

We also provide the following pretrained classification models:
* H01
  * Subcompartment classification trained on unaggregated embeddings: `gs://h01-release/data/20230118/models/subcompartment_4class_0um_linear_20230127/`
  * `Add links`
* MICrONS:
  * Subcompartment classification trained on unaggregated embeddings: `gs://iarpa_microns/minnie/minnie65/embedding_classification/models/subcompartment_0um_BERT_SNGP_20220819/`
  * Subcompartment classification trained on 10 um aggregated embeddings: `gs://iarpa_microns/minnie/minnie65/embedding_classification/models/subcompartment_10um_BERT_SNGP_20220819/`