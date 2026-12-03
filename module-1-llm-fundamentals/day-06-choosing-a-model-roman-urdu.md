# Day 6 (Unit 1.6): Choosing a Model (Easy Study Guide)

---

## 1. The Iron Triangle: Quality vs Speed vs Cost
Production mein koi ek "best" model nahi hota — har choice **3 cheezon** ka balance hoti hai: **Quality**, **Speed (Latency)**, aur **Cost**.
- Agar aap simple spam check ya ticket sorting ke liye **GPT-4o / Claude Opus** use kar rahe ho, to aap **20x zyada paisa** aur extra latency waste kar rahe ho!

---

## 2. Frontier / Reasoning Models vs Small / Fast Models
- **Frontier & Reasoning Models (`GPT-4o`, `Claude Sonnet`, `o3-mini`, `DeepSeek-R1`):**
  - Complex coding, multi-step planning, aur deep analysis ke liye best.
  - **Voice/Chat Trap:** Real-time Voice AI mein **Reasoning models (`o3` / `DeepSeek-R1`) avoid karein** — kyunke wo bolne se pehle hundreds of **hidden thinking tokens** generate karte hain, jisse 5–8s silence (TTFT ↑) aur double bill aata hai!
- **Small & Fast Models (`Llama-8B`, `GPT-4o-mini`, `Haiku`, `Groq`):**
  - Classification, routing, aur simple JSON extraction mein **10x–30x saste** aur sub-second fast!

---

## 3. Model Routing vs Model Cascading (60%–80% Cost Savings!)
- **Model Routing:** Pehle ek fast classifier query dekhta hai — **80% simple queries** → Small/Fast model par; **20% hard queries** → Frontier model par.
- **Model Cascading:** Pehle Small model try karo; agar confidence low ho ya Pydantic check fail ho, tabhi Frontier model par escalate karo.

---

## 4. Naya Feature Banane Ka Sahi Workflow
1. Pehle **Frontier Model + Evals** se 100% quality baseline set karo.
2. Phir **Small Model** ko usi eval set par test karo — agar **90–95%+ accuracy** match kare, to small model par shift hokar cost bachao!

---

## Quick Interview Q&A
1. **Model Routing aur Cascading mein kya farq hai?** Router pehle classify karke seedha small ya frontier par bhejta hai; Cascading pehle small try karta hai aur fail hone par frontier par escalate karta hai.
2. **Real-time Voice Copilot mein `DeepSeek-R1`/`o3` kyun nahi lagate?** Hidden thinking tokens TTFT latency aur output bill dono badha dete hain.
