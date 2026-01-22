# Instruction Fine-Tuning DeepSeek R1

This repository provides a streamlined workflow for instruction fine-tuning the **DeepSeek R1** model using **Unsloth** for efficient training, **4-bit quantization** for reduced memory usage, and **LoRA (Low-Rank Adaptation)** for parameter-efficient fine-tuning.

The setup is optimized to run on GPUs with limited VRAM while maintaining strong performance and reproducibility.

---

## Key Features

* **Unsloth Integration**: Accelerates fine-tuning and reduces memory overhead.
* **4-Bit Quantization**: Compresses model weights to 4 bits, enabling training on consumer-grade GPUs.
* **LoRA Fine-Tuning**: Adapts the model by training a small number of parameters instead of updating all weights.
* **Experiment Tracking**: Supports **Weights & Biases (W&B)** for logging and model versioning.
* **Hugging Face Hub Support**: Seamless model loading and saving via Hugging Face.

---

## Requirements

All required packages can be installed via `pip`:

```bash
pip install package_name
```

> **Note**: Refer to the project notebooks or scripts for the exact list of dependencies.

---

## Setup Instructions

### 1. Hugging Face Account & API Key

1. Create an account on [Hugging Face](https://huggingface.co/).
2. Navigate to your **Profile → Settings → Access Tokens**.
3. Generate a new API token.
4. Save the token securely:

   * As an environment variable, or
   * In **Colab Secrets** (recommended when using Google Colab).

This token is required to download and upload models from/to the Hugging Face Hub.

---

### 2. Weights & Biases (Optional but Recommended)

To track experiments and store training metrics:

1. Create an account on [Weights & Biases](https://wandb.ai/).
2. Generate your W&B API key.
3. Store the key securely as an environment variable or in Colab Secrets.

---

## Training Approach

### 4-Bit Quantization

The model is loaded using **4-bit quantization**, significantly reducing GPU memory consumption. This enables fine-tuning large models like DeepSeek R1 on hardware with limited VRAM.

### LoRA (Low-Rank Adaptation)

Instead of updating all model parameters, **LoRA** introduces a small set of trainable adapter weights. This approach:

* Reduces training time and memory usage
* Preserves the base model weights
* Enables efficient experimentation with new tasks and datasets

---

## Usage

1. Install dependencies
2. Configure Hugging Face and W&B API keys
3. Load the DeepSeek R1 model with Unsloth
4. Apply 4-bit quantization and LoRA
5. Start instruction fine-tuning

Detailed usage examples are provided in the training scripts and notebooks.

---

## Notes

* Ensure that your GPU supports the required CUDA version.
* For best performance, use the latest versions of Unsloth and PyTorch.
* Monitor GPU memory usage when adjusting batch size or sequence length.

---

## License

Specify the license applicable to this project here.

---

## Acknowledgements

* [DeepSeek](https://www.deepseek.com/) for the base model
* [Unsloth](https://github.com/unslothai/unsloth) for efficient fine-tuning utilities
* [Hugging Face](https://huggingface.co/) for model hosting and tooling
* [Weights & Biases](https://wandb.ai/) for experiment tracking



