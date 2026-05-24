# Malaria Detection Using Deep Learning

This repository contains a data science capstone project for detecting malaria infection in microscopic cell images. The project uses convolutional neural networks and transfer learning to classify blood cell images as either **Parasitized** or **Uninfected**.

The work was completed as part of the MIT Data Science Capstone coursework by Li Feng.

## Project Objective

Malaria remains a major public health challenge, and diagnosis often depends on microscopic examination of blood smear images. This project explores whether deep learning can help classify cell images automatically and support faster, more consistent malaria screening.

The goal is to build an image classification model that can distinguish:

- **Parasitized cells**: cells containing the Plasmodium parasite
- **Uninfected cells**: cells without the parasite

## Repository Contents

| File | Description |
| --- | --- |
| `Notebook_Malaria_Detection_Low_Code.ipynb` | Main Jupyter/Colab notebook containing data loading, preprocessing, model training, evaluation, and conclusions. |
| `Notebook_Malaria_Detection_Low_Code.html` | HTML export of the notebook for easy viewing without running code. |
| `Malaria+Detection+Problem+Statement.pdf` | Original project problem statement. |
| `Final Submission-Li Feng.pdf` | Final written project submission. |
| `Presentation-Li Feng.pdf` | Final presentation slides. |
| `LICENSE` | MIT License. |

## Dataset

The dataset contains microscopic cell images split into training and test sets:

- **Training images**: 24,958
- **Test images**: 2,600
- **Classes**: Parasitized and Uninfected
- **Image type**: Color microscopy images

The notebook expects the data to be available in Google Drive and mounted in Google Colab. The data folder structure used in the notebook is:

```text
cell_images/
  train/
    parasitized/
    uninfected/
  test/
    parasitized/
    uninfected/
```

Images are resized to `64 x 64 x 3` before modeling.

## Methods

The notebook workflow includes:

1. Mounting Google Drive in Colab
2. Loading image files from train/test folders
3. Resizing images to a common shape
4. Creating binary labels for parasitized and uninfected cells
5. Normalizing pixel values
6. Exploratory image visualization
7. RGB to HSV image exploration
8. Gaussian blurring exploration
9. One-hot encoding labels
10. Training and evaluating several deep learning models

## Models Tested

The project evaluates multiple modeling approaches:

| Model | Description | Test Accuracy |
| --- | --- | --- |
| Base CNN | Custom convolutional neural network with Conv2D, MaxPooling, Dropout, and Dense layers | ~98.3% |
| Model 1 | Modified custom CNN architecture | ~98.3% |
| Model 2 | CNN with Batch Normalization and LeakyReLU | ~96.4% |
| Model 3 | CNN with image data augmentation | ~97.0% |
| Model 4 | VGG16 transfer learning model | ~94.2% |

In this run, the best-performing models were the custom CNN models, with test accuracy around **98.3%**.

## Key Results

The strongest CNN model achieved high classification performance on the test set:

- Accuracy: approximately **98%**
- Balanced performance across both classes
- Precision, recall, and F1-score around **0.98** for parasitized and uninfected cells

The results suggest that a carefully designed CNN can classify malaria cell images effectively for this dataset.

## How To Run

The notebook was designed for Google Colab.

1. Open `Notebook_Malaria_Detection_Low_Code.ipynb` in Google Colab.
2. Upload or connect the dataset through Google Drive.
3. Confirm the dataset path matches the notebook.
4. Run the notebook cells in order.

The notebook uses Python libraries including:

```text
numpy
pandas
matplotlib
seaborn
Pillow
opencv-python
scikit-learn
tensorflow
keras
```

## Notes

- The dataset itself is not included in this repository.
- Model results may vary slightly depending on runtime, random seed, TensorFlow/Keras version, and hardware.
- The notebook includes multiple model experiments for comparison rather than a single production pipeline.

## License

This project is released under the MIT License. See [LICENSE](LICENSE) for details.
