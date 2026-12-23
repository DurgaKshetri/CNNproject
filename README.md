# 🐱🐶 Cats vs Dogs Image Classification using CNN

## 📌 Project Overview

This project focuses on building a **Binary Image Classification Model** using Deep Learning and Convolutional Neural Networks (CNN).

The model is trained to identify and classify images into two categories:

- 🐱 **Cat**
- 🐶 **Dog**

Using the Cats and Dogs dataset provided by Microsoft, this project demonstrates the complete image classification workflow, including dataset downloading, image preprocessing, data augmentation, model building, training, and performance evaluation.

The model is developed using **Python, TensorFlow, and Keras**.

## 🎯 Project Objectives

- Understand the fundamentals of Convolutional Neural Networks (CNN).
- Load and preprocess image datasets.
- Identify and remove corrupted or invalid images.
- Perform data augmentation to improve model generalization.
- Build and train a CNN model using TensorFlow and Keras.
- Evaluate model performance using training and validation accuracy and loss.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| TensorFlow | Deep Learning Framework |
| Keras | Neural Network Development |
| NumPy | Numerical Operations |
| Pandas | Dataset Management |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Dataset Splitting |
| PIL (Pillow) | Image Validation |
| tqdm | Progress Tracking |

## 📂 Dataset

**Dataset Name:** Microsoft Cats and Dogs Dataset

The dataset contains images of cats and dogs organized into two directories:

- `PetImages/Cat`
- `PetImages/Dog`

**Download Dataset:**

[Download Cats and Dogs Dataset](https://download.microsoft.com/download/3/E/1/3E1C3F21-ECDB-4869-8368-6DEBA77B919F/kagglecatsanddogs_5340.zip)

The dataset is downloaded and extracted using the following commands:

```python
!wget https://download.microsoft.com/download/3/E/1/3E1C3F21-ECDB-4869-8368-6DEBA77B919F/kagglecatsanddogs_5340.zip

!unzip kagglecatsanddogs_5340.zip
```

## ⚙️ Project Workflow

The project follows these steps:

1. **Import Libraries:** Import the required Python libraries and frameworks.
2. **Load Dataset:** Access the Cat and Dog image directories.
3. **Create Image Paths and Labels:** Generate image paths and assign binary labels (Cat = 0, Dog = 1).
4. **Check Dataset:** Verify the number of image paths and labels.
5. **Create DataFrame:** Organize image paths and labels using Pandas.
6. **Validate Images:** Identify and remove corrupted or invalid images.
7. **Visualize Images:** Display sample images from the dataset.
8. **Analyze Dataset:** Visualize the distribution of cat and dog images.
9. **Train-Test Split:** Divide the dataset into training (80%) and testing (20%) sets.
10. **Data Augmentation:** Apply rotation, shearing, zooming, and horizontal flipping to training images.
11. **Image Preprocessing:** Resize images to 128 × 128 pixels and normalize pixel values.
12. **Build CNN Model:** Create a Convolutional Neural Network architecture.
13. **Compile Model:** Configure the optimizer, loss function, and evaluation metrics.
14. **Train Model:** Train the CNN model for 10 epochs.
15. **Visualize Performance:** Plot training and validation accuracy and loss graphs.

## 🧠 CNN Model Architecture

The Convolutional Neural Network consists of the following layers:

| Layer | Configuration |
|---|---|
| Conv2D | 16 filters, 3 × 3, ReLU |
| MaxPooling2D | Pooling |
| Conv2D | 32 filters, 3 × 3, ReLU |
| MaxPooling2D | 2 × 2 |
| Conv2D | 64 filters, 3 × 3, ReLU |
| MaxPooling2D | 2 × 2 |
| Flatten | Flatten feature maps |
| Dense | 512 neurons, ReLU |
| Output Dense | 1 neuron, Sigmoid |

### Model Configuration

- **Optimizer:** Adam
- **Loss Function:** Binary Crossentropy
- **Evaluation Metric:** Accuracy
- **Input Image Size:** 128 × 128 × 3
- **Batch Size:** 32
- **Epochs:** 10
- **Output Activation:** Sigmoid

## 📊 Data Augmentation

To improve the model's ability to recognize different image variations, the following augmentation techniques are applied to the training dataset:

- Rotation
- Shearing
- Zooming
- Horizontal Flipping
- Rescaling pixel values

Validation images are only rescaled to normalize pixel values.

## 📈 Model Evaluation

The model's performance is monitored using:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss

Accuracy and loss graphs are generated using Matplotlib to visualize the model's learning progress and identify potential overfitting.

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/DurgaKshetri/Cats-and-Dogs-Classification.git
```

### 2. Navigate to the Project Directory

```bash
cd Cats-and-Dogs-Classification
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn tqdm tensorflow scikit-learn pillow
```

### 4. Run the Project

Open the project notebook in Google Colab or Jupyter Notebook and execute the cells sequentially.

**Note:** The dataset is downloaded separately using the provided download commands. The dataset path in the original notebook is configured for Google Colab (`/content/PetImages`).

## 🔮 Future Improvements

- Increase the number of training epochs.
- Experiment with different CNN architectures.
- Apply Transfer Learning using VGG16, MobileNet, or ResNet.
- Improve model accuracy through hyperparameter tuning.
- Evaluate the model using precision, recall, and F1-score.
- Build a web application for real-time cat and dog image classification.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Deep Learning fundamentals.
- Convolutional Neural Networks (CNN).
- Image preprocessing and augmentation.
- TensorFlow and Keras.
- Binary image classification.
- Model training and performance visualization.

## 👨‍💻 Author

**Durga Bahadur Kshetri**

- GitHub: [@DurgaKshetri](https://github.com/DurgaKshetri)
- Portfolio: [durgakshetri.com.np](https://durgakshetri.com.np/)

---

⭐ If you find this project useful, consider giving it a star!
