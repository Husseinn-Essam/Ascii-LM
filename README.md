# ASCII-LM: ASCII Art Language Model

A fine-tuned language model specialized in generating ASCII art using Llama-3.2-1B-Instruct as the base model. This project was made possible by utilizing Kaggle's free GPU quota

## Project Overview

ASCII-LM is a project that fine-tunes a language model to generate ASCII art. The model is trained on a curated dataset of ASCII art with various categories and can generate ASCII artwork based on text prompts.

## Features

- Fine-tuned Llama-3.2-1B-Instruct model for ASCII art generation
- Comprehensive data preparation pipeline
- Support for multiple ASCII art categories
- LoRA (Low-Rank Adaptation) for efficient fine-tuning
- Conversational format training data

## Project Structure

```
Ascii-LM/
├── README.md
├── data/
│   ├── cleaned_dataset.csv
│   └── conversationConvertedDataset.csv (I am using this)
├── data-preparation/
│   └── create-dataset.ipynb
├── asci-lm.ipynb
└── outputs/
```

## Quick Start

### Prerequisites

- Python 3.8+
- CUDA-compatible GPU / Kaggle account
- Hugging Face account and access token

### Installation

1. Clone the repository:
```bash
git clone <Repo link>
cd Ascii-LM
```

2. Install required packages:
```bash
pip install datasets pandas numpy matplotlib seaborn
pip install unsloth bitsandbytes accelerate peft trl
pip install sentencepiece protobuf huggingface_hub
```

3. Set up your Hugging Face token:
```bash
export HF_ACCESS_TOKEN="your_token_here"
```

## Dataset Preparation

The project uses ASCII art datasets from Hugging Face:

I used <a href="https://huggingface.co/datasets/apehex/ascii-art">`apehex/ascii-art`</a> as starter dataset and started cleaning it, by removing duplicates and normalizing line endings

### Data Processing Steps

1. **Load datasets** from Hugging Face
2. **Remove duplicates** based on content
3. **Normalize line endings** for consistency
4. **Convert to conversational format** for training
5. **Save cleaned datasets** for training

Run the data preparation notebook:
```bash
jupyter notebook data-preparation/create-dataset.ipynb
```

## Model Training

The training process uses:
- **Base Model**: `unsloth/Llama-3.2-1B-Instruct`
- **Fine-tuning Method**: LoRA (Low-Rank Adaptation)
- **Max Sequence Length**: 2048 tokens
- **Training Format**: Conversational format with system, user, and assistant roles

### Training Configuration

- **LoRA Rank**: 16
- **LoRA Alpha**: 16
- **Target Modules**: q_proj, k_proj, v_proj, o_proj, gate_proj, up_proj, down_proj
- **Learning Rate**: 2e-4
- **Batch Size**: 2 (with gradient accumulation steps of 4)

### Start Training

```bash
jupyter notebook ascii-lm.ipynb
```

## Dataset Statistics

The cleaned dataset contains:
- Thousands of ASCII art samples
- Multiple categories (animals, objects, symbols, etc.)
- Deduplicated and normalized content
- Conversational training format

## Usage

After training, the model can generate ASCII art based on category prompts:

```python
# Example usage (after training)
prompt = "Create an ASCII drawing in the following category: cat"
# Model generates ASCII art of a cat
```

## Training Details

- **Epochs**: 1 (to prevent overfitting)
- **Optimizer**: AdamW 8-bit
- **Scheduler**: Linear
- **Weight Decay**: 0.01
- **Mixed Precision**: BF16/FP16 support

## Technical Notes

- Uses Unsloth for efficient training
- 4-bit quantization for memory efficiency
- Gradient checkpointing for long sequences
- Special handling for ASCII art tokenization

## File Descriptions

- `ascii-lm.ipynb`: Main training notebook
- `data-preparation/create-dataset.ipynb`: Data preprocessing pipeline
- `data/cleaned_dataset.csv`: Cleaned ASCII art dataset
- `data/conversationConvertedDataset.csv`: Training-ready conversational dataset

## Acknowledgments 

This project would not have been possible without the following amazing contributors and resources:

- **[apehex](https://huggingface.co/datasets/apehex/ascii-art)** - For creating the comprehensive ASCII art dataset that serves as the foundation for this project.

- **[Unsloth](https://github.com/unslothai/unsloth)** - For providing the incredible optimization library that makes fine-tuning large language models accessible and efficient. Their implementation enabled training on consumer hardware that would otherwise require enterprise-grade resources.

- **Meta AI** - For the Llama-3.2-1B-Instruct base model that provides the strong foundation for ASCII art generation.

- **Hugging Face** - For the transformers library, datasets platform, and model hub that streamlined the entire machine learning workflow.

- **Kaggle** - For providing free GPU access that made the actual training feasible for this personal project.