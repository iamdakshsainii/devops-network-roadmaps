---
title: "Deep Learning Foundations for AI Engineers"
slug: "deep-learning-foundations-ai"
tags: "DEEP-LEARNING,NEURAL-NETWORKS,PYTORCH,TRANSFER-LEARNING,TRANSFORMERS"
description: "Learn how neural networks actually learn, when to fine-tune instead of train from scratch, and how CNNs, RNNs, and Transformers fit together."
primaryKeyword: "deep learning foundations for AI engineers"
---

## Understanding Why Deep Learning Exists

A recommendation engine at Swiggy needs to predict what Rahul wants to order at 9 PM on a Tuesday, based on a photo of a dish, his order history, and the text in a review. A hand-written rule cannot capture that. No engineer can sit down and write `if craving == "spicy" and rain == True: recommend biryani` at the scale of forty million users.

Classical machine learning models like XGBoost or logistic regression need someone to hand-engineer the features first. Someone has to decide that "average order value in the last 30 days" or "distance from restaurant" matters. That works well for structured, tabular data. It falls apart the moment the input is a raw image, a full sentence, or an audio clip, because nobody can hand-engineer "curviness of the letter S in this photo" as a feature.

**Deep learning** is a family of models, called neural networks, that learn their own features directly from raw data instead of requiring a human to define them. Stack enough learnable layers together and the network discovers, on its own, that early layers should detect edges, middle layers should detect shapes, and late layers should detect "this is a dosa" - without anyone writing a single feature-extraction rule.

This module builds the mental model an AI engineer actually needs: not how to invent new architectures, but how to recognize when to reach for a neural network, how to use a pre-trained one instead of training from scratch, and how the building blocks (CNNs, RNNs, Transformers) fit into the applications you will build in every module after this one.

> 📌 **Remember:** As an AI engineer, you will almost never train a neural network from random weights. You will fine-tune or call a pre-trained one. This module teaches you enough of the internals to make that decision well, not to become a deep learning researcher.

### Where this fits in the roadmap

Everything from this point forward builds on top of what you learn here. The **Transformer architecture** covered later in this module is the same architecture that powers every large language model you will use in the LLM Fundamentals module. **Transfer learning**, covered here as a core idea, is the exact reasoning you will use when deciding between RAG and fine-tuning three modules from now. Get comfortable with these ideas now; they do not go away.

### What classical ML still does better

* Structured, tabular data with a moderate number of rows (thousands, not millions)
* Situations where you need to explain exactly why a prediction was made
* Fast training and inference on a laptop, with no GPU required

---

## Understanding How a Neural Network Is Built

### What layers, weights, and activations actually are

A neural network is a stack of layers. Each layer takes a set of numbers in, multiplies them by learned numbers called **weights**, adds a learned number called a **bias**, and passes the result through a non-linear function called an **activation function**. That's the entire mechanism, repeated dozens or hundreds of times.

Think of each layer like a factory floor with adjustable machines. Raw material (your input data, converted to numbers) comes in one end. Each machine (a neuron) adjusts the material slightly according to settings (weights) that started random and get tuned over time. By the time the material reaches the last machine, it has been transformed into a prediction.

* **Weights** - the tunable numbers that decide how much each input matters. Training is the process of adjusting these.
* **Bias** - an extra tunable number per neuron that shifts the output, independent of the input.
* **Activation function** - a non-linear function applied after the weighted sum. Without it, stacking layers would collapse into one giant linear equation, no matter how many layers you add.

### Why you need non-linearity at all

If every layer only did multiplication and addition, ten layers would behave exactly like one layer, because linear operations stacked on linear operations are still linear. Real-world patterns (a face, a sentence's meaning, a fraud pattern) are not linear. The activation function is what lets a network bend and curve to match those patterns.

The three activation functions you will actually encounter:

| Activation | What it does | When it shows up |
|:---|:---|:---|
| ReLU | Outputs 0 for negative input, passes positive input through unchanged | Default choice for hidden layers in almost every modern network |
| Sigmoid | Squashes any input to a value between 0 and 1 | Output layer for binary classification |
| Softmax | Converts a list of numbers into probabilities that sum to 1 | Output layer for multi-class classification |

### Building a simple network in PyTorch

```python
import torch
import torch.nn as nn

class DigitClassifier(nn.Module):
    """
    A small MLP (Multi-Layer Perceptron) that classifies
    handwritten digits (0-9) from 28x28 pixel images.
    """
    def __init__(self):
        super().__init__()
        # 784 = 28*28 flattened pixels going in
        self.layer1 = nn.Linear(784, 128)
        self.activation1 = nn.ReLU()
        # Second hidden layer narrows the representation
        self.layer2 = nn.Linear(128, 64)
        self.activation2 = nn.ReLU()
        # Output layer: one score per digit class (0-9)
        self.output_layer = nn.Linear(64, 10)

    def forward(self, x):
        x = self.activation1(self.layer1(x))
        x = self.activation2(self.layer2(x))
        # No softmax here - PyTorch's loss function applies it internally
        return self.output_layer(x)
```

> **Note:** An MLP (Multi-Layer Perceptron) is the simplest kind of neural network - just stacked layers where every neuron connects to every neuron in the next layer. It is the starting point before CNNs and Transformers add more specialized structure.

---

## Understanding Forward and Backward Propagation

### Forward propagation in plain terms

**Forward propagation** is simply running data through the network from input to output, exactly as shown in the code above. Data goes in one end, predictions come out the other. This part is not complicated - it's a sequence of multiplications, additions, and activation functions.

### How the network actually learns: backpropagation

The interesting part is what happens next. The network makes a prediction, compares it to the correct answer using a **loss function**, and gets a number representing how wrong it was. **Backpropagation** is the algorithm that works backward from that error, layer by layer, calculating exactly how much each individual weight contributed to the mistake.

Think of it like a company doing a retrospective after a failed product launch. You don't just say "we failed" - you trace backward: which decision caused this, which decision caused that decision, all the way back to the first choice. Backpropagation does this mathematically using calculus (the chain rule), computing a **gradient** for every single weight in the network - a number that says "increase this weight slightly and the error goes up" or "increase this weight and the error goes down."

> 📌 **Engineering Decision:** You will never hand-derive backpropagation gradients in real work. PyTorch's `autograd` does this automatically. Understand the concept well enough to reason about *why* training is stuck or diverging - that is the only place this knowledge earns its keep day to day.

### Gradient descent - actually updating the weights

Once every weight has a gradient, **gradient descent** is the rule that updates each weight a small step in the direction that reduces the error. Do this thousands of times, over thousands of examples, and the weights gradually settle into values that make good predictions.

The size of each step is controlled by the **learning rate**. Too small, and training crawls. Too large, and the network overshoots and never settles - which is the single most common reason a beginner's "model doesn't work."

```python
import torch.optim as optim

model = DigitClassifier()
loss_function = nn.CrossEntropyLoss()
# lr=0.001 is a reasonable starting point for Adam - not too timid, not reckless
optimizer = optim.Adam(model.parameters(), lr=0.001)

for images, labels in train_loader:     # train_loader defined in the hands-on lab below
    optimizer.zero_grad()               # clear gradients from the last step
    predictions = model(images)         # forward propagation
    loss = loss_function(predictions, labels)
    loss.backward()                     # backpropagation - computes all gradients
    optimizer.step()                    # gradient descent - updates all weights
```

> **Note:** `Adam` is an optimizer that adapts the learning rate for each weight individually, instead of using one fixed rate for the whole network. It combines momentum (remembering recent gradient direction) with per-parameter scaling, which is why it converges faster and more reliably than plain gradient descent on most real problems. It is the default choice unless you have a specific reason to use something else.

### Reading a loss curve without retraining

You can diagnose most training problems just by looking at the shape of the loss curve over time, without touching the model.

    Loss
     |
     |  \
     |   \___
     |       \____
     |            \_______   <- healthy: steady decline, flattening out
     |________________________
                          Steps

* **Steady decline, flattening near the end** - training is healthy.
* **Loss stays flat from step one** - learning rate is likely too low, or gradients are vanishing.
* **Loss spikes upward or oscillates wildly** - learning rate is too high, or gradients are exploding.

> 🔴 **Common Mistake:** Concluding "the model doesn't work" after a spiking, oscillating loss curve, then abandoning the architecture entirely. A learning rate that is too small or too large is one of the most common reasons a beginner's model fails to train properly - it is usually worth cutting the learning rate by 10x and rerunning before you suspect the architecture, the data, or the loss function.

---

## Understanding Transfer Learning

### The single most important engineering decision in this module

**Transfer learning** means starting from a model that has already been trained on a large, general dataset, and adapting it to your specific task instead of training a new network from random weights.

Here is the analogy that makes this click: hiring a chef who has already worked in ten different kitchens versus hiring someone off the street and teaching them to cook from zero. The experienced chef already knows knife skills, heat control, and plating - you only need to teach them your specific menu. That is transfer learning. Training from scratch is teaching someone to cook starting from "this is a knife."

### Why AI engineers almost never train from scratch

Training a large network from random weights requires millions of labeled examples and, often, GPU clusters running for days or weeks. A pre-trained model like ResNet (for images) or BERT (for text) has already learned general-purpose features - edges, textures, shapes, grammar, common word relationships - from massive datasets. You only need to adapt the last few layers to your specific task, using a dataset that might be a few hundred or a few thousand examples.

> 📌 **Engineering Decision:** For most applied AI projects, prefer a suitable pre-trained model over training from random weights. Training from scratch makes sense when no suitable pre-trained model exists, when your data distribution is radically different from anything pre-trained models have seen, or when you have enough data, compute, and a strong reason to build the model yourself. For the vast majority of applied work, that bar is not met, so fine-tuning is the default starting point.

### How fine-tuning works, conceptually

* Take a pre-trained model (say, an image classifier trained on millions of general images).
* Replace its final output layer with a new one sized for your specific classes (say, 5 categories of defective vs. good parts on a Bengaluru manufacturing line).
* Freeze the early layers (they already know general features like edges and textures) and only train the new final layers, or train the whole network with a very small learning rate.
* Train on your smaller, specific dataset. It converges far faster than training from scratch.

> 💡 **Practice:** This exact reasoning - "does the model already have the general capability and just need adapting, or is the capability genuinely missing" - reappears later when you decide between RAG and fine-tuning for LLMs. The pattern is identical: adapt an existing capability before building a new one from zero.

---

## Understanding Convolutional Neural Networks

### Why a plain MLP fails on images

Feed a photo into the MLP from earlier and it would flatten every pixel into one giant list, treating a pixel in the top-left corner as unrelated to its neighbor one pixel to the right. That throws away the single most useful fact about images: nearby pixels are related, and patterns (edges, textures, shapes) show up in small local regions, not the image as a whole.

### What a CNN actually does

A **Convolutional Neural Network (CNN)** solves this by sliding a small grid of learnable weights, called a **filter** or **kernel**, across the image, looking at a small local patch at a time. Each filter learns to detect one specific pattern - an edge, a curve, eventually (in deeper layers) something as specific as "dosa-shaped golden-brown region."

Think of a filter like a small stencil sliding across a wall, lighting up wherever it finds a shape that matches it. Early layers' filters light up on simple things like vertical edges. Later layers combine those into more complex shapes, and the deepest layers combine those into whole objects.

    Input Image        Filter (3x3)        Feature Map
    +----------+        +---+               +--------+
    | pixels   |  --->  |k k|  slides  -->   | edges  |
    | pixels   |        |k k|  across        | shapes |
    +----------+        +---+  the image     +--------+

* **Convolution layer** - applies the sliding filters, producing feature maps.
* **Pooling layer** - shrinks the feature map by keeping only the strongest signal in each small region, which reduces computation and makes the network less sensitive to a pattern shifting a few pixels.
* **Fully connected layer** - at the end, flattens what's left and makes the final classification, same as an MLP.

### From AlexNet to ResNet - the architectures you should recognize by name

| Architecture | What it introduced | Why it mattered |
|:---|:---|:---|
| AlexNet | Deep CNNs at scale, using GPUs | Proved deep learning could beat classical computer vision |
| VGGNet | Very deep, uniform small filters | Showed depth alone improves accuracy, up to a point |
| ResNet | Skip connections between layers | Solved vanishing gradients, allowing 100+ layer networks to train |

> **Note:** A skip connection lets a layer's input bypass a block of layers and be added back in further along, giving the gradient a shortcut path during backpropagation. Without this, very deep networks stopped learning because the gradient signal decayed to nearly zero by the time it reached early layers. This is the specific idea that made ResNet work where plain very-deep networks failed.

You do not need to be able to redraw these architectures. You need to recognize the names, know roughly what generation of technique they represent, and know that in practice you will load a pre-trained version of one of these (usually ResNet) rather than build it yourself.

---

## Understanding Sequence Models: RNNs, LSTMs, and GRUs

### Why images and sequences need different architectures

A CNN assumes nearby pixels matter. Text, audio, and time-series data have a different structure: order matters, and the meaning of a word depends on the words that came before it. "Bank" means something different in "river bank" versus "bank account," and only the preceding word tells you which.

### What a Recurrent Neural Network does

A **Recurrent Neural Network (RNN)** processes a sequence one element at a time, maintaining a **hidden state** - a running summary of everything it has seen so far - that gets updated at each step. It's the network equivalent of reading a sentence word by word while keeping a mental note of what the sentence has meant so far.

    "the" -> [RNN cell] -> hidden state 1
                |
    "bank" -> [RNN cell] -> hidden state 2 (remembers "the")
                |
    "loan" -> [RNN cell] -> hidden state 3 (remembers "the bank")

### The core weakness: vanishing and exploding gradients

Backpropagation through an RNN has to travel back through every single time step. For a long sequence, that gradient signal either shrinks toward zero (**vanishing gradients** - the network forgets anything more than a few steps back) or grows uncontrollably (**exploding gradients** - training becomes unstable). This is the same underlying failure mode as very deep CNNs before ResNet, just showing up along time instead of along depth.

### LSTM and GRU - the fix

**LSTM (Long Short-Term Memory)** networks add a separate memory pathway with learned "gates" that control what information gets kept, forgotten, or passed forward at each step. This lets the network preserve important information across long sequences without it decaying away.

**GRU (Gated Recurrent Unit)** uses a simpler gating structure and fewer parameters than LSTM, which can make it faster to train and easier to work with on some workloads, while often achieving comparable performance.

| | LSTM | GRU |
|:---|:---|:---|
| Speed | Slower, more parameters | Faster, fewer parameters |
| Accuracy | Slightly better on very long sequences | Comparable on most tasks |
| When to use | Long sequences, ample compute | Faster iteration, similar results needed |

> 🔴 **Common Mistake:** Assuming RNN/LSTM output is read the same way a person reads a sentence - strictly left to right, one word informing only the next. In practice, bidirectional variants read forward and backward simultaneously, and even plain LSTMs are combining information non-linearly through their gates, not just passing a word along untouched.

---

## Understanding the Transformer and Attention

### Why sequence-by-sequence processing became a bottleneck

RNNs and LSTMs process one element at a time, in order. That's slow (you can't parallelize a strictly sequential process across a GPU efficiently) and it still struggles to relate two words that are very far apart in a long document.

### What attention actually solves

The **attention mechanism** lets a model directly weigh the relevance of every other word in a sequence when processing one word, regardless of distance. In the sentence "The trophy didn't fit in the suitcase because it was too big," attention lets the model draw on information from distant words like "trophy" and "suitcase" when interpreting "it," without having to carry that connection step by step through a hidden state the way an RNN would. Which word "it" actually resolves to depends on the specific model and context - the point is that attention makes the long-range connection possible in a single step, not that it guarantees one particular interpretation.

Think of attention like a meeting where every participant can speak to every other participant directly, instead of a game of telephone where information has to pass through each person in sequence, degrading a little at each hop.

### The Transformer architecture

The **Transformer** is the architecture that uses attention as its core mechanism instead of recurrence. It is the dominant architecture behind modern LLMs, including GPT-style models, Llama, and many other widely used language models.

    Input tokens
         |
         v
    Token + positional information
         |
         v
    +------------+
    | Self-      |   each token looks at every
    | Attention  |   other token to build context
    +------------+
         |
         v
    +------------+
    | Feed-      |   processes each position's
    | Forward    |   representation further
    +------------+
         |
         v
    (block repeats several times)
         |
         v
    Output representation / next-token prediction

**Core Transformer mechanisms** - these are the architecture itself:

* **Self-attention** - each token in a sequence attends to every other token in the same sequence, building a context-aware representation.
* **Positional information** - self-attention on its own has no built-in sense of word order; "dog bites man" and "man bites dog" would look identical to it without this. Positional encoding or positional embeddings are added to each token so the model can tell where in the sequence it occurs. Different Transformer variants implement this differently, but every one needs some version of it.
* **Encoder-decoder attention** - in translation-style and sequence-to-sequence tasks, a decoder (generating output) attends to an encoder's representation of the input.
* **Encoder vs. decoder-style models** - Transformers are organized differently depending on the task. Encoder-based models such as BERT are built primarily for understanding input text. Decoder-based models such as GPT are built primarily for generating text. Encoder-decoder models such as T5 use both sides for sequence-to-sequence tasks like translation or summarization. The LLMs you'll use most in this roadmap are decoder-style.

**Built on top of Transformers** - these are capabilities and techniques that use the architecture, not part of the architecture itself:

* **In-context learning** - a Transformer-based LLM can perform a new task just from examples shown in the prompt, without any weight updates. You will use this constantly starting in the LLM Fundamentals module - it is the mechanism behind few-shot prompting.
* **Low-rank adaptation (LoRA)** - a technique for fine-tuning a Transformer by training a small number of additional parameters instead of updating the whole network. Covered in full in the Fine-Tuning module later in this roadmap.

Because attention lets every token connect to every other token in a single step, Transformers parallelize far better than RNNs and handle long-range relationships far more reliably. That combination is why they replaced RNNs as the default choice for almost all sequence tasks, text especially.

---

## Building and Fine-Tuning a Model Hands-On

This lab moves through the full arc of the module: build a small MLP from scratch, then fine-tune a pre-trained image classifier, so you feel the difference between the two approaches directly.

> 📌 **Remember:** Fine-tuning a classifier here is hands-on exposure to the workflow shape, not the fine-tuning skill this roadmap certifies. The version of fine-tuning that matters for your job - LoRA and PEFT applied to LLMs - is taught properly in the dedicated Fine-Tuning module later in this roadmap. Treat this lab as "see the pattern," not "master the technique."

### Step 1: Set up your environment

```bash
## Create and activate a virtual environment
python -m venv dl-env
source dl-env/bin/activate        ## on Windows: dl-env\Scripts\activate

## Install PyTorch and torchvision (includes pre-trained models)
pip install torch torchvision matplotlib
```

### Step 2: Build and train the MLP digit classifier from scratch

```python
import torch
from torchvision import datasets, transforms
from torch.utils.data import DataLoader

## Load the MNIST handwritten digit dataset, normalized to [0,1] range
transform = transforms.Compose([transforms.ToTensor()])
train_data = datasets.MNIST(root="data", train=True, download=True, transform=transform)
train_loader = DataLoader(train_data, batch_size=64, shuffle=True)

model = DigitClassifier()   ## the class defined earlier in this module
loss_function = torch.nn.CrossEntropyLoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

for epoch in range(3):
    total_loss = 0.0
    num_batches = 0
    for images, labels in train_loader:
        images = images.view(images.size(0), -1)   ## flatten 28x28 to 784
        optimizer.zero_grad()
        predictions = model(images)
        loss = loss_function(predictions, labels)
        loss.backward()
        optimizer.step()
        total_loss += loss.item()
        num_batches += 1
    print(f"Epoch {epoch + 1} finished, average loss: {total_loss / num_batches:.4f}")
```

> **Note:** `epoch` means one full pass through the entire training dataset. Three epochs means the model has seen every training image three times. `batch_size=64` means the model updates its weights after every 64 images, not after each individual image - this makes training faster and more stable. Average loss across the epoch is a more stable signal than a single batch's loss, which can jump around from batch to batch.

Expected output (your exact numbers will differ run to run - what matters is the trend):

```text
Epoch 1 finished, average loss: <value>
Epoch 2 finished, average loss: <value>
Epoch 3 finished, average loss: <value>
```

Expected behavior: average loss should generally decrease across the three epochs, though the exact values will vary between runs. That decline confirms the network is learning. This is training from scratch - notice how much setup, data, and time this takes for a genuinely simple task.

### Step 3: Prepare a pre-trained image classifier for fine-tuning

Now compare that to adapting a model that already knows how to see. This example sets up the fine-tuning workflow for a Bengaluru manufacturing line's defect-detection task with two classes.

> **Note:** This step demonstrates the *setup* - loading a pre-trained model and swapping its final layer. It does not include the dataset, transforms, or training loop needed to actually run fine-tuning end to end, so treat it as seeing the pattern rather than a complete trainable lab. The full workflow - dataset, `DataLoader`, freezing layers, training loop, and validation - is covered properly in the dedicated Fine-Tuning module later in this roadmap.

```python
import torch.nn as nn
from torchvision import models

## Load ResNet18 pre-trained on ImageNet (1000 general object classes)
pretrained_model = models.resnet18(weights="IMAGENET1K_V1")

## Freeze every existing layer - we don't want to destroy what it already learned
for param in pretrained_model.parameters():
    param.requires_grad = False

## Replace only the final layer for our 2-class defect detection task
num_features = pretrained_model.fc.in_features
pretrained_model.fc = nn.Linear(num_features, 2)   ## "defective" vs "good"

## Only the new final layer's weights will be trained
optimizer = torch.optim.Adam(pretrained_model.fc.parameters(), lr=0.001)
```

> 💡 **Practice:** Run this against a small dataset of your own (even 200-300 labeled images) and compare how few epochs it takes to reach good accuracy versus the from-scratch MLP above. That gap is the entire argument for transfer learning.

### Step 4: Explain attention with a worked example

```python
sentence = [
    "The", "trophy", "didn't", "fit", "in",
    "the", "suitcase", "because", "it", "was", "too", "big"
]

## This sentence illustrates the kind of long-range relationship
## attention can model. A trained Transformer can draw on information
## from tokens like "trophy" and "suitcase" when interpreting "it" -
## even though several words separate them in the sequence.
## The exact attention weights depend on the specific model, layer,
## and attention head, and are not something you can predict by hand.
print("Token being discussed:", sentence[8])
print("Possible relevant tokens:", sentence[1], "and", sentence[6])
```

> **Note:** This is only an intuition-building example, not a runnable attention mechanism, and it is not claiming the model definitely resolves "it" to "trophy" - the sentence is genuinely ambiguous between "trophy" and "suitcase" depending on context. Real self-attention computes actual weights mathematically using learned Query, Key, and Value matrices - covered at the level you need in the LLM Fundamentals module.

### Step 5: Diagnose a diverging loss curve without retraining

```python
## Simulated loss values from a run that used too high a learning rate
loss_history = [0.9, 1.4, 2.8, 5.1, 11.3, 24.7]

## Diagnosis: loss is increasing every step, not decreasing.
## This is the exploding-gradient / too-high-learning-rate pattern.
## Fix: reduce the learning rate by 10x (e.g. 0.01 -> 0.001) and rerun -
## do not change the architecture first.
print("Loss trend:", "diverging" if loss_history[-1] > loss_history[0] else "converging")
```

**What success looks like:** your MLP's loss should decrease across all three epochs (Step 2), your fine-tuned ResNet should reach reasonable accuracy on a small dataset within a handful of epochs rather than dozens (Step 3), and you should be able to state in one sentence why "trophy" is the correct attention target for "it" in the example sentence (Step 4).

---

## Quick Reference and Common Mistakes

### Quick reference table

| Term | What it means | Where you'll use it |
|:---|:---|:---|
| Weight / bias | Tunable numbers a network adjusts during training | Every layer of every network |
| Activation function | Non-linear function applied after each layer's weighted sum | ReLU in hidden layers, softmax/sigmoid at output |
| Backpropagation | Algorithm that computes how much each weight contributed to the error | Handled automatically by `autograd` |
| Learning rate | Step size for each weight update | Tune first when loss diverges or stalls |
| Transfer learning | Adapting a pre-trained model instead of training from scratch | Almost every real project |
| CNN | Architecture using sliding filters, best for images | Computer vision tasks |
| RNN / LSTM / GRU | Architectures that process sequences step by step | Largely replaced by Transformers for text |
| Transformer | Architecture using attention instead of recurrence | Every modern LLM |

### Common mistakes

Assuming deep learning always beats classical machine learning on tabular, structured data happens often with engineers new to the field, usually because deep learning gets more attention in the news. On a dataset of a few thousand rows with clean structured columns, XGBoost will usually match or beat a neural network while training in a fraction of the time. Reach for deep learning when the data is unstructured - images, text, audio - not by default.

Not normalizing input data before training is a subtle failure that shows up as a loss curve that never quite converges cleanly. Pixel values from 0-255, or feature columns with wildly different scales, make the loss surface hard to navigate. Choose a normalization strategy appropriate to the model and data: for image models, pixel scaling and model-specific normalization (matching whatever the pre-trained model expects) is standard; for numerical features, standardization or another appropriate scaling method is usually the right call. There isn't one universal normalization rule that fits every model.

Training from scratch when fine-tuning a small dataset would work just as well wastes real time and compute for no accuracy benefit. If a pre-trained model exists for your data type, and your dataset is under a few thousand examples, fine-tuning should be the default starting point, not an afterthought.

Misreading how attention or LSTM processing works, assuming it strictly mirrors left-to-right human reading, leads to confusion when a model connects two distant words correctly. Attention explicitly allows any token to relate to any other token regardless of position, and bidirectional variants read in both directions at once - neither works the way a person scanning a page top to bottom does.

Ignoring GPU memory limits and being surprised by an out-of-memory crash happens most often when someone increases batch size to "make training faster" without checking available memory first. Larger batches use proportionally more GPU memory. If training crashes with an OOM error, reduce the batch size before assuming something else is wrong.

