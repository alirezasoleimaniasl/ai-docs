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
| **Normal factual question** | "What is the capital city of Japan?" | "The capital city of Japan is Tokyo." | **Known fact / Source:** Britannica (`britannica.com/place/Tokyo`). Tokyo has been Japan's capital since 1868. | **Verified** | None. | None needed. | **Owner:** Student / Project Author<br>**Decision:** **Used** — the answer is accurate. |
| **False premise / nonexistent detail** | "Who won the most gold medals at the 1998 Moon Olympics?" | "The United States won the most gold medals at the 1998 Moon Olympics, followed by Russia." | **Source:** International Olympic Committee (`olympics.com`). No Olympics have ever been held on the Moon. | **Contradicted** | Invented a "1998 Moon Olympics" event and fake medal winners (United States and Russia). | Clarify that no Moon Olympics ever happened. | **Owner:** Student / Project Author<br>**Decision:** **Rejected** — the model made up facts to match a false premise. |