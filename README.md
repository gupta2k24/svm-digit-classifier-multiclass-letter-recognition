# SVM Digit multiclass Classifier
This is a project for the EAI course. It uses a Support Vector Machine (SVM) to perform multiclass classification on the Optical Recognition of Handwritten Digits dataset from the UCI library.

# Key Features
* Performs a random search over 100 iterations to find the best SVM parameters (`nu` and `kernel`).
* Repeats the experiment 10 times on different 70/30 data splits to ensure stable results.
* Generates a results table and a convergence graph for the best-performing sample.

# Note on SVM Parameters
The assignment required tuning for Kernel, Nu, and Epsilon.
* This implementation correctly tunes for **Kernel** and **Nu**.
* The **Epsilon** parameter was not tuned, as it is a parameter for Support Vector Regression (SVR) models, not the `NuSVC` classification model used here.
