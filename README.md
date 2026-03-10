# 🥦 Vegetable Image Classification using CNN

A Deep Learning project that classifies vegetable images using a Convolutional Neural Network (CNN) built with PyTorch.
The model learns visual features such as color, texture, and shape to accurately identify different vegetable categories.

# 📌 Project Overview

Image classification is a core task in Computer Vision. In this project, a CNN model is trained to automatically recognize vegetables from images.

The model extracts spatial features from images using convolutional layers and predicts the correct vegetable class.

This project demonstrates how deep learning models can be applied to real-world image classification problems.

# 🧠 Model Architecture

The CNN model consists of multiple layers:

Convolutional Layers

Extract important visual features from images.

ReLU Activation Function

Introduces non-linearity into the model.

Max Pooling Layers

Reduces spatial dimensions and computation.

Fully Connected Layers

Performs final classification.

Softmax Output Layer

Produces probability scores for each vegetable class.

# 📂 Dataset

The dataset contains images of different vegetables used for training and testing the model.

Typical dataset structure:
```
dataset
│
├── train
│   ├── tomato
│   ├── potato
│   ├── carrot
│   ├── capsicum
│
├── test
│   ├── tomato
│   ├── potato
│   ├── carrot
│   ├── capsicum

```
# ⚙️ Data Preprocessing

Images are preprocessed before training the model.

Steps include:

Image resizing (224 × 224)

Conversion to tensor format

Normalization of pixel values

Example transformation:
```
transform = transforms.Compose([
    transforms.Resize((224,224)),
    transforms.ToTensor(),
    transforms.Normalize((0.5,), (0.5,))
])
```
# 🚀 Training Details

The model is trained using the following configuration:

Parameter	Value
Loss Function	CrossEntropyLoss
Optimizer	Adam
Batch Size	32
Epochs	5

The model learns by minimizing the loss using backpropagation and gradient descent.

# 📊 Model Performance

After training, the CNN model achieves high accuracy in identifying vegetable classes.

The trained model can correctly classify new unseen vegetable images.

Example prediction:

Input Image → Broccoli

Model Prediction → Broccoli
Confidence → 95%
🛠 Technologies Used

Python

PyTorch

Torchvision

NumPy

Matplotlib

Google Colab / Jupyter Notebook

# 📦 Installation

Clone the repository:

[https://github.com/BhupatiNadar/Vegetable-image-Classification-using-CNN-.git](https://github.com/BhupatiNadar/Vegetable-image-Classification-using-CNN-.git)

Move into the project directory:

cd Vegetable-Image-Classification-CNN

Install required libraries:

pip install torch torchvision matplotlib numpy
▶️ How to Run the Project

Run the training script:

python train.py

To test the model on a new image:

img = Image.open("broccoli.jpg")
img = transform(img)
img = img.unsqueeze(0)

model.eval()
with torch.no_grad():
    output = model(img)
# 📌 Applications

Smart agriculture systems

Automated vegetable sorting

Grocery store inventory management

Computer vision learning projects

# 🔮 Future Improvements

Implement Transfer Learning (ResNet, EfficientNet)

Increase dataset size

Deploy the model using Streamlit or Flask

Build a web app for real-time prediction

# 🤝 Contributing

Contributions are welcome!
Feel free to fork this repository and submit a pull request.

# 📜 License

This project is open-source 
