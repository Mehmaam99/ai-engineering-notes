# Day 3 (Unit 1.3): Beyond Text — Images, Audio & PDFs (Roman Urdu + Interview Prep)

---

## 1. Images & Vision LLMs (Model Image Kaise "Dekhta" Hai?)
- **Under the Hood:** Vision LLM image ko chote **patches** (e.g. 14×14 pixels) mein todta hai → **Vision Encoder** unhein **Vision Tokens** mein convert karta hai → ye tokens bilkul text tokens ki tarah Transformer mein jate hain.
- **Resolution = Token Cost:**
  - **Low-res mode:** Kam tokens (~85 tokens) — sasta aur fast (sirf *"ye invoice hai ya selfie?"* check karne ke liye).
  - **High-res mode:** Image ko tiles mein todta hai (**500–1,000+ tokens/image**) — dense text, charts, ya receipts padhne ke liye zaroori.
- **Vision LLMs Kahan Fail Hote Hain:**
  - Bohot saari choti cheezein exact count karna, blurry/rotated text, aur exact pixel coordinates (jahan YOLO/OpenCV best rehte hain).

---

## 2. Audio: Cascaded Pipeline vs Native Audio Model
Voice AI banane ke **2 tareeqe** hain:

1. **Cascaded Pipeline (`Audio → Whisper/Deepgram STT → Text LLM → TTS`):**
   - **Fayde:** Aapko clean **text transcript** milta hai (RAG, DB save, compliance, aur `pyannote` speaker diarization ke liye zaroori), debug karna easy hai, aur bohot sasta padta hai.
   - **Nuqsan:** 3 steps ki wajah se latency thodi zyada hoti hai, aur LLM user ka tone/emotion nahi sun sakta.
2. **Native Audio-to-Audio (GPT-4o Realtime / Gemini Live):**
   - **Fayde:** Ultra-low latency, tone/emotion aur interruptions directly samajhta hai.
   - **Nuqsan:** Mehenga, aur custom diarization/audit trail par kam control.

---

## 3. The PDF Trap (PDFs RAG Pipeline Kyun Tod Deti Hain?)
Har PDF ek jaisi nahi hoti — PDF ke andar **3 alag cases** hote hain:

1. **Digital Text PDF:** Text selectable hai → `PyMuPDF` / `pdfplumber` se free aur millisecond mein extract ho jata hai.
2. **Scanned / Image PDF:** Text layer hai hi nahi → `PyMuPDF` empty string (`""`) dega! Iske liye **OCR** (Textract/Tesseract) ya **Vision LLM** chahiye.
3. **Complex Layout (2-Column, Tables, Charts):** Naive text extractor left aur right column ka text mix kar deta hai aur tables toot jate hain.
   - **Production Fix:** Complex pages ko **image mein convert** karke **Vision LLM** (ya Docling/Textract) ko dein taake clean **Markdown tables** aur chart summaries milein.

---

## Interview Prep Q&A (Quick Revision)
1. **Multimodal LLM image aur text ko ek sath kaise samajhta hai?**
   - Image ko patches mein tod kar Vision Encoder ke zariye **vision tokens** banata hai (same vector space as text tokens), phir dono Transformer ke Self-Attention mein jate hain.
2. **Clinical/Meeting Copilot ke liye `Whisper + LLM` vs Native Audio — kya choose karoge?**
   - `Whisper + pyannote + LLM` — kyunke hamein exact transcript, speaker labels, RAG integration, aur auditability chahiye hoti hai aur cost kam rehti hai.
3. **Agar RAG mein `PyMuPDF` kisi PDF se empty text de ya tables kharab kare to kya karoge?**
   - Empty text matlab **scanned PDF** → OCR ya Vision LLM use karenge. Complex tables/charts ke liye page ko image render karke Vision LLM se Markdown table extract karwayenge.
