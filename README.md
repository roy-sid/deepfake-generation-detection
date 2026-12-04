# Deepfake Generation and Detection

A college project (Minor Project 2) exploring face generation, real/fake face classification and face swapping.

![GAN Progression](outputs/generated_faces/output_with_numbers.gif)
*Sample GAN outputs on CelebA.*

## Components

- **Generation:** GAN trained on CelebA to produce 64×64 faces
- **Detection:** ResNet18 transfer learning (frozen backbone, new two-class head)
- **Face swapping:** MediaPipe FaceMesh, Delaunay triangulation and OpenCV seamlessClone

## Results

The classifier reached **62.8% validation accuracy** after 5 epochs. It is a learning baseline, not a production-ready detector.

![GAN Loss](outputs/plots/gan_loss_curve.png)
![Classifier Loss](outputs/plots/classifier_loss_accuracy.png)

## Face Swapping (Proof of Concept)

| Source | Original | Swapped |
|---|---|---|
| ![](outputs/face_swapping/source_image.jpg) | ![](outputs/face_swapping/target_video(GIF).gif) | ![](outputs/face_swapping/swapped_output_preview(GIF).gif) |

Blending artifacts are visible with this classical method.

## Datasets

- [CelebA](https://www.kaggle.com/datasets/jessicali9530/celeba-dataset)
- [Real and Fake Face Detection](https://www.kaggle.com/datasets/ciplab/real-and-fake-face-detection)

## Tech Stack

Python, PyTorch, Torchvision, OpenCV, MediaPipe, Matplotlib, Google Colab

## Running

Open `deepfake_pipeline.ipynb` in Colab, upload your `kaggle.json`, and run the cells in order. See [methodology](docs/methodology.md).

## Author

Siddhant Roy ([GitHub](https://github.com/roy-sid))
