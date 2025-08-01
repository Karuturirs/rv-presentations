---
title: 'Unlocking Knowledge From Visual Data'
author: 'Ravi Sankar Karuturi'
---

# Unlocking Knowledge From Visual Data

A New Frontier for Retrieval-Augmented Generation (RAG)

@karuturirs - Ravi Sankar Karuturi

---
layout: center
---

# Quick Poll

How familiar are you with these concepts?

<br>

<div class="grid grid-cols-2 gap-8 text-left">
<div>
<h3 class="font-bold">Artificial Intelligence (AI)</h3>
<ul class="text-lg">
  <li><span class="opacity-50">Never heard of it</span></li>
  <li>Heard of it, not sure what it is</li>
  <li>I use AI tools (ChatGPT, Gemini)</li>
  <li>I understand the basics</li>
  <li>I've built things with AI</li>
</ul>
</div>
<div>
<h3 class="font-bold">Embeddings / Vector Search</h3>
<ul class="text-lg">
  <li><span class="opacity-50">What's that?</span></li>
  <li>Heard the term</li>
  <li>I know it's related to AI search</li>
  <li>I understand the concept</li>
  <li>I've worked with them directly</li>
</ul>
</div>
</div>

---
layout: center
---

 # Game Time! 🪙🃏🎲



---

⠀⠀⢀⣀⣀⣠⣤⣤⣤⣶⣶⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⣀⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⣼⡿⢿⣿⣿⣿⣿⣿⣿⣯⣿⣿⡏⣀⣤⣤⣶⣶⣶⣶⣾⣿⣿⣤⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠙⣿⣷⣿⣄⢈⣀⣠⣼⣯⣹⣋⣹⣿⣿⣯⣥⣾⣟⣹⣿⣾⣿⣏⣀⣠⣤⣤⣤⣤⣤⡀⠀⢀⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⢠⣶⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣭⣙⡟⠛⠿⠿⠿⠿⠻⠿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣴⣿⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣤⣤⣀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⣿⣿⣽⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣟⣀⣠⣤⣶⣿⣿⣿⣶⣿⣿⣿⣿⣿⣿⣿⣿⡿⢿⣿⣧⡒⠶⠦⣤⣀⠀⠀⠀⣠⣾⣿⣯⣟⣿⣧⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⢹⣞⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣟⠉⠻⢤⣀⠀⣶⣴⣦⣶⡶⡆⢠⠿⣿⢿⣿⣿⣿⣿⣷⣶⣬⣍⣛⣶⣾⣭⣻⢿⣿⠿⣿⣿⣿⣿⣿⣿⣆⡇⠀⣰⣶⡤⣤⣄⠀⠀⠀⠀
⠀⠛⣻⣿⣿⣿⡿⣿⣿⣿⣿⣿⣿⣿⣿⣷⣶⣬⣿⣿⣷⣼⣬⣿⣿⣿⣿⣿⣤⣽⣿⣿⣿⣷⣾⣿⣯⣭⣷⣿⣿⣿⠿⣿⣶⣤⣘⡙⠛⠿⣿⣿⠇⠀⣿⣿⣗⣿⣿⣆⠀⠀⠀
⠀⠀⠀⠉⠉⠁⠀⠀⠀⠀⠀⠉⠛⠺⠿⢿⣿⣿⣿⣾⣿⣿⣿⠿⢿⣿⣿⣿⣿⣿⣿⣿⡿⢿⣿⣾⣿⣿⣶⣶⣽⡻⣧⠈⢻⣯⣽⣿⣷⣶⠾⣍⣦⠸⢿⣿⣿⣿⣿⣿⡄⠀⠀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⠉⠛⠿⠿⢿⣿⣿⣿⣿⣟⣏⣛⣛⣷⣾⣿⣿⡿⣡⣶⣬⡹⣷⣽⣇⣠⣯⠉⠉⠙⠛⠷⣿⣽⣿⣦⣤⡙⠻⢿⣟⣧⡀⠀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⠉⠉⢹⣿⣇⢿⣿⣿⡇⣿⣿⣿⣿⣿⠋⠛⢲⡶⢾⣿⣿⡿⣿⣿⣿⣷⣦⡘⣿⣷⡀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠻⣿⣷⣤⣭⣾⣿⣿⣿⠟⢹⣘⣾⣿⣆⣤⣿⣗⣿⣿⣿⣿⣿⣿⣿⡿⠟⠃
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠙⠲⠾⣽⣿⡿⠟⠉⠀⠸⠿⢾⣭⣟⣻⠟⢹⣿⣿⣿⣿⠿⠛⠉⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠉⠛⠛⠛⠿⠛⠁⠀⠀⠀⠀⠀⠀⠀


---
layout: center
---

# Lets Talk About Formula 1 🏁🏎️💨
 Given data analysis pdf document containing a collection of 45 pages 

---

# The Challenge: Unstructured Data

How would you traditional answer this question?

<br>

<div class="grid grid-cols-2 gap-8 items-center">
<div>
<h3 class="font-bold text-2xl">"Which two players competed in the title fight?"</h3>
<br>
<p>A simple text search might find keywords, but it would miss the rich context, layout, and implicit information in the document's visual structure.</p>
</div>
<div class="flex justify-center">
<img src="./public/F1/title-fight.jpg" alt="F1 History Image" class="h-96">
</div>
</div>

---

# The Challenge: Visual Data

And what about data that is *purely* visual?

<br>

<div class="grid grid-cols-2 gap-8 items-center">
<div>
<h3 class="font-bold text-2xl">"who is the most successful constructor?"</h3>
<br>
<p>Extracting text from this chart is nearly impossible and would lose all meaning. The knowledge is in the visual representation itself.</p>
</div>
<div class="flex justify-center">
<img src="./public/F1/temp_image_0.jpg" alt="successful constructor" class="h-96">
</div>
</div>

---

<img src="./public/F1/temp_image_1.jpg" alt="successful constructor" >

---


<img src="./public/F1/temp_image_2.jpg" alt="successful constructor" >


---


<img src="./public/F1/temp_image_3.jpg" alt="successful constructor" >

---
layout: center
---

# As humans, How would we solve this challenge?

---
layout: center
---

# The RAG Revolution... and its Blind Spot

We all use powerful AI. Many of these systems use **Retrieval-Augmented Generation (RAG)** to pull in fresh data.

<br>

But what happens when the data isn't clean, simple text?

---

# The Problem: Most Knowledge Isn't Just Text

A vast amount of enterprise knowledge is locked away in visual formats.

<br>

<div class="grid grid-cols-2 gap-8 pt-4">

<div>
<h3 class="font-bold">Think about your documents:</h3>
<ul>
  <li class="m-2">📄 PDFs with complex layouts</li>
  <li class="m-2">📊 Presentation slides with charts</li>
  <li class="m-2">📈 Diagrams and scanned reports</li>
  <li class="m-2">🧾 Invoices and forms</li>
</ul>
</div>

<div>
<h3 class="font-bold">Traditional RAG struggles here.</h3>
<p class="m-2">Simple text extraction loses crucial context from tables, charts, and layout.</p>
<p class="m-2">How can we ask a question and get an answer from <em>this</em>?</p>
</div>

</div>


---

# Solution: Teaching AI to *See* Documents

Instead of extracting text, we treat every document page as an **image**. This allows us to build a system that can **semantically search** through visual content.

<br>

### The Core Idea: Image-based RAG

<div class="grid grid-cols-5 gap-4 items-center">
<div>

**1. Ingest & Embed**
<br>
Convert each page image into a vector that captures its meaning.

</div>
<div>

➡️

</div>
<div>

**2. Store**
<br>
Index these vectors in a high-speed Vector Database.

</div>
<div>

➡️

</div>
<div>

**3. Search & Generate**
<br>
Find relevant images for a query and let an LLM generate the answer.

</div>
</div>

---
layout: center
---

# Live Demo

Let's see it in action.

---


# System Design

<div class="mermaid-container" >
```mermaid
graph LR
    subgraph "Indexing Phase (One-time)"
        A["📄 Document Pages <br> (as Images)"] --> B{"Multi-Modal Model"};
        B --> C["Vector Embeddings"];
        C --> D[("Vector DB <br> Qdrant")];
    end

    subgraph "Query & Generation Phase (Real-time)"
        E["❓ User Query"] --> B;
        B --> F["Query Vector"];
        F -- "Similarity Search" --> D;
        D -- "Retrieves" --> G["🖼️ Relevant Image(s)"];
        G --> H{"🤖 LLM (Gemini)"};
        E --> H;
        H --> I["💬 Generated Answer"];
    end
```
</div>

---

# The "How": A Look at the Tech Stack

Here are the key libraries and tools we used for our proof-of-concept.

- **`colpali_engine`**: Our custom engine to orchestrate the process.
- **`datasets`**: To easily load our image dataset from Hugging Face.
- **`torch` & `transformers`**: For the heavy lifting of creating embeddings from images and text.
- **`qdrant-client`**: Our choice for a high-performance vector database.
- **`Model -> gemini-2.0-flash-lite`**: To run powerful Large Language Models .

<br>



---
layout: center
---

# Conclusion

By combining **image embeddings** with a **vector database**, we can perform semantic searches on visual documents and use the results to power a **Retrieval-Augmented Generation** system.

This allows us to unlock the knowledge trapped inside PDFs, slides, and other image-based formats.

<br>


---
layout: center
---

### Thank You 
# Q&A

---