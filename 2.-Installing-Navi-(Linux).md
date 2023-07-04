## Intro
It is always good practice in development to make a directory where you can store your git projects.  
In my case I keep all of mine in: `~/git` So I will be writing this with my setup in mind.  
Regardless wherever you keep your code downloaded. this is just for ease of use since we will be Aliasing Navi so all you need to do is pop a command line and type `navi` and you too can `hacker voice: "I'm in.."`  

## The Pre-Game
1. Navigate to your home directory: `cd ~/`
2. Make a directory for git projects if you have not: `mkdir git`
3. List directory contents: `ls`
4. Once you confirm ~/git/ exists move into it: `cd ~/git`

## It all starts with a clone:
Here is where we get into the fun stuff assuming you followed all the instructions to this point. 
1. Its time to cl-cl-clo-clone: `git clone https://github.com/SSGorg/Navi.git`

## Install.py  
Now that you have a cloned copy of Navi  
1. List the current directory `ls`
2. Change Directory `cd Navi`  
2a. Fear not, the main repo only has the Echo AI Framework at this point.  
For now we are building Navi on the edge branch: `git checkout edge`  
now `cd ..` and then `cd Navi` back in. This refreshes the directory and you should be set! 
3. Run the installer: `python3 install.py`    
> Note: This **should** install all the dependencies and take care of cleaning up the install folder  
Which is located at: `~/.Navi`    
4. Speaking of the above mentioned director: 'cd ~/.Navi'  
5. Now run 'python3 neuralset.py'  
6. Once that is done: 'cd src/'   
7. Last major step: 'python3 training.py'  
> I usually go for between 350 epochs and 600 using the Adam framework.  
8. Once training is complete you can either click the link at the bottom and see how the training worked.  
Alternatively you can `ctrl+c` and continue to the next section. Its short I promise!  
  
## Running Navi:  
Now that the main install is done you should be able to simply exit the terminal.  
Open it back up and type in `navi` and if everything went well. 

## [Navi /gpt] Adding your GPT API Key:
Remember that thing we did on the previous page with the GPT API key... Yeah I'm saying it a lot. Over it.   
Here is where that comes to use.
1. Navigate to navi's main.py: `cd ~/.Navi/src/` 
2. Open main.py in your text editor of choice: `nano main.py` (I started using nvim)
2. Add your GPT API key to the rather **obnoxiously** pointed out line toward the top of main.py
3. Save the file and exit: `ctrl + o` (linux) `cmd + o` (mac) to save `ctrl + x` (linux) `cmd + x` (mac) to exit 

As of this point you should be able to exit the terminal and start a new one. 
Type `navi` into the terminal window. 

If you are greeted by ascii art and Navi asking whats up. Good going you did it! 
To make sure it works try asking it how its doing. 

Assuming there are no errors being thrown at this point you have successfully setup Navi.