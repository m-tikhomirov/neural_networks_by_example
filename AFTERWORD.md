# Afterword — From Dense Networks to Modern Architectures

The course ends with a dense MNIST classifier because dense layers expose the learning
mechanism cleanly: every output is a weighted sum, every gradient follows the same
connections backward, and every update is visible.

Real systems often use different layers because the structure of their data gives us
useful prior knowledge. The learning loop remains, but the connections inside the model
change.

## The input and output shapes come from the task

The input layer must receive the available measurements. MNIST supplies 28 × 28 grayscale
pixels, so the dense model receives 784 values.

The output layer must match the kind of answer:

| Task | Output |
|---|---|
| predict one unrestricted number | one linear value |
| answer one yes/no question | one logit, read through sigmoid |
| choose one of K categories | K logits, read through softmax |
| assign independent tags | one sigmoid logit per tag |

A digit classifier uses ten outputs because digit names are categories, not quantities.
Calling an image “8” is not numerically closer to “9” than to “1.”

Hidden-layer width and depth are not dictated in the same way. They are design choices,
usually selected by comparing validation results. A useful workflow is to begin with the
simplest baseline, add enough capacity to learn the training data, and keep the smallest
model that performs well on held-out examples.

## Why image models use convolutions

A dense layer gives every pixel position a different set of weights. A stroke learned at
the left side of an image is therefore not automatically recognized on the right. Part 13
makes that weakness visible by shifting MNIST digits only two pixels.

A convolutional layer learns a small filter and applies the same filter across the image.
This builds in two assumptions that are usually useful for pictures:

- nearby pixels are related;
- the same local pattern can matter at different positions.

These assumptions are called an **inductive bias**. A good architecture does not merely
contain many parameters; it connects them in a way that matches the data.

Different structures suggest different architectures. Convolutions fit grids, attention
fits sequences whose distant elements may interact, and message-passing networks fit
graphs. For tabular data, tree-based models are often a stronger baseline than a neural
network.

## From digit classes to the next token

An autoregressive language model repeatedly answers a multiclass question: given the tokens
so far, which token comes next? Its final layer produces one logit for every token in its
vocabulary, and cross-entropy rewards probability assigned to the observed next token. That
output step is the many-class mechanism from Part 10 on a much larger vocabulary.

The input cannot be a raw token number, because token numbers are arbitrary category names.
An **embedding table** gives every token a learned vector instead. Those vectors play the
same broad role as the hidden coordinates in XOR: they re-express inputs in a space that
makes later predictions easier.

Transformer blocks then add machinery that the small networks did not need:

- **attention** lets each token choose which other tokens matter for its current update;
- **feed-forward layers** transform each token representation with dense layers and
  nonlinearities;
- **residual connections and normalization** keep information and gradients usable through
  many layers;
- **adaptive optimizers and learning-rate schedules** make enormous training runs stable
  and efficient.

Those additions are substantial; a transformer is not merely the XOR program with larger
arrays. But its parameters are still learned by running a forward computation, measuring a
loss, backpropagating gradients, and applying updates. The small lessons provide the
mechanical foundation on which the larger architecture is built.

[← Back to the course overview](README.md)
