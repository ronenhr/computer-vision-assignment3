# Computer Vision - Assignment 3

Assignment 3 in Introduction to Computer Vision (83551). It has four notebooks, all run on Google Colab with a GPU. The outputs are saved, and the written answers are inside the notebooks.

| Notebook | Topic | Code (in `icv83551/`) | Main result |
|---|---|---|---|
| [Transformer_Captioning](Transformer_Captioning.ipynb) | Transformer image captioning and a ViT classifier | `transformer_layers.py`, `classifiers/transformer.py` | ViT reaches 50.5% test accuracy on CIFAR-10 |
| [Self_Supervised_Learning](Self_Supervised_Learning.ipynb) | SimCLR | `simclr/` | 82.4% accuracy with pretraining, 15.3% without |
| [DDPM](DDPM.ipynb) | Diffusion model that draws emojis from text | `gaussian_diffusion.py`, `unet.py` | Cowboy hat emojis, with and without guidance |
| [CLIP_DINO](CLIP_DINO.ipynb) | CLIP zero-shot classification and image search, DINO video segmentation | `clip_dino.py` | Mean IoU of 0.683 over 99 frames, trained on one frame |

The segmentation video is in `dino_res.mp4`.

## Running

1. Put this folder in Google Drive and open a notebook in Colab with a GPU runtime.
2. Set `FOLDERNAME` in the first cell to the folder's path in your Drive.
3. Run the cells in order.

The datasets and pretrained models are not in the repo because some of them are over GitHub's 100 MB file limit. The notebooks download them. DAVIS, used in `CLIP_DINO`, is about 830 MB and downloads again in every new Colab session.

## Dropout checks

Some checks compare the output with dropout turned on, so they depend on which values get zeroed. Colab picked different values than the ones behind the expected results, and correct code showed errors of up to 1.0. `Transformer_Captioning` and `DDPM` have a small helper cell that reproduces the original random generator for those checks only. It is off during training and image generation.
