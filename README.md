This repository contains the practical assignments for the **Engineering Statistics and Probability** course at the Department of Computer Engineering, Sharif University of Technology (Fall 2024). All problems have been implemented and analyzed using the **R programming language** and relevant libraries.

👨‍💻 **Author:** Mohammadreza Monemian
🔢 **Student ID:** 402106604

---

## 🚀 Assignments Overview

This project consists of 10 practical problems, each exploring and implementing a key concept in statistics and probability.

---

### 📈 Q1: Normal Distribution Analysis

In this exercise, 10,000 samples are generated from a normal distribution to study its statistical properties. The data's histogram is plotted alongside the theoretical **Probability Density Function (PDF)**, and metrics such as mean, variance, **skewness**, and **kurtosis** are calculated to analyze the samples' compliance with the true distribution.

### 🧠 Q2: Bayesian Inference

This problem demonstrates the application of Bayesian inference. Assuming a **Beta prior distribution** and a **Binomial likelihood**, the **posterior distribution** of the probability parameter is calculated and plotted. Finally, the mean and a 95% confidence interval are estimated by sampling from the posterior.

### 🖼️ Q3: Image Segmentation with Gaussian Mixture Models (GMM)

This exercise uses **Gaussian Mixture Models (GMM)** for clustering and image segmentation. The `volcano` dataset in R is segmented into three distinct regions using a GMM, and the final image displays each segment in a different color.

### 警 Q4: Bayesian Analysis of System Alerts

A Bayesian analysis is performed on a simulated dataset for **fault detection**. Concepts such as the prior probability of a fault, **True Positive Rate (TPR)**, and **False Positive Rate (FPR)** are calculated. **Bayes' theorem** is then used to analyze the posterior probability of a fault occurring.

### 🧑‍🏫 Q5: Analyzing Teaching Method Efficacy with a t-test

This exercise uses an **independent t-test** to compare the mean scores of two groups (online vs. in-person classes). After descriptive analysis and visualization, the significance of the difference in means is assessed, and **Cohen's d** effect size is calculated to measure the magnitude of this difference.

### 🚶‍♂️ Q6: 2D Random Walk Simulation

This problem involves simulating a **random walk** in a 2D space. The movement path is simulated for various numbers of steps (up to 10,000) and plotted to display movement patterns at different scales.

### 🌡️ Q7: Simulating Temperature Changes with a Seasonal Trend

Daily temperature changes are simulated using a random walk model combined with a **sinusoidal seasonal trend**. Statistical analyses, such as mean, variance, first passage time across a temperature threshold, and the probability of system alert activation, are calculated for 1000 independent paths.

### 🔄 Q8: Probability of Returning to Origin

In this problem, the probability of returning to the starting point after 8 steps in a 2D random walk is calculated using two methods: **theoretically** (using combinatorial formulas) and via **simulation** (with 10,000 iterations). The results from both methods are compared
