# Day 2 (Unit 1.2): Tokens, Context & Latency (Easy Study Guide)

---

## 1. Tokens, Not Words (Alag Models Alag Split Kyun Karte Hain?)
- LLMs letters ya words nahi padhte — wo text ko **tokens** (numbers) mein todte hain.
- **Rule of Thumb:** `1 token ≈ 4 characters` ya `0.75 English words` (yani `100 tokens ≈ 75 words`).
- **Cost Math Example:** Agar aapko `10,000` customer reviews (har ek `300 words`) summarize karne hain → `300 / 0.75 = 400 tokens/review` → **4 Million input tokens!**
- **Why JSON & Roman Urdu Cost More:** Brackets (`{`, `}`), quotes (`"`), aur Roman Urdu words chote-chote sub-tokens mein toot'te hain — isliye same baat kehne ke **2x–4x zyada tokens** lagte hain!

---

## 2. Input vs Output Tokens (Output 3x–5x Mehenga Kyun Hota Hai?)
Aap **dono** (Input + Output) ke paise dete ho, lekin **Output tokens 3x–5x zyada mehenge** hote hain. Iski wajah GPU ke 2 phases hain:
- **Prefill (Input):** Aapka poora sawaal GPU par **ek sath parallel** process hota hai → super fast & cheap.
- **Decode (Output):** Jawab **ek-ek token karke** sequential banta hai; har token ke liye GPU ko model weights aur badhta hua **KV Cache** memory se read karna padta hai → GPU zyada der busy rehta hai!

---

## 3. Latency You Can Feel (Long Answers > Long Questions)
- **TTFT (Time to First Token):** Send dabane ke baad **output ka pehla word** screen par aane tak ka wait (e.g., `0.4s`).
- **TPOT (Time Per Output Token):** Pehle word ke baad har agle word ke aane ki speed.
- **Golden Rule:** **5,000-token question + 50-token reply fast hai; 50-token question + 5,000-token reply bohot slow hai** (kyunke 5,000 sequential decode steps chalenge!).
- **Streaming:** Total time kam nahi karti, lekin **TTFT** kam karke app ko instant feel deti hai.

---

## 4. Context Window ≠ Knowledge or Memory
Ek hi Context Limit mein ye sab aata hai: `System Prompt + History + RAG Docs + Examples + Tool Results + Model ka Apna Output`.
- **Context Window = Temporary RAM:** Request khatam → model sab bhool gaya!
- **Training Weights = Fixed Knowledge:** Cutoff date par freeze.
- **Long-Term Memory = Aapki Engineering:** PostgreSQL + `pgvector` / RAG se aap khud build karte ho.

---

## 5. Bigger Windows Aren't Better Windows
128k/1M window mein poora database dump karne ke 3 nuqsan:
1. Har turn par **cost** badhti hai.
2. **TTFT** slow hota hai (`O(N^2)` attention).
3. **Lost in the Middle:** Model shuru aur aakhir par focus karta hai, beech ki details miss kar deta hai!

---

## Quick Interview Q&A
1. **Output tokens 3x–5x mehenge kyun hote hain?** Input parallel **Prefill** hai; output sequential **Decode** hai jo GPU memory ko zyada der hold karta hai.
2. **Streaming se total generation time kam hota hai?** Nahi, total time same rehta hai — sirf **TTFT** kam ho kar app instant lagti hai.
3. **1M context window ke baad bhi RAG kyun chahiye?** Cost control, fast TTFT, Lost in the Middle se bachav, aur permissions/permanent storage ke liye.
