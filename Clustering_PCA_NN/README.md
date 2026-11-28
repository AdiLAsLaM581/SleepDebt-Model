# Sleep Debt: Clustering, PCA, and Neural Networks

**Dataset:** Bedtime Screentime & Sleep Debt (`bedtime_screentime_sleep_debt.csv`) from [Kaggle](https://www.kaggle.com/datasets/samartalwar/sleep-debt-and-screen-time-late-night-phone-habits) (8,500 rows, 18 columns).

## Summary
This project explores hidden user groups in the Sleep Debt dataset using K-means clustering, compresses the features with PCA, and compares how scaling affects clustering and neural networks. Using `K = 5` clusters, K-means separated users by bedtime habits and app choices, with one cluster showing nearly double the severe sleep debt rate of the lowest-risk groups. Finally, a compact neural network (`MLPClassifier(hidden_layer_sizes=(8,))`) matched Random Forest's top test accuracy of 97.06% while generalizing with minimal overfitting.

## Key Results
- **Chosen K:** `K = 5` (highest silhouette score: `0.1222`)
- **Best Model:** `MLPClassifier (8,)` (Scaled) and `Random Forest` — both achieved **0.9706** test accuracy, with `MLP (8,)` showing the smallest train/test gap (`0.9749` train vs `0.9706` test).

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Place `bedtime_screentime_sleep_debt.csv` in the same folder as `Week6_Clustering_PCA_NN.ipynb`.
3. Open `Week6_Clustering_PCA_NN.ipynb` in Jupyter or Google Colab and run **Kernel > Restart and Run All**.
