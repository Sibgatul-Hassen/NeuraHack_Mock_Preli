# TransitText | Take It Safely

We combined a multilingual lexical classifier (78%) and a kernel ridge classifier on frozen multilingual E5-small embeddings (22%). For messages with no strong cue for the five specific complaint types, we allowed an additional score margin of 0.12 for Other. The lexical model adds phonetic tokens and short character fragments that align Bengali script and Latin transliterations. The notebook contains the full Bengali-to-Latin character table and normalization method. The notebook reproduces the character and word TF-IDF, logistic regression, vocabulary matching, embedding pooling, training-fold centering and class scoring. Every original labelled observation used for evaluation is held out from fitting. We authored the 90 multilingual examples, 36 vocabulary documents and phrase cues from the category descriptions before inspecting competition message text.

## Validation

We compared candidates on the 60 official labelled examples with repeated stratified five-fold validation (seeds 42, 73, 123). The final configuration scored 0.8868, 0.8701, 0.8842 for mean Macro F1 0.8804. The previous lexical/E5 blend without phonetic features averaged 0.8632, and the earlier expanded lexical model averaged 0.8241. Simpler E5 pipelines and the multilingual NLI model scored lower. We selected the method and Other adjustment on these validation results, so these are model-selection estimates. None of these scores uses test labels.

## Reproduction

Use the official sample.csv, test.csv and sample_submission.csv or the original data ZIP. Attach them in a private Kaggle notebook, put the ZIP in Downloads or the working directory, or set NEURAHACK_DATA to the ZIP or extracted folder. Run notebook.ipynb with Python 3.10 or newer. The local verification used Python 3.13.15, NumPy 2.5.5, ONNX Runtime 1.23.2, and Tokenizers 0.22.1. The notebook uses the CPU and downloads pinned public weights if missing. For offline use, point NEURAHACK_E5 to a folder containing tokenizer.json and onnx/model_quantized.onnx from the pinned revision. It verifies their SHA-256 hashes. Run every cell in order to write submission.csv. Two clean executions produced identical CSV bytes.

## Disclosures

- Organizer data and taxonomy supplied by NSUCEC. No pre-existing external labelled feedback data was used.
- [Multilingual E5 small](https://huggingface.co/intfloat/multilingual-e5-small) and [Xenova ONNX conversion](https://huggingface.co/Xenova/multilingual-e5-small), MIT, revision 761b726dd34fb83930e26aab4e9ac3899aa1fa78.
- [NumPy](https://numpy.org/), [ONNX Runtime](https://onnxruntime.ai/), [Hugging Face Tokenizers](https://github.com/huggingface/tokenizers), Python standard library.
- [mDeBERTa NLI](https://huggingface.co/MoritzLaurer/mDeBERTa-v3-base-mnli-xnli), MIT, revision 8adb042d524ecd5c26d3e3ba0e3fbcf7e2d0864c, was used only in validation experiments.
- [OpenAI Codex](https://openai.com/codex/) assisted with planning, implementation and authoring synthetic material. Inference is local. No hosted inference service or API key is used.
