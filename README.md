# Legal Expert System: Malaysian Non-Muslim Family Law

An AI-powered expert system that answers family-law questions (marriage, divorce, custody, maintenance, matrimonial assets) under Malaysia's **Law Reform (Marriage and Divorce) Act 1976**. A Prolog knowledge base holds the legal rules, and an LLM (Qwen) turns the user's natural-language question into rule-based reasoning, asks follow-up questions, and explains the answer with a decision tree.

Knowledge Representation & Reasoning group project. My role was Knowledge Engineer: I built the Prolog knowledge base.

**Tech stack:** Python, Prolog (SWI-Prolog, PySwip), Streamlit, Qwen LLM (Alibaba Cloud DashScope), Graphviz

![Architecture](architecture.png)

## How It Works
- **Knowledge base (`knowledge_base.pl`):** 150+ Prolog rules covering Parts I–IX of the Act, including marriage eligibility, prohibited relationships, registration, divorce grounds, nullity, maintenance, child custody and penalties.
- **Reasoning:** the LLM may only use the Prolog rules. It matches the question to the relevant rules, asks one follow-up question at a time until all facts are confirmed, then gives the conclusion.
- **Explanation:** each answer shows the matched Prolog rules and a Graphviz decision tree of how the answer was derived.
- **Admin editor:** a password-protected panel to edit and reload the knowledge base live.

![App](app_screenshot.png)

## Run
Requires [SWI-Prolog](https://www.swi-prolog.org/) and Graphviz.
```bash
pip install -r requirements.txt
export DASHSCOPE_API_KEY=your-key
export ADMIN_PASSWORD=your-admin-password
streamlit run legal_expert.py
```

> For information only. This is not legal advice.
