# Methodology

## 1. Face Generation
- Dataset: CelebA (202,599 images)
- Input: 100-D noise vector; output: 64×64 RGB image
- Training loop: fully connected generator and discriminator, BCE loss, Adam (lr 0.0002)
- A convolutional DCGAN is also defined in the notebook

## 2. Face Swapping
- MediaPipe FaceMesh landmarks
- Delaunay triangulation and affine warping
- Blending with OpenCV seamlessClone

## 3. Deepfake Detection
- Dataset: Real and Fake Face Detection
- Model: pretrained ResNet18, frozen backbone, new two-class head
- Loss and optimizer: cross-entropy, Adam
- Result: 62.8% validation accuracy after 5 epochs
- Next steps: unfreeze later layers, add augmentation, train longer
