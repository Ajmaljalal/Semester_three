## Objective
In this task, you will use a deep autoencoder to detect anomalies in a dataset of credit card transactions. Specifically, you will use the Credit Card Fraud Detection dataset, which contains anonymized credit card transactions labeled as fraudulent or genuine. Your goal will be to train a deep autoencoder to identify anomalous transactions that are indicative of fraud.

## Instructions
- Use creditcard.csv file from the same folder
- Split the dataset into training, validation, and testing sets.
- Design and train a deep autoencoder with multiple layers to encode the input data and decode it back to its original form.
- Use the trained autoencoder to detect anomalies in the test set by comparing the input and output data and calculating reconstruction error.
- Evaluate the performance of the autoencoder by measuring the accuracy, precision, recall, and F1 score of the anomaly detection.
- Discuss the limitations and potential applications of deep autoencoders for anomaly detection in credit card transactions and other domains.

## Code Instructions:
- Follow the above instructiion and write the approperiate description and python code cells to implement the task. 
- Make sure to only and only do the tasks as mentioned exactactly in the instructions. 
- Do not do any extra things, do not write any code that is not relavent or not needed
- Use "we" instead of "I" or third person. Also use "ing" forms like building a plan instead of Build a plan for example in all areas and comments
- Keep the cells short, do not print any unecessary lines. Also do one thing per cell
- Make sure our training is not printing th epoch process, we can just do a one print statement at the end indicating training complete. set the verbose to 0.