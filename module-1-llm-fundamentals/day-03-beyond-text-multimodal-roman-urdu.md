# Day 3 (Unit 1.3): Beyond Text — Images, Audio & PDFs (Easy Study Guide)

---

## 1. Images & Vision LLMs (Receipt Photo Example)
Socho aap ek **`1024 × 1024` restaurant receipt** ki photo upload karte ho:
- **Patches → Vision Tokens:** Vision LLM photo ko chote square puzzle pieces (**patches**) mein todta hai → **Vision Encoder** har piece ko ek number vector (**Vision Token**) banata hai → text tokens ke sath Transformer mein bhej deta hai.
- **Low-Res vs High-Res:**
  - **Low-Res (~85 tokens):** Blurry thumbnail — *"Kya ye receipt hai?"* = **"Yes"** (fast & cheap), lekin `$14.50` vs `$14.80` nahi padh payega.
  - **High-Res (~765+ tokens):** Photo ko `512×512` sharp tiles mein todta hai — har item aur total bill exact padh leta hai, lekin token cost zyada lagti hai!
- **Kahan Fail Hote Hain:** Warehouse shelf par **47 chote screws count** karna — wahan **YOLO / OpenCV** best hai!

---

## 2. Audio: `Whisper` Pipeline vs Native Audio Model
1. **Cascaded Pipeline (`Audio → Whisper/Deepgram STT → LLM → TTS`):**
   - **Fayde:** Clean **text transcript** milta hai (RAG, DB save, compliance, aur `pyannote` speaker diarization ke liye zaroori), debug easy hai, aur bohot sasta padta hai.
   - **Nuqsan:** 3 hops ki wajah se latency thodi zyada, aur LLM user ka tone/emotion nahi sun sakta.
2. **Native Audio-to-Audio (`GPT-4o Realtime / Gemini Live`):**
   - **Fayde:** Ultra-low latency, tone/emotion aur interruptions directly samajhta hai.
   - **Nuqsan:** Bohot mehenga aur diarization/audit par kam control.

---

## 3. The PDF Trap (Har PDF Ek Jaisi Nahi Hoti!)
1. **Digital Text PDF:** Text selectable hai → `PyMuPDF` / `pdfplumber` se free aur fast extract hota hai.
2. **Scanned / Image PDF:** Text layer hai hi nahi → `PyMuPDF` empty `""` dega! Iske liye **OCR** ya **Vision LLM** chahiye.
3. **Complex Layout (2-Column, Tables, Charts):** Naive extractors columns mix kar dete hain aur tables tod dete hain → page ko **image mein convert** karke **Vision LLM** se clean **Markdown tables** nikalo!

---

## Quick Interview Q&A
1. **Low-Res vs High-Res Vision mode kab use karein?** Classification ke liye Low-Res (~85 tokens); receipts/charts padhne ke liye High-Res (~765+ tokens); exact object counting ke liye **YOLO**.
2. **Clinical/Meeting Copilot mein `Whisper + pyannote` vs Native Audio?** `Whisper + pyannote` — kyunke speaker diarization, auditable transcript, RAG, aur kam cost chahiye.
3. **PDF tables aur scanned pages RAG mein kaise handle karte hain?** Scanned = OCR/Vision LLM; complex tables = page image → Vision LLM → Markdown table.
