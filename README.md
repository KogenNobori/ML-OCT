# Building deep learning-based retinal diagnosis models focusingon false NORMAL images and layer-based features
![thumbnail](images/github_thumbnail_v2.png)

This repository shares code and data used in the summer project that I conducted. For detailed information, please check the technical report. Please refer to the LICENSE file for the policies about the contents in this repository and data linked in this README.md.

### Todo:
Consideration of the OCT5k scripts used

# Abstract
Today, there is increasing attention to deep learning-based tools in the medical field, with their potential to speed up clinical processes and even enable early diagnosis of diseases by differentiating features that human clinicians cannot notice. The retina is part of the central nervous system, and it is being investigated whether retinal biomarkers can be used for effective early diagnosis of Alzheimer's Disease. With the aim of developing a computational model to enable this in the future, we explored deep learning-based pathology classification and retinal layer segmentation, particularly focusing on the use of a segmentation model to enhance diagnosis that relies on layer features. We trained ResNet-34 and Swin Transformer for the disease classification task on a combined dataset that consists of Kermany, OCTID, OCTDL, OIMHS, and CAVRI-H5 public datasets. They achieved macro-averaged F1 scores of 0.76 and 0.91, respectively. By looking at the images falsely predicted as NORMAL, we found that the ResNet-34 classifier was effective in filtering out apparently abnormal images. On the other hand, we worked on building a four-layer segmentation model with U-Net architecture by training it on OCT5k public dataset and evaluated the model with metrics such as the Dice Similarity Coefficient (DSC) and Sensitivity, as well as investigating whether adding simulated speckle noise affects the model's performance. We found that the trained model performs well on the test subset, with median DSCs above 0.8 for all four layers, and that adding noise to both the train and test subsets does not significantly affect the performance. The segmentation model was applied to the images predicted to be normal by the ResNet-34 classifier but actually diseased, and the layer thickness was calculated in each pathology for comparison. Although the work is preliminary, and a large part of it still remains qualitative, it sets the foundation for explainable retinal OCT disease classification models that clinicians can trust. 

### Keywords
Medical diagnosis, explainability, semantic segmentation, CNN, Transformer


# Datasets
Datasets used in this project can be found [here on Google Drive](https://drive.google.com/drive/folders/1BEMyyOkUQyTVCfcUH5FH_XqIwuxkk25_?usp=sharing). 

### Layer segmentation task:
OCT5k dataset was used for training the layer segmentation model. The datasets used are in `oct5k_outputs/` directory in the drive. For the preparation, we used the scripts in the OCT5k dataset. The dataset can be downloaded from [the official archive](https://rdr.ucl.ac.uk/articles/dataset/OCT5k_A_dataset_of_multi-disease_and_multi-graded_annotations_for_retinal_layers/22128671/4?file=44436359).

#### Directory structure:
```
oct5k_outputs
├── converter.ipynb
├── noise_addition.ipynb
├── oct5k_output
│   ├── test_img
│   ├── test_msk
│   ├── train_img
│   ├── train_msk
│   ├── valid_img
│   └── valid_msk
├── oct5k_output_rgb_new_test
│   ├── img
│   ├── img_noise_added_10p_m0v0.25
│   ├── img_noise_added_10p_m0v0.5
│   ├── img_noise_added_10p_m0v1
│   └── msk
├── oct5k_output_test_converted4test
│   ├── test_img_rgb
│   └── test_msk
├── oct5k_output_train_converted4train
│   ├── train_img_rgb
│   ├── train_img_rgb_noise_added_10p_m0v0.25
│   ├── train_img_rgb_noise_added_10p_m0v0.5
│   ├── train_img_rgb_noise_added_10p_m0v0.75
│   ├── train_img_rgb_noise_added_10p_m0v1
│   └── train_msk
├── oct5k_output_valid_converted4valid
│   ├── valid_img_rgb
│   └── valid_msk
└── visualise.ipynb
```
`converter.ipynb`...The script used for manipulation of the dataset.

`noise_addition.ipynb`...The script used for addition of speckle noise to the training and test dataset.

### Classification task:
The dataset used for the classification task is placed in the zipped form as `combined3_split_rgb_jpeg.zip` in the Drive. The dataset creation script for classification is found as `classification/dataset_creator.ipynb` in this repository.


# Training models

## Layer segmentation model 
U-Net was used for the layer segmentation. This [repository](https://github.com/KogenNobori/Pytorch-UNet) was used in training and analysis. Branches `without_noise`, `speckle_10p_m0v0.5`, `speckle_10p_m0v1` were used for the three training and testing settings discussed in the report. 



## Classification model
ResNet and Swin Transformer were trained for classification. The Kaggle Notebooks used are included in `classification/` directory. 

## Trained models
The trained models for layer segmentation and classification can be found via the links in the table below.

| Segmentation       | Classification |
|--------------------|----------------|
| [without_noise](https://drive.google.com/drive/folders/1bTbhaxbTjpxL4eNqFJCBGx1AfcHdCFI4?usp=sharing)      | [ResNet-34](https://drive.google.com/drive/folders/1IYn0Q4z-EYv8h6o3_FpDmtbG7WtRj6H4?usp=sharing)      |
| [speckle_10p_m0v0.5](https://drive.google.com/drive/folders/1CQjfBFxTWKLO7grzdc0oPfQ2QwUclr0J?usp=sharing) | [Swin-T](https://drive.google.com/drive/folders/1yEDsw4hHVlXlSVYLhV6GsGdS4fXnIMJS?usp=sharing)         |
| [speckle_10p_m0v1](https://drive.google.com/drive/folders/1jCqCHZ91DKkgxz0_AMNnE6dbRLIYB4qK?usp=sharing)   |                |


