# 💡 Recommendation Engine — Association Rules
### ML · Recommendation Systems | Market Basket Analysis & Product Bundling

> Market basket analysis using Apriori and association rules. Achieves **25% lift** over random baseline recommendations. Applied to e-commerce product bundling and cross-sell strategy.

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![Apriori](https://img.shields.io/badge/Algorithm-Apriori%20%7C%20Association%20Rules-teal?style=flat-square)
![Lift](https://img.shields.io/badge/Lift-25%25%20over%20Baseline-gold?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-E--Commerce%20%7C%20Retail-purple?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)

> 🔒 **Private Repo · README only.** Source code not publicly accessible.

---

## 📌 Overview

Understanding what customers buy together is the foundation of effective product recommendation, bundling, and cross-sell strategy. This project applies **Apriori algorithm and association rule mining** to transaction data to discover frequent itemsets and co-purchase patterns. The resulting recommendation engine achieves a **25% lift over random baseline** recommendations and was applied to e-commerce product bundling and cross-sell optimisation.

---

## 🎯 Objective

Mine transactional purchase data to discover meaningful product associations — enabling data-driven product bundling, personalised cross-sell recommendations, and optimised shelf/page placement decisions.

---

## 🧱 Technical Approach

| Component | Detail |
|---|---|
| **Dataset** | E-commerce / retail transaction records |
| **Algorithm** | Apriori for frequent itemset mining |
| **Rule Generation** | Association rules with Support, Confidence, and Lift metrics |
| **Key Metric** | Lift — measures recommendation quality vs random baseline |
| **Application** | Product bundling, cross-sell recommendations, page placement |
| **Result** | **25% lift** over random baseline recommendations |

---

## 🔬 Methodology

1. **Transaction Data Preparation** — converted raw order records into binary transaction matrix (one-hot encoded basket format); handled multi-quantity items and returns
2. **Frequent Itemset Mining (Apriori)** — applied Apriori algorithm with minimum support threshold to identify product combinations that appear together frequently across transactions
3. **Association Rule Generation** — derived rules from frequent itemsets; each rule evaluated on:
   - **Support** — how often the itemset appears in all transactions
   - **Confidence** — how often the rule is correct given the antecedent
   - **Lift** — how much better the rule performs vs random co-occurrence (lift > 1 = genuine association)
4. **Rule Filtering** — pruned low-lift and low-confidence rules; retained high-lift, high-confidence rules for recommendation use
5. **Recommendation Application** — rules deployed for: *"customers who bought X also bought Y"* cross-sell prompts, product bundle creation, and category page optimisation
6. **Evaluation** — lift of **25%** over random baseline measured on held-out transaction data

---

## 📊 Results

| Metric | Score |
|---|---|
| Lift over Random Baseline | **25%** |
| Task | Market basket analysis, product co-purchase discovery |
| Algorithm | Apriori + association rule mining |
| Application | E-commerce cross-sell and product bundling |

---

## 📦 Example Rules Discovered

| If customer buys... | They also buy... | Lift |
|---|---|---|
| Smartphone | Screen protector + case | High |
| Running shoes | Sports socks + water bottle | High |
| Coffee machine | Ground coffee + descaler | High |

*(Illustrative examples based on typical market basket patterns)*

---

## 🔑 Key Takeaways

- Apriori efficiently mines frequent itemsets even in large sparse transaction matrices
- Lift is the critical evaluation metric — support and confidence alone can produce misleading rules
- Association rules provide interpretable, business-actionable insights unlike black-box collaborative filtering
- 25% lift over baseline demonstrates meaningful improvement in recommendation relevance
- Results directly applicable to homepage carousels, checkout cross-sell, and product bundle pricing

---

## 🛠️ Tech Stack

`Python` `mlxtend` `Pandas` `NumPy` `Matplotlib` `Seaborn`

---

## 👩‍💻 Author

**Arpita Paul** · Senior Data Scientist · *From Seismology to GenAI 🚀*

[![GitHub](https://img.shields.io/badge/GitHub-ArpitaAI--collab-black?style=flat-square&logo=github)](https://github.com/ArpitaAI-collab)
