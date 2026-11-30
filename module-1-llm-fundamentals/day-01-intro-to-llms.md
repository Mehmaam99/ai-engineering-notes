# Day 1: Introduction to LLMs & Evolution

## 1. Evolution from Traditional NLP to Modern LLMs
- **Traditional NLP (Rule-Based & Statistical / TF-IDF):**
  - Relied on hand-crafted grammar rules or word-frequency counts (Bag-of-Words, TF-IDF).
  - Could not understand context or word order (e.g., `"dog bites man"` vs `"man bites dog"` looked identical in Bag-of-Words).
- **RNNs & LSTMs (Sequential Neural Networks):**
  - Read text **one word at a time** (left to right), passing a hidden state forward.
  - **Two Fatal Flaws:**
    1. **No Parallelism:** Word 100 cannot be processed until Word 99 finishes, making training on massive internet datasets painfully slow.
    2. **Forgetting Long Context:** Even with LSTMs, information from early in a long paragraph faded by the end (vanishing gradients / information bottleneck).
- **The Transformer Breakthrough (2017 — *"Attention Is All You Need"*):**
  - Replaced sequential recurrence with **Self-Attention**, allowing the model to look at **all tokens in a sequence simultaneously**.
  - Unlocked **GPU parallelism** → enabled training on trillions of tokens → gave rise to modern LLMs.

---

## 2. Autoregressive Next-Token Prediction & Training Stages
- **Core Mechanism (Autoregressive Generation):**
  - An LLM does **one thing** at its core: given a sequence of tokens $[t_1, t_2, \dots, t_k]$, predict the probability distribution for $t_{k+1}$.
  - It picks $t_{k+1}$, appends it to the input, and repeats in a loop until it outputs an **End-of-Sequence (`EOS`)** token or hits `max_tokens`.
- **How a Raw Text Completer Becomes ChatGPT/Claude (3 Stages):**
  1. **Pre-training (Self-Supervised):** Trained on trillions of internet tokens to predict the next token. Result = **Base Model** (great at completing text, bad at following instructions—if you ask *"What is the capital of France?"*, it might complete with *"What is the capital of Germany?"*).
  2. **Supervised Fine-Tuning (SFT):** Trained on curated `(Instruction, Ideal Answer)` pairs so it learns to act as a helpful Q&A assistant.
  3. **Alignment (RLHF / DPO):** Trained with human preference rankings (*"Response A is safer/more helpful than Response B"*) to reduce hallucinations, refusal errors, and toxic outputs.

---

## 3. Modern LLM Landscape: Proprietary vs Open-Weight
- **Proprietary / Closed-Weight Models (OpenAI GPT, Anthropic Claude, Google Gemini):**
  - Accessed via hosted APIs; weights are private.
  - **Pros:** Frontier reasoning quality, zero GPU infra to manage, fast time-to-market.
  - **Cons:** Per-token cost at scale, data leaves your VPC (unless enterprise ZDR), vendor lock-in.
- **Open-Weight Models (Meta Llama, Mistral, Alibaba Qwen, DeepSeek):**
  - Model weights are downloadable; you can self-host (vLLM/Ollama) or run via fast inference providers (Groq/Together).
  - **Pros:** Full data privacy (on-prem/VPC), customizable via LoRA fine-tuning, predictable cost at high volume.
  - **Cons:** You manage GPU scaling, quantization, and hosting (if self-hosted).

---

## 4. Attention Mechanism & Self-Attention (Q, K, V)
- **What is the Attention Mechanism?**
  - Originally introduced in sequence-to-sequence models (e.g., translation) so the model didn't have to compress an entire sentence into a single fixed vector. Instead, at each step, it assigns **attention weights** to focus on the most relevant input words.
- **What is Self-Attention?**
  - Tokens **within the same sequence** attend to **each other** to resolve context and meaning.
  - **Example:** *"The **animal** didn't cross the street because **it** was too **tired**."* → Self-Attention connects `"it"` strongly to `"animal"` (if `"tired"` changes to `"wide"`, `"it"` connects to `"street"`).
- **How Query ($Q$), Key ($K$), Value ($V$) Work (Search Analogy):**
  - Every token embedding is projected into 3 vectors:
    - **Query ($Q$):** *"What am I looking for?"* (e.g., `"it"` looking for its noun).
    - **Key ($K$):** *"What tag/identity do I advertise?"* (e.g., `"animal"` advertising *"living subject"*).
    - **Value ($V$):** *"What meaning/information do I pass forward if matched?"*
- **The 4-Step Formula:**
  $$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$
  1. **Score ($Q K^T$):** Dot product between a token's Query and every token's Key (high score = strong match).
  2. **Scale ($\div \sqrt{d_k}$):** Prevents dot products from growing too large and pushing Softmax into tiny gradients.
  3. **Softmax:** Converts scores into probabilities summing to `1.0` (e.g., `"animal": 0.85`, `"street": 0.05`).
  4. **Weighted Sum ($\times V$):** Multiplies each token's Value vector by its weight, updating `"it"`'s representation with `"animal"`'s context.
- **Multi-Head Attention:** Runs multiple Q/K/V heads in parallel—one head tracks pronouns, another tracks verb-subject links, another tracks adjectives.
- **Causal Masking (Decoder-Only LLMs like GPT/Llama):** Masks future tokens (sets them to $-\infty$ before Softmax) so token $t$ can only attend to tokens $\le t$ and cannot "peek" at future words during training.

---

## Key Interview Q&As
1. **Why did Transformers replace RNNs/LSTMs for LLMs?**
   - Transformers process all input tokens in parallel during training (via Self-Attention) instead of sequentially, allowing massive GPU scaling and capturing long-range dependencies without forgetting early context.
2. **What is the difference between a Base Model and an Instruct/Chat Model?**
   - A Base Model is only pre-trained for next-token completion; an Instruct Model has gone through SFT and Alignment (RLHF/DPO) to follow user instructions safely and conversationally.
3. **Why is LLM generation called "autoregressive"?**
   - Because each newly generated token is fed back as input to predict the next token, one step at a time.
4. **Why do we divide $QK^T$ by $\sqrt{d_k}$ in Scaled Dot-Product Attention?**
   - When vector dimension $d_k$ is large, dot products grow large in magnitude, pushing Softmax into regions with extremely small gradients (vanishing gradients). Scaling by $\sqrt{d_k}$ keeps variance stable.
5. **What is the time/memory complexity of Self-Attention with respect to sequence length $N$?**
   - $O(N^2)$ because every token computes an attention score with every other token—which is why long context windows are expensive!
