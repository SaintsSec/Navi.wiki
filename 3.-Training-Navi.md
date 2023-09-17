# This document provides step-by-step instructions on how to set up a Rasa chatbot for use with Navi for cybersecurity terms using multiple NLU data files.  

# Pre-Game Setup  
You will want to do all of the work here from within the `/opt/Navi/` post install directory.  
```  
cd /opt/Navi/  
```  

# Step 1: Define Intents and Entities  

## 1.1. Create a new NLU data file (e.g., nlu_cybersecurity.yml) for cybersecurity-related intents and entities. You can use the following format for intents:

### nlu_cybersecurity.yml
```
version: "2.0"

nlu:
- intent: malware
  examples: |
    - What is malware?
    - Explain malware.
    - Types of malware.

- intent: phishing
  examples: |
    - What is phishing?
    - How does phishing work?
    - Preventing phishing attacks.
```
Define intents for other cybersecurity terms in a similar manner.

## 1.2. Define entities in the same file if relevant to your use case.  

# Step 2: Create Responses

## 2.1. Create a responses file (e.g., responses.yml) to define responses for each intent. Use the following format:


### responses.yml
```
version: "2.0"

responses:
  utter_malware:
  - text: "Malware, short for malicious software, is any software specifically designed to harm or exploit computer systems. It includes viruses, worms, Trojans, and ransomware. Malware can damage, steal, or encrypt data, and it's essential to have robust cybersecurity measures to protect against it."

  utter_phishing:
  - text: "Phishing is a cyberattack method where attackers impersonate legitimate entities to deceive users into revealing sensitive information, such as login credentials or financial data. They often use fake emails or websites. To prevent phishing, be cautious about clicking links or providing personal information online."
```
Continue to define responses for other cybersecurity terms.

# Step 3: Create Stories

## 3.1. In your stories.yml file, create stories that represent the conversation flow with the chatbot. These stories define how the bot responds to user inputs:

### stories.yml
```
version: "2.0"

stories:
- story: User asks about malware
  steps:
  - intent: malware
  - action: utter_malware

- story: User asks about phishing
  steps:
  - intent: phishing
  - action: utter_phishing
```
Continue to create stories for the remaining cybersecurity terms.

# Step 4: Reference Additional NLU Data in config.yml

## 4.1. Open your config.yml file and specify the paths to your NLU data files under the data section:

### config.yml
```
language: "en"

pipeline:
  - name: "WhitespaceTokenizer"
  - name: "RegexFeaturizer"
  - name: "CRFEntityExtractor"
  - name: "EntitySynonymMapper"
  - name: "CountVectorsFeaturizer"
  - name: "EmbeddingIntentClassifier"

data:
  - data/nlu.yml  # Main NLU file
  - data/nlu_cybersecurity.yml  # Additional NLU data file for cybersecurity terms
  - data/nlu_additional_1.yml  # Additional NLU data file 1 (if needed)
  - data/nlu_additional_2.yml  # Additional NLU data file 2 (if needed)
```
# Step 5: Define Intents, Entities, Responses, and Actions in domain.yml

## 5.1. In your domain.yml file, define intents, entities, responses, and actions. Ensure they are consistent with the data defined in your NLU data files and responses.

### domain.yml
```
intents:
  - greet
  - goodbye
  - malware
  - phishing

entities:
  - threat_type

responses:
  utter_greet:
    - text: "Hello! How can I assist you today?"
  utter_goodbye:
    - text: "Goodbye! If you have more questions, feel free to ask."
```
# Define responses for your cybersecurity-related intents if necessary.
```
actions:
  - action_custom_response
  - action_fetch_cybersecurity_info
```
Continue to define any custom actions your chatbot needs.

# Step 6: Train the Model

## 6.1. Run the following command to train your Rasa model, including the additional NLU data files:

```
rasa train
```  
  
## 6.2.It should be noted that you can name the model it outputs by doing the following:
```
rasa train --fixed-model-name <name_here>  
```  

# Step 7: Test the Chatbot

## 7.1. After training, you can interact with your chatbot using the Rasa shell to see how it responds to user inputs:

```
rasa shell
```  
  
# Step 8: Live loading the new model  
One of the most nifty features of the rasa framework is the ability to have a server running in the background that is always on and always waiting for the user to interact using Navi. So how do we get that new model to run outside of using rasa shell? With `uploadModel.py`
```
python3 uploadModel.py  
```
![image](https://github.com/SSGOrg/Navi/assets/89718570/3c0ea9cb-f751-44f0-b82e-711d6d00516c)  
Doing this will live load the new model into the server running on your localhost.  
This process is seamless and when you run either `navishell` or `naviweb` again the new model will be present. 

With these instructions, your team can set up a Rasa chatbot that understands and responds to cybersecurity-related queries using multiple NLU data files. Customize the content and structure as needed.   
