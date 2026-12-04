# Byte Pair Encoding (BPE) Tokenizer

A hands-on Jupyter Notebook that explores **Byte Pair Encoding (BPE)**, a subword tokenization technique used in language models. The project implements the core BPE workflow in Python, tests encoding and decoding, demonstrates regex-based text pre-tokenization, and compares the results with OpenAI's `tiktoken` library.

## Project Overview

The notebook walks through how text can be converted into a sequence of token IDs and how frequently occurring byte pairs can be merged to build a vocabulary.

It uses a sample text about the Mexican painter Frida Kahlo to demonstrate the algorithm.

## Features

- Convert UTF-8 text into a sequence of byte values.
- Count adjacent byte-pair frequencies.
- Merge the most frequent pair and assign it a new token ID.
- Build a vocabulary from the learned merge rules.
- Encode text into token IDs using the learned merges.
- Decode token IDs back into readable text.
- Check round-trip encoding and decoding with sample inputs.
- Demonstrate a GPT-2-style regex pattern for pre-tokenization.
- Compare tokenization output from `tiktoken` using the GPT-2 and `cl100k_base` encodings.

## How It Works

1. **Byte conversion:** The input text is encoded as UTF-8 and represented as integer byte values (0–255).
2. **Pair counting:** The notebook counts adjacent pairs of token IDs.
3. **Merging:** The most frequent pair is replaced with a new token ID. The merge rule is saved.
4. **Vocabulary construction:** The original 256 byte values and the newly created merged tokens form the vocabulary.
5. **Encoding:** New text is converted to bytes, then the learned merge rules are applied in order to produce token IDs.
6. **Decoding:** The byte sequences represented by the token IDs are concatenated and decoded as UTF-8.

The notebook sets `vocab_size = 276`, so it learns 20 merges beyond the initial 256 byte values.

## Project Structure

```text
.
├── main.ipynb      # BPE implementation, experiments, and tiktoken comparison
└── README.md       # Project documentation
```

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- `regex`
- `tiktoken`

Install the required packages:

```bash
pip install notebook regex tiktoken
```

## Run the Notebook

1. Clone this repository:

   ```bash
   git clone https://github.com/<your-username>/<your-repository>.git
   ```

2. Open the project directory:

   ```bash
   cd <your-repository>
   ```

3. Install the dependencies:

   ```bash
   pip install notebook regex tiktoken
   ```

4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `main.ipynb` and run the cells from top to bottom.

## Example Usage

After running the notebook, the `encode()` and `decode()` functions can be used to test the learned tokenizer:

```python
token_ids = encode("Adarsh Anand!!")
print(token_ids)

decoded_text = decode(token_ids)
print(decoded_text)
```

The notebook also checks that decoding encoded sample text reproduces the original text.

## Libraries Used

| Library | Purpose |
|---|---|
| Python | Core implementation of BPE |
| `regex` | Unicode-aware regular-expression pre-tokenization |
| `tiktoken` | Comparison with existing GPT tokenizer encodings |
| Jupyter Notebook | Interactive implementation and experiments |

## Notes and Limitations

- This is an educational implementation intended to explain the main ideas behind BPE; it is not a production-ready tokenizer.
- The merge rules are learned from the sample text in the notebook. The resulting vocabulary is therefore limited to that training text.
- The regex section demonstrates a GPT-2-style splitting pattern. It is separate from the basic BPE training implementation.
- `tiktoken` is used for comparison; it is not used to implement the custom BPE encoder or decoder.
- The notebook should be executed from the first cell onward because later cells depend on variables and merge rules created earlier.

## Learning Outcomes

By exploring this project, you can understand:

- How byte-level tokenization works.
- Why frequent byte pairs are merged into larger tokens.
- How a tokenizer builds and uses a vocabulary.
- How encoding and decoding work as inverse operations.
- How a simple BPE implementation relates to tokenization used in language models.

## License

Add a license file if you intend to publish or distribute this project under a specific open-source license.
