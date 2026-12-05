# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT
<img width="961" height="187" alt="560071685-92d84061-6cd6-47a8-9686-c0b198666399" src="https://github.com/user-attachments/assets/a43be896-5078-4a50-971f-f39ec9ad96e5" />

Remove the directory "my-folder"


## COMMAND AND OUTPUT
<img width="930" height="250" alt="560071738-691c756f-e12b-4edb-81f7-570ca9287f12" src="https://github.com/user-attachments/assets/cbe9d8ef-7bc8-46c9-9968-bf135a19df15" />

Create the file Rose.txt

## COMMAND AND OUTPUT
<img width="858" height="217" alt="560071811-9e41810f-ec9a-41aa-bcd7-48e4a5028f38" src="https://github.com/user-attachments/assets/d14031b7-c312-4f1e-a2dd-946ba71a5331" />


Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
<img width="1055" height="111" alt="560071950-9b6547b5-ed8d-432e-ac93-3bff8c935108" src="https://github.com/user-attachments/assets/e42107e3-d411-446a-b2e1-bc61eebf1668" />

Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
<img width="992" height="139" alt="560072102-9a96b2ef-b400-4133-b272-4f9cd10d05c4" src="https://github.com/user-attachments/assets/e8b766e5-ef30-4aee-9c8b-eaec3de9b49b" />

Remove the file hello1.txt

## COMMAND AND OUTPUT
<img width="1055" height="111" alt="560073195-94b80332-e1bd-4e12-b13b-bc2aab64b4e8" src="https://github.com/user-attachments/assets/60bcff11-6c40-483c-907c-0b03ca11ec6c" />

List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT
<img width="876" height="236" alt="560073157-5ccafe25-4bb9-4442-a310-01e7cb51d76e" src="https://github.com/user-attachments/assets/564b7840-b89c-416c-ae75-791084d80204" />

List out all the associated file extensions 

## COMMAND AND OUTPUT
<img width="638" height="867" alt="560072830-ae28dd6d-b491-488c-afd8-b5029d31a20e" src="https://github.com/user-attachments/assets/65f82f45-6af9-4c7e-9af7-5fd111f10dc5" />


Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT
<img width="872" height="200" alt="560072207-d59af770-e2c4-4192-b3c0-8fbbf791f6fd" src="https://github.com/user-attachments/assets/aab9e5cf-d23e-4fea-8bac-b047419a2631" />

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".





## OUTPUT

<img width="882" height="106" alt="560072291-addffa64-b1a6-4b6a-81ce-705d4842bc1c" src="https://github.com/user-attachments/assets/51e59677-10b9-4dc4-a0ef-4c8aaa870fe4" />


Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT

<img width="888" height="267" alt="560072552-4085fe46-3b9d-42e9-a1ed-810a3c7ec3ff" src="https://github.com/user-attachments/assets/90415c66-bc21-40a4-ad1f-66a75474d880" />



Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT

<img width="883" height="201" alt="560072599-69d57188-da52-40b1-aeb1-775e0c8bd215" src="https://github.com/user-attachments/assets/58103ca2-4132-43fd-bc54-d260549aedea" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT
<img width="853" height="89" alt="560072672-c5a3caf4-3a35-41b2-9127-e3c4648c399e" src="https://github.com/user-attachments/assets/68befb91-3699-4c17-9d7e-7507cd54084b" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT


<img width="829" height="404" alt="560072700-69d8acf1-32b6-4c88-9a8e-7c001fa9f96b" src="https://github.com/user-attachments/assets/6c1906a5-20f2-47f0-b693-f52f29a19753" />

# RESULT:
The commands/batch files are executed successfully.

