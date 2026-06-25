# Sentiment-Analysis-with-NLP

*COMPANY*: CODTECH IT SOLUTIONS

*NAME*: SHIVANG RAJ MITTAL

*INTERN ID*: CTIS9154

*DOMAIN*: MACHINE LEARNING

*DURATION*: 6 WEEKS

*MENTOR*: NEELA SANTOSH

##

Sentiment Analysis is a Natural Language Processing (NLP) technique used to determine the emotional tone or opinion expressed in a piece of text. It is widely used by businesses to analyze customer feedback, product reviews, social media comments, and survey responses. The primary objective of sentiment analysis is to classify text into categories such as positive, negative, or neutral sentiments. In this project, sentiment analysis is performed on a dataset of customer reviews using TF-IDF Vectorization and Logistic Regression, two widely adopted techniques in machine learning and text analytics.

The first step in the project involves collecting and preprocessing customer review data. Raw textual data often contains noise such as punctuation marks, special characters, numbers, and unnecessary spaces. Therefore, preprocessing techniques such as converting text to lowercase, removing stop words, tokenization, and stemming or lemmatization are applied to clean the dataset. These steps improve the quality of the text and help the model focus on meaningful words that contribute to sentiment prediction.

Since machine learning algorithms cannot directly process textual data, it must be converted into numerical form. TF-IDF (Term Frequency-Inverse Document Frequency) Vectorization is used for this purpose. TF-IDF measures the importance of a word in a document relative to the entire collection of documents. Term Frequency (TF) calculates how often a word appears in a review, while Inverse Document Frequency (IDF) reduces the weight of commonly occurring words that provide little information. The resulting TF-IDF vectors effectively represent the textual content in a numerical format while preserving the significance of important words.

After feature extraction, the dataset is divided into training and testing sets. The training set is used to teach the machine learning model, while the testing set evaluates its performance on unseen data. Logistic Regression is chosen as the classification algorithm because it is simple, efficient, and highly effective for binary classification tasks such as sentiment analysis. Despite its name, Logistic Regression is a classification algorithm that predicts the probability of a review belonging to a particular sentiment class.

During the training phase, the Logistic Regression model learns the relationship between TF-IDF features and sentiment labels. The model identifies patterns in the data and assigns appropriate weights to different words based on their influence on sentiment. For example, words such as “excellent,” “amazing,” and “fantastic” may contribute positively, while words like “poor,” “terrible,” and “disappointing” may indicate negative sentiment.

Once trained, the model is evaluated using performance metrics such as accuracy, precision, recall, and F1-score. These metrics provide insights into how effectively the model classifies customer reviews. A high accuracy score indicates that the model can correctly identify sentiments in most reviews. The trained model can then be used to predict sentiments for new customer reviews in real-time.

Overall, this project demonstrates the practical application of Natural Language Processing and Machine Learning in understanding customer opinions. By combining TF-IDF Vectorization with Logistic Regression, the system efficiently transforms textual reviews into meaningful insights. Such sentiment analysis systems help organizations monitor customer satisfaction, improve products and services, and make data-driven business decisions based on customer feedback.
