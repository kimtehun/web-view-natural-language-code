# 🌐 Web-View Natural Language Code
> **"Even tens of thousands of lines of code should read like a well-structured academic paper, be navigable like a website, and remain easy for anyone to modify."**

* **Original Proposer:** Taehun Kim (김태훈)
* **First Published:** December 27, 2026
* **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

---

## 1. Motivation (Why?)
Current programming languages and Integrated Development Environments (IDEs) are optimized for machine execution efficiency, rather than **intuitive human comprehension**.
* **Limits of Readability:** Once a codebase grows to tens of thousands of lines, even experienced developers struggle to grasp the overall architecture at a glance, while non-developers are completely locked out.
* **Fear of Maintenance (CRUD):** Because code is laid out as a linear, one-dimensional wall of text, it is difficult to trace dependencies when Creating, Reading, Updating, or Deleting (CRUD) features, frequently leading to unintended bugs.

This proposal introduces a **new code-view paradigm that combines natural language prose (structured like a research paper) with the User Experience (UX) of a web homepage**, moving away from symbol-heavy 1D text files.

---

## 2. Core Concepts

### ① Web Homepage-Style Code View (2D Navigation)
Just as visitors to a website can understand the entire menu structure within seconds on the home screen and click links to dive deeper, the entire codebase is organized into a **2D web space connected by hierarchy and hyperlinks**.
* **Home Page (Main Dashboard):** Serves as the system overview. Even tens of thousands of lines of code are summarized into a clean, intuitive menu on the initial screen.
* **Breadcrumb Navigation:** Displays the exact current context at the top (e.g., `Home > Inventory & Pricing > Apple Box Management`) so readers never lose track of where they are editing.

### ② Unification of Natural Language and Code
Complex syntax symbols (`{}`, `()`, `;`) are eliminated in favor of plain, top-to-bottom sentences that read naturally like everyday language.
* **Term & Data Definitions (Noun Blocks):** Similar to the terminology section of an academic paper, data structures are declared in clear, itemized lists.
* **Action Descriptions (Hyperlinked Prose):** Execution flows are written as straightforward sentences, where specific sub-routines act like clickable hyperlinks leading to detailed pages.

### ③ Page-Level Independent CRUD & Intuitive Error Tracking
* **Safe Addition, Modification, and Deletion:** Just as editing or deleting a single board page on a website does not break other menus, logic is isolated into independent page modules.
* **Context-Aware Error Messages:** Instead of cryptic stack traces, errors point out logical contradictions in plain language—for example: *"In Chapter 3, Section 2, an attempt was made to update the price of Apple #3 in [Apple Box], but it could not be found because it was already removed in Chapter 2, Section 1."*

---

## 3. Conceptual Example

Below is an example of how traditional data processing logic is represented in the **Web-View Natural Language Code** paradigm.

### [Main Screen: Home > Inventory & Checkout System]
**Overall Execution Flow**
1. Proceed with `[Prepare Apple Box]`.
2. Execute `[Remove Damaged Items & Adjust Prices]`.
3. Conclude with `[Print Final Receipt]`.
*(Note: Each bracketed item functions as a hyperlink that navigates directly to its corresponding detail page when clicked.)*

### [Detail Page 1: Home > Inventory & Checkout System > Prepare Apple Box]
[Apple Box] contains the following items:
  - Apple #1: Price 300 KRW, Condition Good
  - Apple #2: Price 300 KRW, Condition Good
  - Apple #3: Price 400 KRW, Condition Bruised
  
### [Detail Page 2: Home > Inventory & Checkout System > Remove Damaged Items & Adjust Prices]
1. Remove any item from [Apple Box] where Condition is 'Bruised'.
2. Change the price of Apple #1 in [Apple Box] to 500 KRW.
3. Group the remaining items and define them as [Valid Apple List].


## 4. Expected Impact & Use Cases

- Seamless Collaboration Between Non-Developers and Engineers: The code itself serves as both the product specification and the manual, enabling planners, designers, and everyday users to directly read and modify logic.
- Synergy with the AI Era: By using Structured Natural Language with strict rules as an intermediate representation, both humans and AI can design, verify, and maintain complex systems without ambiguity.

## 5. Open Proposal & License

This document serves as the initial Request for Comments (RFC) for the Web-View Natural Language Code paradigm.
We welcome developers, product designers, and researchers worldwide to build prototypes (editors, languages, IDE plugins) and expand upon this concept.

📜 Attribution License (CC BY 4.0)

The concepts and contents of this document are licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0). You are free to share, copy, redistribute, adapt, and build upon this material for any purpose, even commercially.
Under the following terms, you must give appropriate credit to the original proposer:
"This project/concept is based on the 'Web-View Natural Language Code' paradigm originally proposed by Taehun Kim (김태훈)."
