# Advanced-Computation-UP2208360-project
This is where I will be doing my coursework for Advanced Computation.

"Will Pigeon Eat Bun?"
Dataset from Kaggle: https://www.kaggle.com/datasets/prok2027/will-pigeon-eat-bun
Last accessed: 18/12/26
This project aims to see how well machine learning can predict if a pigeon will or will not eat a bun.

All notebooks can be run by hitting run all. Code is unoptimised so expect waiting - no code black exceeds 1m wait time, though notebook 3 will have the highest wait time.

Notebook 1: Traditional Machine Learning
I look at various classification algorithms provided by sci-kit learn and find which performs the best. However, not all algorithms provided by sci-kit learn are applicable to my dataset. Gradient Boosting was one that worked well and is used further in notebook 3. Note: I had not done a training/validation/testing split on my data for this notebook as I didn't think about it until doing neural networks.

Notebook 2: Neural Network
I built my own model which was a stack of linear transformations and softmax activation functions. I had read many articles and a few youtube videos to understand how to code a neural network - some comments reference these. My model performed on par with the algorithms of notebook 1.

Notebook 3: Research Question
My research question: "How do choices about data, (i) the amount of training data and (ii) class balance in classification, affect performance?". I confess that I had copilot write a majority of the code here but the first few coding blocks are from notebooks 1 and 2 with a lot of changes - namely turning procedures seen in the previous notebooks into functions.