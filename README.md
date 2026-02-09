# Bias Audit of an Income Prediction Model

## 📌 Project Overview

This project conducts a **bias and fairness audit** of an income prediction model trained on the **UCI Adult Income dataset**. The goal is to identify, measure, and mitigate potential biases related to sensitive attributes—particularly **gender**—and to reflect on the **ethical implications** of deploying such models in real-world contexts.

Machine learning systems trained on historical data risk reinforcing existing social inequalities. This audit applies fairness metrics and mitigation strategies to evaluate whether the model treats demographic groups equitably and to propose improvements where disparities are found.

---

## 📊 Dataset

The analysis uses the **UCI Adult Income dataset**, which contains demographic and employment-related attributes such as:

* Age
* Education
* Occupation
* Marital status
* Race
* Sex

The target variable predicts whether an individual earns **more than $50K per year**.

---

## 🔍 Key Bias Patterns Identified

The audit revealed several fairness concerns, particularly along gender lines:

* **Lower base positive prediction rates for females** compared to males (≈ 0.80 vs 0.92)
* **Disparate Impact Ratio for females ≈ 0.65**, which falls below the commonly used fairness threshold of 0.8
* **Unequal error rates**, with females experiencing higher false negative rates

These findings indicate systemic disadvantages for female individuals in the model’s predictions .

---

## 🛠 Mitigation Strategies

To address identified biases, the project explores and applies multiple mitigation approaches, including:

* Improving data representativeness for underrepresented groups
* Auditing and reviewing labels for historical bias
* Removing or transforming proxy features (e.g. ZIP codes)
* Maintaining a held-out audit set for ongoing fairness evaluation

Post-mitigation results show **measurable improvements**, though not complete elimination of bias, highlighting the complexity of fairness in real-world data .

---

## ⚖️ Ethical Considerations

An ethics review accompanies the technical audit, emphasizing that:

* Sensitive attributes can reinforce harmful stereotypes if used uncritically
* Historical and structural inequalities are embedded in real-world datasets
* Fairness must be considered from both **statistical** and **social** perspectives

The project stresses transparency, accountability, and harm reduction when deploying predictive models in high-impact domains such as hiring, lending, or housing 

## 📚 References

The audit is informed by recent research on fairness and bias in artificial intelligence, including academic surveys, policy guidance, and ethical frameworks .

---

## 🚀 Key Takeaways

* Bias can persist even in well-performing models
* Auditing is a necessary but ongoing process
* Technical fixes must be paired with ethical and governance considerations

This project demonstrates the importance of **responsible AI development** and continuous monitoring to reduce harm and promote equitable outcomes.
