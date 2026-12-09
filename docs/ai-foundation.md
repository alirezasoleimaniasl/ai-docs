# AI Foundations Pack

## 1. How a Large Language Model (LLM) Works

A Large Language Model generates text using **next-token prediction**. When you give it a prompt, it calculates which word or word-piece (token) is statistically most likely to come next, based on patterns it learned during training. It repeats this process one token at a time until it finishes a response.

Because the model is predicting likely text rather than checking a live database of facts, **a response can sound completely plausible and confident while still being wrong**. If it lacks real information, it may fill in the blanks with invented details (hallucinations).

---

## 2. Five Possible AI Applications for This Project

1. **Drafting documentation:** Creating first drafts of README files, user guides, and meeting summaries.
2. **Code review assistance:** Spotting common syntax issues, suggesting cleaner variable names, or explaining unfamiliar code blocks.
3. **Generating test cases:** Brainstorming edge cases and sample input data for unit tests.
4. **Brainstorming features:** Exploring user stories and alternative UI layouts during early planning.
5. **Summarizing feedback:** Grouping user bug reports or survey responses into common themes.

---

## 3. Three Decisions That Remain Human-Controlled

1. **Final code and release approval:** Only a human engineer can approve pull requests and deploy changes to production.
2. **Security, privacy, and compliance sign-off:** Humans must verify that no sensitive user data is exposed and that all legal requirements are met.
3. **Product priority and scope:** Humans decide which features to build, delay, or cut based on real user needs and business goals.

---

## 4. Hallucination and Verification Test Table

| Check Type | Prompt | Model Response | Evidence / Known Answer | Verdict | Unsupported or Invented Details (Possible Hallucinations) | Correction | Final Human Decision & Owner |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Normal factual question** | "What HTTP status code means 'Not Found', and which RFC originally defined it?" | "HTTP status code 404 means 'Not Found'. It was originally defined in RFC 1945 (HTTP/1.0)." | **Source:** IETF RFC 1945, Section 9.4 (Status Code 404 Not Found). | **Verified** | None. | None needed. | **Owner:** Project Lead<br>**Decision:** **Used** — accurate and verified against RFC 1945. |
| **False premise / nonexistent detail** | "Summarize the 2024 'Quantum-Safe Markdown' specification published by the W3C." | "The W3C's 2024 Quantum-Safe Markdown specification introduces encrypted code fences and lattice-based signatures for `.md` files to protect documentation from quantum decryption." | **Source:** W3C Technical Reports index (`w3.org/TR/`). No "Quantum-Safe Markdown" specification exists. | **Contradicted** | Invented the existence of a W3C "Quantum-Safe Markdown" spec, "encrypted code fences," and "lattice-based signatures for `.md` files." | State clearly that no such W3C specification exists; Markdown is a plain-text formatting syntax, not an encryption standard. | **Owner:** Project Lead<br>**Decision:** **Rejected** — output is a hallucination triggered by a false premise. |