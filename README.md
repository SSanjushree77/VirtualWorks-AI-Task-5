\# Spam Detection Web App



\## Project Overview



This project was developed as Task 5 of the VirtualWorks AI \& Machine Learning Internship.



The project deploys an SMS spam classification model as an interactive web application using Gradio. Users can enter a text message and receive a prediction indicating whether the message is Spam or Ham (Not Spam), along with a model confidence score.



\## Objectives



\- Deploy a trained machine learning model as a web application.

\- Provide an interactive and user-friendly interface.

\- Classify SMS messages as spam or ham.

\- Handle empty and invalid inputs without crashing.

\- Document model performance and limitations responsibly.



\## Technologies Used



\- Python

\- Pandas

\- Scikit-learn

\- Joblib

\- Gradio

\- Google Colab



\## Dataset



The project uses the sms\_messages.csv dataset from Task 2 of the VirtualWorks internship.



The dataset contains labelled SMS messages belonging to two categories:



\- Spam: Unwanted or potentially fraudulent messages.

\- Ham: Legitimate messages.



\## Project Workflow



1\. Load the SMS dataset.

2\. Prepare the text data for classification.

3\. Train the machine learning model.

4\. Evaluate the model using test data.

5\. Save the trained model using Joblib.

6\. Load the saved model into the Gradio application.

7\. Accept user input and generate predictions.

8\. Validate empty and excessively long inputs.



\## Model Card



\### Model Name



SMS Spam Detection Model



\### Model Purpose



To classify text messages as spam or ham for educational and demonstration purposes.



\### Input



A text message containing up to 1,000 characters.



\### Output



\- Predicted class: Spam or Ham.

\- Model confidence score.

\- Helpful validation message for invalid inputs.



\### Model Performance



The model was evaluated on 1,104 test samples.



| Metric | Ham | Spam |

|---|---:|---:|

| Precision | 98.6% | 99.3% |

| Recall | 99.9% | 91.8% |

| F1-Score | 99.3% | 95.4% |

| Support | 946 | 158 |



Overall Accuracy: 98.7%



Weighted Average F1-Score: 98.7%



\### Known Limitations



\- The model may incorrectly classify legitimate messages as spam.

\- Some spam messages may be classified as legitimate.

\- Performance may decrease for unfamiliar languages, slang and new spam patterns.

\- The confidence score does not guarantee that a prediction is correct.

\- Performance on real-world messages may differ from the test results.



\### Intended Use



\- Educational demonstrations.

\- Machine learning practice.

\- Exploring text classification.

\- Internship and portfolio projects.



\### Where It Should Not Be Used



\- Automatically blocking important messages without human review.

\- Production-level cybersecurity systems without further testing.

\- Financial or legal decisions.

\- Processing confidential or sensitive personal messages.



\## Application Features



\- Interactive Gradio interface.

\- SMS spam classification.

\- Prediction confidence display.

\- Empty input validation.

\- Maximum message length validation.

\- Example messages for testing.



\## Project Structure



```text

Spam-Detection-Web-App/

├── app.py

├── train\_and\_save.py

├── model.joblib

├── requirements.txt

├── sms\_messages.csv

├── README.md

└── screenshots/

&#x20;   ├── valid\_input.png

&#x20;   └── invalid\_input.png

```



\## Installation and Execution



Install the required dependencies:



```bash

pip install -r requirements.txt

```



Train and save the model if required:



```bash

python train\_and\_save.py

```



Launch the web application:



```bash

python app.py

```



Open the URL displayed in the terminal to access the application.



\## Application Screenshots



\### Valid Input



The application successfully classifies a sample fraudulent promotional message as SPAM with a confidence score of 87%.



!\[Valid Input](screenshots/valid\_input.png)



\### Invalid Input



When an empty message is submitted, the application displays a helpful validation message instead of crashing.



!\[Invalid Input](screenshots/invalid\_input.png)



\## Conclusion



The SMS Spam Detection Web App demonstrates the deployment of a trained machine learning model through an interactive web interface.



The model achieved 98.7% accuracy on the test dataset. The application also demonstrates input validation, model serialization and responsible model documentation.



\## Acknowledgements



VirtualWorks AI \& Machine Learning Internship for providing the project resources, dataset and application starter templates.



\## Internship Details



\- Organization: VirtualWorks

\- Domain: Artificial Intelligence and Machine Learning

\- Task: 5

\- Project: Deploy Your Model as a Web App with a Model Card

