# Day 6 (Unit 1.6): Choosing a Model (Roman Urdu + Interview Prep)

---

## 1. The Iron Triangle: Quality vs Speed vs Cost
Production mein koi ek "best" model nahi hota — har choice **3 cheezon** ka balance hoti hai:
1. **Quality:** Complex reasoning aur accuracy.
2. **Speed (Latency):** Real-time UX (voice copilot, live chat).
3. **Cost:** Per 1M input/output tokens ka bill.

**Rule:** Har chote kaam (e.g., classification ya simple JSON extraction) ke liye sabse bada frontier model use karna **10x–30x paisa aur time waste** karta hai.

---

## 2. Frontier / Reasoning Models vs Small / Fast Models
- **Frontier & Reasoning Models (GPT-4o, Claude Sonnet, o3-mini, DeepSeek-R1):**
  - **Best for:** Complex coding, multi-step agent planning, deep analysis.
  - **Nuqsan:** Mehenga aur slow (especially reasoning models jo pehle hidden "thinking" tokens banate hain).
- **Small & Fast Models (Llama-8B, GPT-4o-mini, Haiku, Groq):**
  - **Best for:** Classification, routing, simple extraction, short summaries.
  - **Fayda:** **10x–30x sasta** aur sub-second speed!

---

## 3. Model Routing & Cascading (Senior Pattern)
1. **Model Router:** Pehle ek fast/cheap classifier query check karta hai:
   - 80% simple queries → **Small/Fast model** par bhejo.
   - 20% hard queries → **Frontier model** par bhejo.
   - **Result:** Quality same rehti hai aur **cost 60%–80% kam** ho jati hai!
2. **Model Cascading:** Pehle cheap model se try karo; agar confidence low ho ya validation fail ho tabhi frontier model call karo.

---

## 4. Interview Decision Checklist
1. **Pehle Frontier Model + Evals se Baseline banao** (taake pata chale max quality kya hai).
2. **Phir Small Model ko usi Eval par test karo** — agar 95%+ match kare to downgrade karke cost bachao.
3. **Privacy Check:** Strict healthcare/banking data → Open-Weight (`vLLM` in VPC) ya ZDR API.
4. **Real-Time Voice/Chat mein Reasoning Models (`o3`/`R1`) avoid karo** — thinking tokens TTFT slow kar dete hain.

---

## Interview Prep Q&A (Quick Revision)
1. **Production mein model kaise select karte hain?**
   - Frontier model + eval suite se baseline set karte hain, phir small models benchmark karke **Model Routing** (simple → small, complex → frontier) lagate hain.
2. **Reasoning models (`o3`/`R1`) real-time voice app mein kyun avoid karte hain?**
   - Kyunke wo pehle hidden thinking tokens generate karte hain, jisse TTFT aur output token cost bohot badh jati hai.
