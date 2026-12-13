<p align="left">
  <img src="logo.png" width="900">
</p>

# Neural Networks by Example

Neural networks become easier to understand when every larger program is built from
a smaller program whose behavior you can already predict.

This course begins with one adjustable number, builds a dense classifier that
recognizes handwritten digits, and finishes by investigating its mistakes. Read the
notebooks in order: each part keeps the learning loop you already know and adds one
reason for the next piece to exist.

## The course

| Part | Lesson | What changes |
|---:|---|---|
| 1 | [One Number Learns One Fact](01_linear_regression.ipynb) | One weight follows a measured loss slope. |
| 2 | [One Number Learns from Several Facts](02_several_facts.ipynb) | Several examples share one weight and combine their gradient suggestions. |
| 3 | [Two Numbers Learn a Line](03_slope_and_bias.ipynb) | A bias lets the line move up and down as well as tilt. |
| 4 | [A Neuron Draws a Boundary](04_neuron_boundary.ipynb) | Two weighted inputs and a bias become a smooth yes/no decision. |
| 5 | [A Neuron Learns OR](05_train_or.ipynb) | Binary cross-entropy supplies the slope that trains the decision boundary. |
| 6 | [A Hidden Layer Makes XOR Possible](06_hidden_layer_xor.ipynb) | Two intermediate questions turn an impossible pattern into an easy one. |
| 7 | [Backpropagation Teaches the Hidden Layer](07_backpropagation.ipynb) | The output mistake is traced back to every connection that affected it. |
| 8 | [The Same Network in Matrix Form](08_matrices.ipynb) | Vectors and matrix multiplication perform the familiar scalar work together. |
| 9 | [PyTorch Automates the Same Bookkeeping](09_pytorch_xor.ipynb) | Autograd calculates the same gradients and SGD applies the same update. |
| 10 | [From Yes/No to One of Many](10_multiclass.ipynb) | Several logits, softmax, and cross-entropy choose among several classes. |
| 11 | [The Simplest MNIST Classifier](11_mnist_linear.ipynb) | A linear classifier learns directly from 784 image pixels. |
| 12 | [A Hidden Layer Improves MNIST](12_mnist_hidden.ipynb) | ReLU features improve the classifier; Keras compresses the same model. |
| 13 | [What the Classifier Gets Wrong](13_mnist_diagnostics.ipynb) | A confusion matrix, confident mistakes, and shifted digits reveal the model's limitations. |

## The thread running through every part

```text
inputs → prediction → loss → gradients → parameter update
```

The number of inputs, outputs, and parameters grows. The four training jobs do not:

1. **Forward:** use the current parameters to make a prediction.
2. **Measure:** turn the miss into one loss number.
3. **Backward:** find how each parameter affected that loss.
4. **Update:** move every parameter a small distance downhill.

Important formulas are first checked with nearby numerical values. Each notebook
then ends with the complete lesson code in one commented program that can be read from
top to bottom.

## After the course

- [Afterword: from dense networks to modern architectures](AFTERWORD.md) connects
  the course to convolutions, architecture choices, and language models.

## Companion: Andrej Karpathy's lectures as notebooks

Not part of this course. [`karpathy_lectures/`](karpathy_lectures/README.md) holds
read-along notebooks of two lectures by [Andrej Karpathy](https://karpathy.ai/): his
words and code, transcribed from the videos, with links to the originals.

- [Building micrograd](karpathy_lectures/micrograd.ipynb)
  (▶ [video](https://www.youtube.com/watch?v=VMj-3S1tku0)) writes a tiny autograd engine
  by hand: the backpropagation of Part 7 and the autograd of Part 9, from scratch.
- [Deep Dive into LLMs like ChatGPT](karpathy_lectures/deep_dive_into_llms.ipynb)
  (▶ [video](https://www.youtube.com/watch?v=7xTGNNLPyMI)) follows the full training stack
  of a language model, picking up where the Afterword leaves off.

## Running the notebooks

The saved outputs make the course readable without executing anything. To run and
change the examples yourself, open a terminal in this repository and enter:

```bash
cd llm
python3 -m pip install numpy matplotlib jupyter torch torchvision keras
python3 -m jupyter lab
```

Read this `README.md` for the course map, then open
`01_linear_regression.ipynb` in Jupyter to begin.

Parts 11–13 download MNIST on their first run and store it in the normal user cache.
The MNIST lessons run on the CPU and do not require a GPU.
