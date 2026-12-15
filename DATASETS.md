# Dataset and Model Resource Notes — ALG Grant #786

The practice notebooks are designed for **$0 required student materials cost** and primarily for free Google Colab CPU execution.

## Why large datasets are not bundled

The repository remains lightweight and clear about third-party rights by generating examples locally or downloading standard datasets/models at runtime.

| Resource | Modules | How obtained | Source / reference | Notes |
|---|---|---|---|---|
| `tiny_houses.csv` | M1 | Included synthetic example | This repository | Instructor-created preprocessing example. |
| Synthetic regression/classification | M2 | Generated locally | NumPy / scikit-learn | No external dataset download. |
| `make_moons` | M3 | Generated locally | https://scikit-learn.org/ | Synthetic demonstration data. |
| Fashion-MNIST | M2, M3, M5, M7 | `torchvision.datasets.FashionMNIST(..., download=True)` | https://github.com/zalandoresearch/fashion-mnist | Third-party dataset. |
| CIFAR-10 | M5 | `torchvision.datasets.CIFAR10(..., download=True)` | https://www.cs.toronto.edu/~kriz/cifar.html | Retain source/citation information. |
| *The Time Machine* | M6 | Downloaded at runtime with fallback | https://www.gutenberg.org/ebooks/35 | Project Gutenberg source. |
| DistilBERT | M7 | Hugging Face runtime download | https://huggingface.co/distilbert/distilbert-base-uncased | Third-party model. |
| Pretrained ResNet-18 | M5 | `torchvision.models` runtime download | https://pytorch.org/vision/stable/models.html | Third-party pretrained weights. |

Every notebook should identify its dataset/model source, acquisition method, relevant license/citation note, and any CPU-feasible subset used.
