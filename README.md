# Natural Language Processing Labs

This repository collects five Natural Language Processing notebooks. The labs cover language model fundamentals, attention and prompting, lexical and neural retrieval, retrieval-augmented generation, and contrastive fine-tuning.

## 📂 Project Structure

### [Lab 01: Language Model Fundamentals](./Lab-01-Language-Model-Fundamentals/Lab-01-Language-Model-Fundamentals.ipynb)
* **Text Representation:** NLTK tokenizers, Qwen token IDs, embeddings and contextual hidden states.
* **Generation:** Next-token prediction, greedy and sampled decoding, chat templates and KV caching.
* **Prompting:** Zero-shot, few-shot and step-by-step prompts; an optional DeepSeek API example.

### [Lab 02: Batching, Attention And Prompting](./Lab-02-Batching-Attention-And-Prompting/Lab-02-Batching-Attention-And-Prompting.ipynb)
* **Batching:** Variable-length tokenization, left/right padding and teacher-forcing labels.
* **Attention:** Single-head bidirectional and causal attention implemented with PyTorch.
* **Inference:** Batched generation, KV cache memory calculations and passage-based question answering.

### [Lab 03: Retrieval And RAG](./Lab-03-Retrieval-And-RAG/Lab-03-Retrieval-And-RAG.ipynb)
* **Lexical Retrieval:** BM25 on a small fictional campus passage collection.
* **Neural Retrieval:** MiniLM bi-encoder retrieval and cross-encoder reranking.
* **RAG:** Evidence-labeled prompts and optional Gemini generation through Colab AI.

### [Lab 04: BM25 And Retrieval Evaluation](./Lab-04-BM25-And-Retrieval-Evaluation/Lab-04-BM25-And-Retrieval-Evaluation.ipynb)
* **Evaluation:** Recall@k, Hit@k, reciprocal rank and binary nDCG@k from scratch.
* **Ranking:** NumPy BM25 implementation with term-frequency saturation and length normalization experiments.

### [Lab 05: Dense Retriever Fine-Tuning](./Lab-05-Dense-Retriever-Fine-Tuning/Lab-05-Dense-Retriever-Fine-Tuning.ipynb)
* **Baseline:** MiniLM-L3 retrieval over the full BEIR NFCorpus collection.
* **Learning:** Multiple Negatives Ranking Loss, multi-positive sampling, hard negative mining and a true multi-positive contrastive loss.
* **Analysis:** Graded nDCG, binary Recall, training curves and query-level before/after comparisons.

## 🛠️ Tech Stack

* **Language:** Python; Jupyter Notebook / Google Colab.
* **Libraries:** PyTorch, Transformers, Sentence Transformers, NumPy, pandas, Matplotlib, NLTK, datasets, BM25S and ir-measures.

## Running The Labs

1. Open each notebook in Jupyter or Colab and run its setup cells first. Use separate environments for language-model labs and retrieval labs: the original notebooks pin different Transformers versions.
2. Labs 01–02 use Qwen2.5-0.5B-Instruct and recommend PyTorch 2.6+ and a Colab T4 GPU, with CPU fallback. The first model download is approximately 1 GB.
3. Labs 03–05 target Python 3.11+. Lab 03 includes package installation; Lab 04 needs NumPy. Lab 05 has no installation cell: install `torch`, `sentence-transformers[train]`, `datasets`, `accelerate`, `numpy`, `pandas`, `matplotlib` and `ipykernel` in a dedicated environment. Its training APIs require compatible package versions; no newly tested lockfile is supplied.
4. Run each notebook with its own directory as the working directory. Lab 05 automatically downloads `nfcorpus.zip` there if it is absent. Model weights and generated training directories are excluded from version control.
5. Lab 01's optional DeepSeek call uses a runtime-only hidden key prompt and may incur account charges. Lab 03 generation requires Colab AI access. The remaining sections do not require those API calls.

## NFCorpus Data And Attribution

Only Lab 05 depends on NFCorpus. The inspected local ZIP is **2,448,432 bytes** and contains `corpus.jsonl`, `queries.jsonl`, and train/dev/test qrels beneath `nfcorpus/`; it contains no license file. It is deliberately excluded because the upstream terms permit academic use but do not explicitly grant redistribution rights.

The notebook preserves the [BEIR-hosted download](https://public.ukp.informatik.tu-darmstadt.de/thakur/BEIR/datasets/nfcorpus.zip). Alternatively, download that archive manually into the Lab 05 directory without extracting it. The notebook reads it directly and uses the original development split as validation. See [NFCorpus terms](https://www.cl.uni-heidelberg.de/statnlpgroup/nfcorpus/) and the [BEIR dataset overview](https://github.com/beir-cellar/beir#beers-available-datasets).

Please cite Vera Boteva, Demian Gholipour, Artem Sokolov and Stefan Riezler, **A Full-Text Learning to Rank Dataset for Medical Information Retrieval**, ECIR 2016.

---
