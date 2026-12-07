# Days 30–35 (Module 4): Document Parsing & Chunking Strategies (Easy Study Guide)

---

## 1. Chunking Kyun Zaroori Hai? (Too Small vs Too Big)
Poori 100-page PDF ko ek sath embed nahi kar sakte — usay chote **chunks** mein todna padta hai:
- **Chunk Bohot Chota (50 tokens):** Aas-paas ka context kho jata hai (e.g., *"Iski price $50 hai"* — lekin *"Is"* kya hai? Pata nahi!).
- **Chunk Bohot Bada (3,000 tokens):** 5 alag topics ek hi chunk mein mix ho jate hain — vector blur ho jata hai aur LLM cost badhti hai.
- **Sweet Spot:** Mostly `300–800` tokens + `10–20%` overlap.

---

## 2. 4 Core Chunking Strategies (Examples Ke Sath)

1. **Fixed-Size + Overlap:**
   - Har `500` tokens par cut karo, aur **`50–100` tokens ka overlap** rakho.
   - **Overlap Kyun?** Taake agar ek zaroori sentence chunk ke end par aadha kat raha ho, to agle chunk mein wo poora safe rahe!

2. **Recursive Character Splitting (`\n\n` → `\n` → `. ` → ` `):**
   - Ye smart splitter pehle **paragraph (`\n\n`)** par todne ki koshish karta hai; agar paragraph bada ho to **line (`\n`)** par, phir **sentence (`. `)** par.
   - **Default Production Choice:** Free, fast, aur sentences beech mein nahi kat'te!

3. **Semantic Chunking:**
   - Har sentence ki embedding nikal kar dekhta hai ke **kahan topic change hua** (jahan similarity achanak gire, wahin cut karo).
   - **Trade-off:** Clean chunks bante hain, lekin ingestion slow aur mehengi hoti hai.

4. **Parent-Child (Small-to-Big) Retrieval (Most Asked in Senior Interviews!):**
   - **Masla:** Chote chunks (`150` tokens) search mein **exact match** hote hain, lekin LLM ko jawab dene ke liye thoda zyada context chahiye hota hai.
   - **Solution:** Database mein search **chote Child chunk** (`150` tokens) par karo, lekin uske sath `parent_id` save rakho — aur match milne ke baad LLM ko uska **bada Parent chunk** (`800` tokens) bhejo! *(Exact Search + Full Context dono mil jate hain!)*

---

## 3. Metadata + Contextual Header Trick
Har chunk ke sath sirf text nahi, **metadata** bhi save karein:
- `doc_id`, `page_number`, `section_title` → **Citations** dikhane ke liye.
- `user_id`, `department`, `created_at` → **Security filtering** (User A ko sirf apna data dikhe).
- **Header Trick:** Embed karne se pehle chunk ke upar `[HR Policy 2026 | Leave Rules]` chipka dein — taake chunk akela padh kar bhi model ko pata ho ke ye kis doc aur saal ki baat hai!

---

## Quick Interview Q&A
1. **Chunks mein overlap kyun rakhte hain?** Taake boundary par aane wala sentence ya fact beech mein na kate.
2. **Parent-Child chunking ka kya fayda hai?** Search ki precision small chunk se milti hai aur LLM ko poora context bade Parent chunk se milta hai.
3. **Chunk ke upar `[Doc Title | Section]` header kyun lagate hain?** Taake orphan pronouns (*"this rule"*) ka context embedding mein hi lock ho jaye.
