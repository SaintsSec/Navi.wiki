# Navi is an interface for [Echo-AI](https://github.com/FoxIDK/Echo-AI)  
**_As such the instructions for how to train and configure the model itself are the same here as there._**  
  
## One Important Note!!  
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
  
## So we have Navi... What is Echo?  
Echo-AI is an AI assistant developed using natural language processing (NLP) techniques and the Keras library. It recognizes user input via voice or text, and generates appropriate responses using a deep learning model. The program is easily configurable and loaded with data in JSON format.

In addition to recognizing and responding to user input, Echo-AI can be hard-coded to perform specific tasks such as checking for a wellness value or responding to pre-defined messages. This means that it can be used in conjunction with smart automated programming to maintain the host system on behalf of the operator.

Echo-AI comes with pre-built generic responses and code to help kickstart your journey into AI. It is also pre-trained, making it easy to get started with minimal effort.

## Rapid notes:

Installing Echo assuming you have `python3` as well as `python3-pip` already installed as a minimum as you'll need these before running sudo `python3 neuralset.py`. I [Alex] took the liberty of adding neuralset.py to the install script it should do it for you. If you run into any errors try running this and if that does not work submit an [issue here](https://github.com/SSGorg/Navi-E1/issues) 

## Quick links:    
Training | [here](https://github.com/FoxIDK/echo-ai/wiki/Training)  
Config | [here](https://github.com/FoxIDK/echo-ai/wiki/Installation#-configuration)