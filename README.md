# Blackjack Calculator/Simulation

This project intends to use both classical machine learning models (e.g., LightGBM, MLP) and more advanced algorithms (such as reinforcement agents) to predict the next best move in a game of Blackjack. For all models, evaluation came from calculating the final average payout rate (a value of how much money was won or lost per every 100 dollars bet). The optimal rate using basic strategy is given as -0.005.

## Key Features / Highlights
* **Feature 1:** The two-layer MLP adapted and learnt the rules of Blackjack the best, obtaining an average payout metric of -0.00681, coming the closest to the theoretical limit a human could reach.
* **Feature 2:** Four reinforcement learning (RL) agents were used, with each building upon the previous. The one that obtained the best payout metric was the 2-state agent (using "Hit" and "Stand" actions only). This metric, -0.0475, was the second best value across all models.
* **Feature 3:** The classical models used either 25/28 features, including hand-only features and count features. Meanwhile, the RL agents used a Monte-Carlo based policy, took in simulated hands, and determined rewards (or the average payout metric).

## Tech Stack
* **Languages:** Python
* **Libraries & Tools:** Pandas, Numpy, Scikit-Learn, Matplotlib, Tensorflow
* **Deliverables:** Raw data, source code, and final project report

---

## Team & My Contributions

This was a collaborative project completed for **[COSC 4437 / Fall 2026]**.

### My Contributions (`@Jolieb7`)
* **Module / Component A:** Implemented, trained and tuned the SVM and LightGBM models.
* **Module / Component B:** Responsible for the implementation and training of 3 out of 4 RL agents.
* **Report & Analysis:** Wrote 3.1, 3.2, 3.4 (partial) under Proposed Methods, 4.2, 4.3, 4.5 (partial) under Experiments, 5.1, 5.2, 5.4 (partial) under Results. Additionally, wrote the Discussion (5.5) and Conclusion sections.

### Teammates
* **Teammate 1** ([@Basicprogrammer71](https://github.com/Basicprogrammer71)) — Obtained the Kaggle dataset, implemented and trained the MLP and Base 2-state agent, wrote majority of the Proposed Methods, Experimentation, and Results sections revolving around the MLP and RL models.
* **Teammate 2** ([Santiago Reyes](https://www.linkedin.com/in/santiagoreyes1/)) — Pre-processed the 20 million hands used to be used within our classical models. Built the pipeline that turned the raw simulated hands into the features and labels to train the models. The Abstract, Introduction, Background, and Dataset Overview (4.1) sections.

---

## Repository Structure
```text
├── Raw_data  
│   └── simulated_Blackjack_Hands.zip         #Data taken from Kaggle (https://www.kaggle.com/datasets/dennisho/blackjack-hands)
├── README.md  
├── Report.pdf                                #Final written report
├── Src.code
│   └── Blackjack_MLP_Final.ipynb             #MLP Model
│   └── Blackjack_RL_Models_Final.ipynb       #RL Models
│   └── Blackjack_SVM&LightGBM_Final.ipynb    #SVM & LightGBM Models 
│   └── model_inputs_2000000.npz              #Model input for the MLP
│   └── preproc_meta.pkl                      #Model input for the MLP