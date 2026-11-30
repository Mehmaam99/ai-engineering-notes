# Day 2 (Unit 1.2): Tokens, Context & Latency (Roman Urdu + Interview Prep)

---

## 1. Tokens, Not Words
- LLMs words nahi, **tokens** padhte aur charge karte hain (`1 token ≈ 4 chars` ya `0.75 English words`).
- Alag models (GPT, Claude, Llama) ke tokenizers alag hote hain — isliye **ek hi sentence** alag models mein alag number of tokens bana sakta hai.

---

## 2. Why Some Text Costs More
- **Plain English** sabse sasta aur efficient hai kyunke tokenizers zyada tar English par trained hote hain.
- **Roman Urdu / Hindi / Mixed Language** aur **Code/JSON/Numbers** chote-chote tukdon mein toot'te hain — isliye same baat kehne ke **2x–4x zyada tokens** lagte hain (cost aur latency dono badhte hain).

---

## 3. Input vs Output Tokens (Output Mehenga Kyun Hota Hai?)
Aap **dono** (Input + Output) ke paise dete ho, aur **Output tokens aksar 3x se 5x zyada mehenge** hote hain.

- **Asal Wajah (Prefill vs Decode):**
  1. **Prefill (Input):** Poora input prompt GPU par **ek sath parallel** process hota hai — bohot fast!
  2. **Decode (Output):** Output **ek-ek token karke** sequential banta hai. Har naye token ke liye GPU ko model weights aur badhta hua **KV Cache** memory se read karna padta hai — GPU zyada der busy rehta hai.

---

## 4. Latency You Can Feel (Long Answers > Long Questions)
- **TTFT (Time to First Token):** Send dabane ke baad pehla word aane tak ka wait (Prefill + network).
- **TPOT (Time Per Output Token):** Har agla word banne ki speed (Decode).
- **Golden Rule:** **Lamba jawab (long output) lambe sawaal (long input) se bohot zyada slow hota hai.**
  - 5,000 tokens input + 50 tokens output = **Fast** (parallel prefill).
  - 50 tokens input + 2,000 tokens output = **Slow** (2,000 sequential decode steps).
- **Streaming:** Total time kam nahi karti, lekin **TTFT** kam karke app ko instant feel deti hai.

---

## 5. What Fills the Context Window
Ek hi context limit mein ye **sab 6 cheezein** aati hain:
1. System Instructions
2. Chat History
3. RAG Documents
4. Few-shot Examples
5. Tool Definitions & Results
6. **Model ka apna Output**

---

## 6. Context ≠ Knowledge or Memory
- **Context Window = Temporary RAM:** Request khatam hote hi model sab bhool jata hai.
- **Training Weights = Fixed Knowledge:** Cutoff date par freeze hota hai; prompt se model permanent seekhta nahi.
- **Long-Term Memory = Aapko Khud Banani Padti Hai:** PostgreSQL, `pgvector`, aur RAG se.

---

## 7. Bigger Windows Aren't Better Windows
128k/1M window hone ke baad bhi sab kuch prompt mein dump nahi karna chahiye:
1. Har turn par **cost** badhti hai.
2. **TTFT** slow hota hai aur attention $O(N^2)$ costly hoti hai.
3. **Lost in the Middle:** Model start aur end par focus karta hai, beech ki details miss kar deta hai.

---

## Interview Prep Q&A (Quick Revision)
1. **Output tokens input se 3x–5x mehenge kyun hote hain?**
   - Input parallel **Prefill** hota hai; output sequential **Decode** hota hai jo memory-bandwidth bound hai aur GPU ko zyada der hold karta hai.
2. **Kaunsa slow hoga: 4,000-token prompt + 20-token reply, ya 20-token prompt + 4,000-token reply?**
   - 4,000-token reply bohot slow hoga kyunke 4,000 sequential decode steps lagenge.
3. **1M context window ke baad bhi RAG kyun zaroori hai?**
   - Cost control, low TTFT, *Lost in the Middle* se bachne, aur permissions/fresh data handle karne ke liye.
