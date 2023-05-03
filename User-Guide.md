# Download the Software

Download the zip file from [here](https://github.com/Guardians-of-the-Software-Galaxy/password-guardian).

The downloaded zip file will need to be decompressed/extracted. 


If you do not have python installed in your computer yet download it from [here](https://www.python.org/downloads/).  


Now the file contents are visible, notice that there is no data.txt file or filekey.key file. These files are generated upon creation of a password guardian instance.


Use your computers terminal and use the **cd** command to go into the directory depending on where it is locally in your computer.

Install the dependencies, run these three commands in the directory.   
     **1. pip install pytimedinput**  
     **2. pip install cryptography**  
     **3. pip install pyperclip**  

Finally run the driver file with the command **python password_guardian_driver.py**

The application is now ready for use!

# Home Screen

![](https://raw.githubusercontent.com/Guardians-of-the-Software-Galaxy/password-guardian.github.io/main/home_screen.png)

The home screen is a simple disclaimer that also warns about the clipboard flush. When developing the program, it was decided to flush the clipboard with a dancing Kirby in order to prevent passwords being stored in the clipboard inadvertently. The clipboard is cleared either when the program exits or times out.

## Create Account

![](https://raw.githubusercontent.com/Guardians-of-the-Software-Galaxy/password-guardian.github.io/main/signup:login.png)

To create a new account simply follow the prompting by the application. This will be the one time that your password will be visible, so be cautious!

## Initialized Encrypted Text File (Generated File #1 of 2)

![](https://raw.githubusercontent.com/Guardians-of-the-Software-Galaxy/password-guardian.github.io/main/initialCred.png)

A data.txt file containing the encrypted **Password Guardian Root Credential** is created.

## Initialized File Key File (Generated File #2 of 2)

![](https://raw.githubusercontent.com/Guardians-of-the-Software-Galaxy/password-guardian.github.io/main/fileKey.png)

A filekey.key file is created upon account creation. This is an encrypted storage of the key used to encrypt all of the credentials stored within password guardian.

## Storing a Password

![](https://raw.githubusercontent.com/Guardians-of-the-Software-Galaxy/password-guardian.github.io/main/addCred1.png)

Using the 'A', 'a', 'Add', or 'add' credential, a credential can be created by following the prompts. Provide your login name and password for the credential you wish to store followed by your **Password Guardian Password**.

![](https://raw.githubusercontent.com/Guardians-of-the-Software-Galaxy/password-guardian.github.io/main/addCred2.png)

## Encrypted Text File

![](https://raw.githubusercontent.com/Guardians-of-the-Software-Galaxy/password-guardian.github.io/main/3CredsData.png)

This is the data.txt file that shows the added credentials. Each credential has 3 lines: application name, login, and password. Here the file reflects what has been done in this user guide so far. This file is updated accordingly as credentials are added, deleted, and edited.

## Viewing Credentials

![](https://raw.githubusercontent.com/Guardians-of-the-Software-Galaxy/password-guardian.github.io/main/credNameList.png)

Sometimes it is hard to remember all of the credentials you have stored in the application and sometimes you may want to get rid of credentials you no longer need. Using the view method, you can see a list of credential names that are available for use, modification, or deletion.

## Deleting a Credential

![](https://raw.githubusercontent.com/Guardians-of-the-Software-Galaxy/password-guardian.github.io/main/deleteCred.png)

Similar to adding a credential, but delete removes a credential. As always, your **Password Guardian Password** is required to perform any operations within the application.

## Editing a Credential

![](https://raw.githubusercontent.com/Guardians-of-the-Software-Galaxy/password-guardian.github.io/main/editCred.png)

Updating your credential password can be easily done by editing the credential. Only the password can be edited so if the application name changes or login name changes, simply delete the old credential and replace with a new one.

## Time Out

![](https://raw.githubusercontent.com/Guardians-of-the-Software-Galaxy/password-guardian.github.io/main/time_out.png)

The 1 minute timer is setup to close the application if the user has been inactive on the UI loop. This is to ensure nobody takes advatage of the application if the user is distracted.


# Security Notes

# Release Licensing

Testing