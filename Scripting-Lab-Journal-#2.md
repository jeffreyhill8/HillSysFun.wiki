In this lab it goes over a second scripting language for linux this time instead of windows as we have explored before with windows PowerShell. This time we are going into the scripting languages of both bash as well as python. 

**Shell -** \
In this context, a shell is a program that provides the services of an operating system to the user and other programs. CMD and Power(shell) are shells in Windows. 

**Bash -** \
Bash is the default shell for most varieties of Linux. Each bash script starts with what is called a “shebang” and the path to the shell that you want the script to use, like so:

Throughout this lab it showed us multiple different scripts that you are able to run using bash and python as well as just how the scripts work overall all. The first script it shows us how to make is a rather simple one where it just asks you for your name and once you give it it states Nice to meet you followed by your name. After you run that smaller command it shows you a much more advanced command talking all about the current weather inside of your location. It gives you a list of commands and when you run the output there are nice images of suns and clouds and the command worked very well to state the weather and exactly how cold it would be. The last command it had us run was a similar command to that we had previously run on PowerShell where the command is basically just testing to see if files existed on your Linux system. \
The Script to see if files exist is - \
#!/bin/bash \
filename=$1 \
if [ -f "$filename" ]; then \
echo "File exists" \
else \
echo "File does not exist" \
fi 

The last section of the lab switched from Bash over to Python where it had us run a python script which main goal is to translate whatever you type in over to pig latin. \
The Python Script used to run this is - \
#latin_translator.py \
#request user for input \
user_input = input("Input text to translate to pig latin: ") \
print("User Text: ", user_input) \
#This step breaks the words into a list \
updated_user_input = user_input.split(' ') \
for j in updated_user_input: \
 if len(j) >= 3: #only translate words with more than 3 characters \
  j = j + "%say" % (j[0]) \
  j = j[1:] \
  print(j) \
 else: \
  pass \
This is a very cool command that has you type in whatever message you want and once you hit enter it will translate whatever you typed over to pig Latin. This lab was very cool and showed many different examples of exactly what you can do using bash and python scripts on Linux operating systems. 