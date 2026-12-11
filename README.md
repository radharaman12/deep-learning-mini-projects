# Deep Learning Foundations

A collection of hands-on Deep Learning notebooks covering binary and multi-class neural networks, convolutional image classification, and recurrent sequence models using TensorFlow/Keras and scikit-learn.

## Projects

| Folder | Topic | Models / Techniques | Dataset |
|--------|-------|---------------------|---------|
| [`irrigation-prediction-ann`](./irrigation-prediction-ann/Basic.ipynb) | Irrigation Need Prediction | Keras `Sequential`, `Dense` (ReLU, Sigmoid), Min-Max scaling, SGD | Soil moisture, temperature & sunlight features |
| [`iris-perceptron-ann`](./iris-perceptron-ann/iris_project.ipynb) | Iris Classification | `Perceptron` (scikit-learn) vs. ANN (Keras `Dense`) | `Iris.csv` |
| [`mnist-perceptron-ann-cnn`](./mnist-perceptron-ann-cnn/mnist_project.ipynb) | Handwritten Digit Recognition | Perceptron vs. ANN vs. CNN (`Conv2D`) | MNIST CSV *(ignored in Git)* |
| [`quotes-rnn-lstm`](./quotes-rnn-lstm/Quotes.ipynb) | Sequence / Text Modeling | `Tokenizer`, `Embedding`, `SimpleRNN` vs. `LSTM` | `qoute_dataset.csv` |
| [`sentiment-rnn`](./sentiment-rnn/segmentRNN.ipynb) | Sentiment Classification | `Tokenizer`, `SimpleRNN`, `Dense` | Custom text samples |

## Setup

1. Clone the repository and open the desired folder in Jupyter Notebook / JupyterLab / VS Code.
2. Install common dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn tensorflow jupyter
   ```
3. **MNIST note:** `mnist_train.csv` (~105 MiB) and `mnist_test.csv` are excluded via `.gitignore` because `mnist_train.csv` exceeds GitHub's 100 MiB file size limit. Place those two CSV files inside `mnist-perceptron-ann-cnn/` (or load MNIST via `tensorflow.keras.datasets.mnist`) before running `mnist_project.ipynb`.
