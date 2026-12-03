# Days 20–21 (Unit 3.2): Prompting Patterns (Easy Study Guide)

**Ek Hi Example Sab Patterns Par:**
> **Customer:** *"My order #ORD-123 arrived 10 days ago. The box is unopened. Can I get a refund?"*  
> **Policy:** Standard refund = **7 days**. Unopened box + **VIP customer** = **14 days**.

---

## 1. Zero-Shot (0 Examples)
- Seedha policy aur sawaal bhej kar poochho: `"Reply Eligible or Not Eligible."`
- **Result:** Model jaldi mein `"Not Eligible"` bol sakta hai (`10 > 7`) aur *unopened + VIP* rule miss kar deta hai.

---

## 2. Few-Shot (2–3 Examples Pehle Dena)
- Prompt mein pehle 2 solved `(Case → Decision)` examples dikhao — model aapke exact format aur edge-case rules ko pakad leta hai.

---

## 3. Chain-of-Thought (CoT — *"Think Step by Step"*)
- Model se kaho: *"Think step by step before answering."*
- Model intermediate tokens likhta hai: *"1. 10 days > 7-day limit. 2. Box unopened hai, agar VIP ho to 14-day limit lagegi. 3. VIP status missing hai."*
- **Science:** Ye intermediate tokens model ko **"scratchpad / working memory"** dete hain — jisse logic accuracy bohot badh jati hai! *(Simple classification ya voice chat mein avoid karein).*

---

## 4. Self-Consistency (Majority Voting)
- Wahi CoT prompt `temperature=0.7` par **3 baar** run karo (`Run 1: Need VIP`, `Run 2: Not Eligible`, `Run 3: Need VIP`) → **Majority Vote (2 vs 1)** = `"Need VIP"`.
- **Trade-off:** Accuracy badhti hai, lekin **API cost 3x–5x badh jati hai**!

---

## 5. ReAct (`Thought → Action → Observation`)
Model ko tool `check_vip("ORD-123")` dein:
1. **Thought:** *"Box unopened hai, mujhe VIP status check karna chahiye."*
2. **Action:** `check_vip("ORD-123")`
3. **Observation:** Tool ne diya `{"is_vip": true}`
4. **Final Answer:** *"Eligible! VIP + unopened box = 14-day refund window."*

---

## Quick Interview Q&A
1. **CoT accuracy kyun badhata hai?** Intermediate tokens model ko scratchpad memory dete hain.
2. **Self-Consistency ka trade-off?** $N\times$ token cost.
3. **ReAct aur Few-Shot mein farq?** Few-Shot examples se format sikhata hai; ReAct `Thought → Action → Observation` loop se live tools chalata hai.
