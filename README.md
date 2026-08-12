# Dogs vs. Cats Image Classification 🐶🐱

A Deep Learning project that classifies images as either a "Dog" or a "Cat" using a Convolutional Neural Network (CNN). Built with TensorFlow and Keras, this project processes Kaggle's famous "Dogs vs. Cats" dataset and trains a binary classifier capable of distinguishing between the two animals.

---

## 📊 Dataset

The model is trained on the **[Dogs vs. Cats dataset](https://www.google.com/search?q=https://www.kaggle.com/datasets/salader/dogs-vs-cats)** from Kaggle.

* **Training Data:** 20,000 images (10,000 cats, 10,000 dogs).
* **Testing Data:** 5,000 images.
* **Image Dimensions:** Resized to `256x256` pixels.

---

## 🧠 Model Architecture

The classifier is a Custom Convolutional Neural Network (CNN) built using the `Sequential` API in Keras. It features:

1. **Convolutional Blocks (x3):**
* `Conv2D` layers (32, 64, and 128 filters of size 3x3) with ReLU activation.
* `MaxPooling2D` layers (2x2) for downsampling.
* `BatchNormalization` for faster and more stable training.


2. **Fully Connected Classifier:**
* `Flatten` layer to convert the 2D feature maps to 1D.
* `Dense` layer with 128 neurons and `Dropout(0.25)`.
* `Dense` layer with 64 neurons and `Dropout(0.5)` to prevent overfitting.


3. **Output Layer:**
* Single node `Dense` layer with `sigmoid` activation for binary classification (0 = Cat, 1 = Dog).



---

## 📈 Performance

The model was trained for 10 epochs using the `Adam` optimizer and `binary_crossentropy` loss.

* **Training Accuracy:** ~96.3%
* **Validation Accuracy:** ~81.7%

*Note: Visualizations for Training vs. Validation Accuracy and Loss are included in the notebook to help identify model performance and overfitting.*

---

## ⚙️ How to Run the Notebook

### 1. Prerequisites

This notebook is designed to run seamlessly in **Google Colab**. You will need a Kaggle account and an API token to download the dataset.

* Go to [Kaggle](https://www.kaggle.com/) -> Profile -> Settings -> **Create New API Token**.
* This will download a `kaggle.json` file.

### 2. Execution Steps

1. Click the "Open in Colab" badge at the top of this README.
2. Upload your `kaggle.json` file to the Colab environment when prompted, or mount your Google Drive if you store it there.
3. Run the cells sequentially. The notebook will automatically:
* Create the Kaggle directory and move the keys.
* Download and extract the dataset.
* Build the data generators.
* Train the model.
* Plot the accuracy and loss graphs.



### 3. Testing with Custom Images

To test the model on your own images:

1. Upload an image (e.g., `dog.jpg` or `cat.jpg`) to the Colab `/content/` directory.
2. Use the provided OpenCV script at the bottom of the notebook to read and resize the image.
3. The model will output its prediction: `"Our Projects Classify that is a Dog"` or `"Our Projects Classify that is a Cat"`.


---

## 🛠️ Tech Stack & Dependencies

* Python 3.x
* TensorFlow / Keras (Deep Learning framework)
* OpenCV (`cv2`) (Image preprocessing)
* Matplotlib (Data visualization)
* Kaggle API (Data retrieval)
