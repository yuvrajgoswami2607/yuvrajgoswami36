# Creating a solved PDF for the uploaded IML_IMP_QuestionsforExam.pdf
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, PageBreak
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.lib.pagesizes import A4
from reportlab.lib.units import mm
import textwrap

output_path = "/mnt/data/IML_Solved_Answers.pdf"
doc = SimpleDocTemplate(output_path, pagesize=A4,
                        rightMargin=18*mm,leftMargin=18*mm,
                        topMargin=18*mm,bottomMargin=18*mm)
styles = getSampleStyleSheet()
styles.add(ParagraphStyle(name='Question', fontSize=11, leading=14, spaceAfter=6, spaceBefore=6))
styles.add(ParagraphStyle(name='Answer', fontSize=10, leading=13))
story = []

title = "<b>Introduction to Machine Learning (Solved Questions)</b><br/>Course: IML (Sem 5) — Solved by ChatGPT (GPT-5 Thinking mini)"
story.append(Paragraph(title, styles['Title']))
story.append(Spacer(1,6))

# Prepare answers for each unit/question quickly but clearly.
qa = [
("Unit 1.1 Define Machine Learning (ML). List types of ML.",
"""<b>Answer:</b><br/>
Machine Learning (ML) is a field of computer science that gives computers the ability to learn from data and make predictions or decisions without being explicitly programmed for each task. In other words, ML builds models from examples (data) to generalize to new, unseen cases.<br/>
Common types of ML:<br/>
* <b>Supervised Learning</b>: learning from labeled examples (e.g., classification, regression).<br/>
* <b>Unsupervised Learning</b>: finding structure in unlabeled data (e.g., clustering, dimensionality reduction).<br/>
* <b>Reinforcement Learning</b>: learning via interaction with an environment using rewards and penalties.<br/>
* <b>Semi-supervised Learning</b>: uses a small amount of labeled data with a large amount of unlabeled data.<br/>
* <b>Self-supervised and Transfer Learning</b> are also important paradigms in modern ML."""),

("Unit 1.2 Differentiate between Machine Learning and Human Learning.",
"""<b>Answer:</b><br/>
* <b>Source of learning:</b> ML learns from datasets and explicitly supplied features or raw inputs; humans learn from experience, observation, instruction, and innate priors.<br/>
* <b>Generalization:</b> Humans generalize flexibly across domains; ML models generalize based on training distribution and can fail under distribution shift.<br/>
* <b>Data efficiency:</b> Humans often learn from few examples; many ML models require large labeled datasets (though few-shot learning is improving this).<br/>
* <b>Adaptability:</b> Humans adapt continuously and use common sense; ML models are specialized and require retraining or fine-tuning to adapt to new tasks.<br/>
* <b>Interpretability:</b> Humans explain their decisions naturally; many ML models are black boxes (efforts exist for interpretability)."""),

("Unit 1.3 List and explain applications of Machine Learning.",
"""<b>Answer:</b><br/>
Examples across domains:<br/>
* <b>Computer Vision:</b> image classification, object detection, segmentation (e.g., autonomous vehicles).<br/>
* <b>Natural Language Processing:</b> translation, summarization, chatbots, sentiment analysis.<br/>
* <b>Healthcare:</b> disease diagnosis, medical imaging analysis, drug discovery.<br/>
* <b>Finance:</b> fraud detection, credit scoring, algorithmic trading.<br/>
* <b>Recommendation Systems:</b> personalized content (movies, products).<br/>
* <b>Robotics & Control:</b> RL for control policies, manipulation.<br/>
* <b>Business Analytics:</b> customer churn prediction, demand forecasting."""),

("Unit 1.4 List Tools and Technologies used in Machine Learning.",
"""<b>Answer:</b><br/>
* <b>Languages:</b> Python (dominant), R, Julia.<br/>
* <b>Libraries & Frameworks:</b> NumPy, Pandas, scikit-learn, TensorFlow, PyTorch, Keras, XGBoost, LightGBM.<br/>
* <b>Visualization:</b> Matplotlib, Seaborn, Plotly, Bokeh.<br/>
* <b>Data storage and processing:</b> SQL, NoSQL, Hadoop, Spark.<br/>
* <b>Model deployment:</b> Docker, Kubernetes, TensorFlow Serving, ONNX, FastAPI, Flask.<br/>
* <b>Experiment tracking:</b> MLflow, Weights & Biases."""),

("Unit 1.5 Provide examples for each type of ML (Supervised, Unsupervised, Reinforcement).",
"""<b>Answer:</b><br/>
* <b>Supervised:</b> Email spam detection (classification), house price prediction (regression).<br/>
* <b>Unsupervised:</b> Customer segmentation using K-Means, anomaly detection using clustering or autoencoders.<br/>
* <b>Reinforcement:</b> Training an agent to play chess or Atari using policy gradients or Q-learning; robotics navigation tasks."""),

("Unit 1.6 Write Python program to implement math functions in Numpy or Pandas.",
"""<b>Answer — example using NumPy:</b><br/>
<pre>
import numpy as np
# create array
a = np.array([1, 2, 3, 4])
# math functions
mean = np.mean(a)
std = np.std(a)
sum_ = np.sum(a)
sqrt = np.sqrt(a)
# elementwise operations
b = a**2 + 3*a - 1
print(mean, std, sum_, sqrt, b)
</pre>
Using Pandas for similar operations on series/dataframes:
<pre>
import pandas as pd
s = pd.Series([1,2,3,4])
s_mean = s.mean()
s_std = s.std()
s_sum = s.sum()
</pre>"""),

("Unit 1.7 Define Numpy/Pandas. List their key features.",
"""<b>Answer:</b><br/>
* <b>NumPy:</b> numerical computing library providing n-dimensional arrays, vectorized operations, linear algebra, random number generation. Key features: fast C-backed arrays, broadcasting, ufuncs.<br/>
* <b>Pandas:</b> data manipulation and analysis library built on NumPy. Key features: DataFrame/Series, reading/writing CSV/Excel, groupby, pivot tables, missing data handling, time-series tools."""),

("Unit 1.8 Differentiate between plt.show() and plt.savefig() in Matplotlib.",
"""<b>Answer:</b><br/>
* <b>plt.show()</b>: renders the current figure to a display/GUI (interactive window or notebook output). It is for showing plots during development or interactive sessions.<br/>
* <b>plt.savefig('file.png')</b>: writes the current figure directly to a file (PNG, PDF, SVG, etc.) without necessarily opening a window. Use when you want to store figures for reports or later viewing."""),

("Unit 1.9 Write a program to plot line/pie/bar graphs in Matplotlib.",
"""<b>Answer — example code:</b><br/>
<pre>
import matplotlib.pyplot as plt

# Line plot
x = [1,2,3,4]
y = [10,20,15,25]
plt.figure()
plt.plot(x,y, marker='o')
plt.title('Line Plot')
plt.xlabel('x'); plt.ylabel('y')
plt.savefig('line.png')
plt.close()

# Bar plot
categories = ['A','B','C']
values = [5,7,3]
plt.figure()
plt.bar(categories, values)
plt.title('Bar Plot')
plt.savefig('bar.png')
plt.close()

# Pie chart
plt.figure()
plt.pie(values, labels=categories, autopct='%1.1f%%')
plt.title('Pie Chart')
plt.savefig('pie.png')
plt.close()
</pre>"""),

# Unit 2
("Unit 2.1 Explain steps in reading a CSV file using Pandas.",
"""<b>Answer:</b><br/>
1. Import pandas: <code>import pandas as pd</code>.<br/>
2. Use <code>pd.read_csv('file.csv')</code> to load into a DataFrame.<br/>
3. Inspect using <code>df.head(), df.info(), df.describe()</code>.<br/>
4. Handle encoding, separators (sep), missing values (na_values), and parse dates with parameters to read_csv as needed."""),

("Unit 2.2 Explain handling of missing values in dataset using Pandas.",
"""<b>Answer:</b><br/>
Common methods:<br/>
* <b>Detect:</b> <code>df.isnull().sum()</code> to see missing counts.<br/>
* <b>Drop:</b> <code>df.dropna()</code> or <code>df.dropna(thresh=...)</code> to remove rows/columns.<br/>
* <b>Impute:</b> fill with mean/median/mode (<code>df.fillna(df.mean())</code>), forward/backward fill (<code>ffill/bfill</code>), or use model-based imputation (KNNImputer from sklearn).<br/>
* <b>Mark missingness:</b> add indicator columns showing where values were missing."""),

("Unit 2.3 Define Outliers and write approaches to handle them.",
"""<b>Answer:</b><br/>
* <b>Outliers</b> are observations that deviate markedly from other data points and may result from variability or errors.<br/>
Approaches to handle outliers:<br/>
* <b>Detection:</b> using IQR method (points outside [Q1 - 1.5*IQR, Q3 + 1.5*IQR]), Z-score (>3), or visual methods (boxplot).<br/>
* <b>Treatment:</b> remove outliers if erroneous, winsorize (cap values), transform data (log), or use robust models (median-based estimators)."""),

("Unit 2.4 Explain Dimensionality Reduction and Feature Subset Selection.",
"""<b>Answer:</b><br/>
* <b>Dimensionality reduction</b> reduces number of features while preserving structure—techniques: PCA, LDA, t-SNE, UMAP. Helps reduce noise and computation cost.<br/>
* <b>Feature subset selection</b> chooses a subset of original features (filter methods like correlation, mutual information; wrapper methods like recursive feature elimination; embedded methods like feature importance from tree models)."""),

("Unit 2.5 Differentiate between Nominal, Ordinal, Interval, and Ratio data.",
"""<b>Answer:</b><br/>
* <b>Nominal:</b> categorical with no order (e.g., colors).<br/>
* <b>Ordinal:</b> categorical with order but unequal intervals (e.g., ratings: low/medium/high).<br/>
* <b>Interval:</b> numeric with equal intervals but no true zero (e.g., Celsius temperature).<br/>
* <b>Ratio:</b> numeric with equal intervals and true zero (e.g., weight, height)."""),

("Unit 2.6 Describe K-fold Cross Validation.",
"""<b>Answer:</b><br/>
K-fold cross-validation splits data into K equal folds. For each of K iterations, one fold is used as validation and the remaining K-1 folds for training. The performance is averaged across folds to estimate model generalization. Common choices: K=5 or K=10. Use stratified K-fold for classification to preserve class balance."""),

("Unit 2.7 Explain steps involved in building or preparing ML model.",
"""<b>Answer:</b><br/>
Typical steps:<br/>
1. <b>Problem definition</b> and metric selection.<br/>
2. <b>Data collection</b> and understanding.<br/>
3. <b>Data cleaning</b> (missing values, outliers).<br/>
4. <b>Feature engineering</b> (encoding, scaling, creation).<br/>
5. <b>Train/validation split</b> (and cross-validation).<br/>
6. <b>Model selection</b> and training.<br/>
7. <b>Hyperparameter tuning</b> (grid/random search, Bayesian opt).<br/>
8. <b>Evaluation</b> on validation/test set using chosen metrics.<br/>
9. <b>Deployment</b> and monitoring; iterate and retrain as necessary."""),

# Unit 3
("Unit 3.1 Define Classification and Regression with examples.",
"""<b>Answer:</b><br/>
* <b>Classification</b>: predicting discrete labels (e.g., email spam vs not spam).<br/>
* <b>Regression</b>: predicting continuous values (e.g., house price prediction)."""),

("Unit 3.2 Differentiate between Classification and Regression.",
"""<b>Answer:</b><br/>
* <b>Output type:</b> classification → categorical labels; regression → continuous numeric.<br/>
* <b>Loss functions:</b> classification → cross-entropy, hinge; regression → MSE, MAE.<br/>
* <b>Evaluation:</b> classification → accuracy, precision, recall, F1; regression → RMSE, MAE, R^2."""),

("Unit 3.3 Explain K-NN Algorithm and choosing K value.",
"""<b>Answer:</b><br/>
K-Nearest Neighbors (K-NN) predicts label of a sample by majority vote (classification) or average (regression) of its K nearest training samples in feature space using a distance metric (e.g., Euclidean).<br/>
Choosing K: small K → low bias high variance (sensitive to noise); large K → high bias low variance (smoother). Use cross-validation to pick optimal K. Often odd K for binary classification to avoid ties."""),

("Unit 3.4 Explain Linear Regression with slope graph.",
"""<b>Answer:</b><br/>
Linear regression models relationship between dependent variable y and independent variable(s) x using a linear function y = β0 + β1 x (+ ...). The slope β1 represents change in y per unit change in x. Fit commonly via Ordinary Least Squares (minimizing sum of squared residuals). Slope graph: plotting fitted line over scatter plot to visualize slope."""),

("Unit 3.5 Explain Logistic Regression.",
"""<b>Answer:</b><br/>
Logistic regression models probability of a binary outcome using logistic (sigmoid) link: p = 1 / (1 + exp(- (β0 + β^T x))). It is trained by maximizing likelihood (or minimizing cross-entropy loss). For multiclass, use multinomial (softmax) logistic regression."""),

("Unit 3.6 Explain Decision Tree Algorithm and its terminologies.",
"""<b>Answer:</b><br/>
Decision Tree builds tree-structured model of decisions; internal nodes test feature values, branches represent outcomes, leaves give predictions. Key terms: root node, internal node, leaf node, splitting criterion (Gini impurity, entropy/Information Gain for classification; variance reduction for regression), pruning (to avoid overfitting), depth, and leaf size."""),

("Unit 3.7 Explain Support Vector Machine (SVM) in classification.",
"""<b>Answer:</b><br/>
SVM finds a hyperplane that maximizes the margin between classes in feature space. For non-linearly separable data, SVM uses kernel functions (RBF, polynomial) to map data into higher dimensions. Soft-margin SVM allows misclassification with regularization parameter C controlling tradeoff between margin width and misclassification."""),

# Unit 4
("Unit 4.1 Define Unsupervised Learning and list applications.",
"""<b>Answer:</b><br/>
Unsupervised learning finds patterns in unlabeled data. Applications: clustering (customer segmentation), dimensionality reduction (PCA for visualization), anomaly detection, association rule mining (market basket analysis)."""),

("Unit 4.2 Differentiate Supervised and Unsupervised Learning.",
"""<b>Answer:</b><br/>
Supervised uses labeled data and predicts outputs; unsupervised uses unlabeled data to find structure. Supervised tasks: classification/regression; unsupervised: clustering, density estimation, dimensionality reduction."""),

("Unit 4.3 Explain K-Means and K-Medoids Clustering Algorithms.",
"""<b>Answer:</b><br/>
* <b>K-Means:</b> partitions data into K clusters by minimizing within-cluster sum of squares. Iterative: initialize centroids, assign points to nearest centroid, recompute centroids until convergence. Sensitive to initialization and outliers.<br/>
* <b>K-Medoids:</b> similar to K-Means but uses actual data points (medoids) as centers, more robust to outliers. PAM is a classic K-Medoids algorithm."""),

("Unit 4.4 List types of Clustering techniques and explain briefly.",
"""<b>Answer:</b><br/>
* <b>Partitioning</b> (K-Means, K-Medoids): divide into K clusters.<br/>
* <b>Hierarchical</b> (agglomerative/divisive): builds tree of clusters; no need to pre-specify K.<br/>
* <b>Density-based</b> (DBSCAN, OPTICS): clusters by dense regions, can find arbitrary shapes and detect noise.<br/>
* <b>Model-based</b> (Gaussian Mixture Models): assumes underlying probability model for clusters.<br/>
* <b>Spectral clustering</b>: uses graph Laplacian and eigenvectors to cluster complex structures."""),

("Unit 4.5 Define Association Analysis and explain its process with example.",
"""<b>Answer:</b><br/>
Association analysis (market-basket analysis) finds relationships between items in transactional data. Process: generate frequent itemsets (e.g., using Apriori) that satisfy minimum support, then generate association rules from frequent itemsets that satisfy minimum confidence. Example: {bread, butter} -> {jam} with support and confidence thresholds."""),

# Unit 5
("Unit 5.1 Explain Confusion Matrix, Accuracy, and Error rate.",
"""<b>Answer:</b><br/>
Confusion matrix for binary classification:
TP (true positive), TN (true negative), FP (false positive), FN (false negative).<br/>
Accuracy = (TP + TN) / (TP+TN+FP+FN).<br/>
Error rate = 1 - Accuracy = (FP+FN) / total."""),

("Unit 5.2 Explain Performance Evaluation methods such as Cross Validation and Confusion Matrix.",
"""<b>Answer:</b><br/>
Cross-validation estimates generalization by splitting data into folds and averaging metrics. Confusion matrix summarizes classification predictions to compute metrics: precision = TP/(TP+FP), recall = TP/(TP+FN), F1 = 2*(precision*recall)/(precision+recall). Use ROC curve and AUC for threshold-independent evaluation."""),

("Unit 5.3 Explain Ensemble Method for Performance Improvement.",
"""<b>Answer:</b><br/>
Ensemble methods combine multiple models to improve performance and robustness.<br/>
* <b>Bagging</b> (Bootstrap Aggregating): trains models on bootstrapped samples; random forest is bagging of decision trees with feature randomness.<br/>
* <b>Boosting</b>: sequentially trains models to correct predecessors' errors (e.g., AdaBoost, Gradient Boosting, XGBoost, LightGBM).<br/>
* <b>Stacking</b>: trains meta-learner on predictions of base learners."""),

("Unit 5.4 Describe Machine Learning Activities with diagram.",
"""<b>Answer:</b><br/>
Typical ML activity flow: Problem definition → Data collection → Data cleaning & preprocessing → Feature engineering → Model selection & training → Evaluation & validation → Deployment → Monitoring & maintenance. (A diagram would show arrows linking these steps in a loop.)"""),

("Unit 5.5 List Real-world Applications of Machine Learning.",
"""<b>Answer:</b><br/>
See Unit 1.3 — examples include healthcare diagnostics, self-driving cars, recommender systems, finance fraud detection, speech recognition, language translation, predictive maintenance, and more."""),
]

# Add to story
for q,a in qa:
    story.append(Paragraph(f"<b>{q}</b>", styles['Question']))
    # wrap long answers to avoid layout issues
    story.append(Paragraph(a, styles['Answer']))
    story.append(Spacer(1,6))

# Build PDF
doc.build(story)

# Provide download link
print(f"[Download the solved PDF](/mnt/data/IML_Solved_Answers.pdf)")