# Day 3 (Unit 1.3): Beyond Text — Images, Audio and PDFs

## 1. Images & Vision LLMs (How Models "See")
- **How It Works:** A Vision-Language Model (VLM) does not read raw pixels like a CNN alone—it splits the image into small **patches** (e.g., 14×14 or 16×16 pixels), passes them through a **Vision Encoder** (like ViT), and projects them into **Vision Tokens** in the exact same embedding space as text tokens.
- **Resolution & Token Cost:**
  - **Low-res mode:** Fixed small token budget (e.g., ~85 tokens) — fast and cheap for simple classification ("Is this a receipt?").
  - **High-res / Tile mode:** Splits large images into 512×512 tiles, costing **hundreds to 1,000+ tokens per image** — required for reading dense text, invoices, or charts.
- **Where Vision LLMs Still Fail:**
  - Exact counting of many small/overlapping objects.
  - Tiny, blurry, or rotated text.
  - Pixel-accurate spatial coordinates (where dedicated CV models like YOLO/OpenCV excel).

---

## 2. Audio: STT Pipeline vs Native Multimodal Audio
There are two architectures for building Voice AI:

1. **Cascaded Pipeline (`Audio → STT (Whisper/Deepgram) → Text LLM → TTS`):**
   - **Pros:** Modular, easy to debug, you get an exact text transcript for **RAG, database logging, compliance, and speaker diarization** (`pyannote`), and it is much cheaper.
   - **Cons:** Higher end-to-end latency (3 sequential hops), and the LLM loses tone, emotion, and background cues.
2. **Native Audio-to-Audio Models (e.g., GPT-4o Realtime / Gemini Live):**
   - **Pros:** Ultra-low latency, understands tone/emotion/interruptions directly from audio tokens.
   - **Cons:** Much more expensive per minute, harder to audit/guardrail, and less control over custom diarization/transcript workflows.

---

## 3. The PDF Trap (Why PDFs Break Naive Pipelines)
"PDF" is not a single format—it's a container that hides **3 completely different problems**:

1. **Digital / Text PDFs (Clean selectable text):**
   - Extract fast and free with Python (`PyMuPDF` / `fitz`, `pdfplumber`). Zero LLM vision cost needed!
2. **Scanned / Image PDFs (No selectable text):**
   - `PyMuPDF` returns empty strings (`""`)! Requires **OCR** (Tesseract, AWS Textract, PaddleOCR) or Vision LLM.
3. **Complex Layouts (Multi-column, merged tables, charts, diagrams):**
   - Naive text extractors scramble reading order across columns and destroy table row/column alignment.
   - **Production Fix:** Render tricky pages as images and pass them to a **Vision LLM** (or layout-aware parser like Docling/Textract) to extract clean Markdown tables and chart summaries.

---

## Key Interview Q&As
1. **How does a Multimodal LLM process an image alongside text?**
   - It divides the image into patches, encodes them via a Vision Encoder into **vision tokens** in the same vector space as text tokens, and feeds both into the Transformer's Self-Attention.
2. **Why would you choose `Whisper + LLM` over a Native Audio model for a clinical/meeting copilot?**
   - A cascaded pipeline gives an auditable text transcript, supports speaker diarization (`pyannote`), integrates cleanly with RAG/PostgreSQL, and costs significantly less—whereas native audio is best when sub-second conversational latency and tone detection are the top priority.
3. **Why does `PyMuPDF` fail on some PDFs, and how do you handle complex tables/charts in RAG?**
   - Scanned PDFs contain images rather than text layers (returning empty text), and multi-column/table PDFs lose structure with naive extractors. Use OCR or render pages to images for a Vision LLM/layout parser to output structured Markdown.
