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

## Adding your GPT API Key:
Remember that thing we did on the previous page with the GPT API key... Yeah I'm saying it a lot. Over it. Here is where that comes to use.
1. Navigate to navi's main.py: `cd ~/git/Navi/NaviCode/` 
2. Open main.py in your text editor of choice: `nano main.py` (I started using nvim)
2. Add your GPT API key to the rather **obnoxiously** pointed out line toward the top of main.py
3. Save the file and exit: `ctrl + o` (linux) `cmd + o` (mac) to save `ctrl + x` (linux) `cmd + x` (mac) to exit 
4. Install open AI through pip: `pip3 install openai`

As of this point if you have followed the instructions above you should be able to run navi by doing the following: 
`python3 main.py`

If you are greeted by ascii art and Navi asking whats up. Good going you did it! 
To make sure it works try asking it how its doing. 

Assuming there are no errors being thrown at this point you have successfully setup Navi.

## Alias... Not the TV Show.  
Aliasing is pretty simple all in all. I am going to presume that we are running bash on Linux and Mac if not you likely know how to do this already anyway and don't actually need help So if you are wearing you cool skid jacket like that just copy the alias below and plug it in where you see fit. For those of you who need help. Fear not I am here! Much love thank you all! 

1. In your home folder you are looking for .bashrc open that up: `nano .bashrc`
2. Copy the following command at the very bottom of the file:  
`alias navi = 'cd ~/git/Navi/NaviCode && python3 main.py'`
3. Save the file and exit: `ctrl + o` (linux) `cmd + o` (mac) to save `ctrl + x` (linux) `cmd + x` (mac) to exit
4. Fully exit the command line and open it back up.
5. With all luck you should be able to type `navi` into the command line and it should run! 