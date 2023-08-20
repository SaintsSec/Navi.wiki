# Navi is an interface for [Echo-AI](https://github.com/FoxIDK/Echo-AI)  
**_As such the instructions for how to train and configure the model itself are the same here as there._**  
  
## Quick training notes  
When you are generating training data you will want to follow the example code below: 
```
{"intents": [
    {
        "tag": "example",
        "patterns": [
            "example"
            ],
        "responses": [
            "example"
        ]
    },
    {
        "tag": "example2",
        "patterns": [
            "example2"
            ],
        "responses": [
            "example2"
        ]
    }
]}
```  
## Quick Rundown of golden ratios
When generating training data you will want to follow the basic rules for accuracy (patterns:responses)  
1:5 - Very broad  
5:1 - Very accurate  
5:5 - True Neutral  
Following those general ratios will allow you to fine tune the training data to be as accurate or broad as you wish.

## Training Navi
When training Navi using the built in training script we generally recommend no more than 500 epochs and using the Adam model.
If you want to simplify this you can use the `csi-training.py` file which has all of these preset for you. Where as Navi's interactive `training.py` file will give you the option to read more about what all of this means as well as customize how many epochs you want to use and which model to train with. 

**More information can be found in the links at the bottom of this page.**
  
## So we have Navi... What is Echo?  
Echo-AI is an AI assistant developed using natural language processing (NLP) techniques and the Keras library. It recognizes user input via voice or text, and generates appropriate responses using a deep learning model. The program is easily configurable and loaded with data in JSON format.

In addition to recognizing and responding to user input, Echo-AI can be hard-coded to perform specific tasks such as checking for a wellness value or responding to pre-defined messages. This means that it can be used in conjunction with smart automated programming to maintain the host system on behalf of the operator.

Echo-AI comes with pre-built generic responses and code to help kickstart your journey into AI. It is also pre-trained, making it easy to get started with minimal effort.

## Rapid notes:

Installing Echo assuming you have `python3` as well as `python3-pip` already installed as a minimum as you'll need these before running sudo `python3 neuralset.py`. I [Alex] took the liberty of adding neuralset.py to the install script it should do it for you. If you run into any errors try running this and if that does not work submit an [issue here](https://github.com/SSGorg/Navi-E1/issues) 

## Quick links:    
Training | [here](https://github.com/FoxIDK/echo-ai/wiki/Training)  
Config | [here](https://github.com/FoxIDK/echo-ai/wiki/Installation#-configuration)