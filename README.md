
1. Creating and Renaming Files/Directories
a) mkdir test_dir
This command is used to create a new directory (folder) named test_dir.
 It is similar to creating a new folder on your computer.

b) cd test_dir and touch example.txt
cd test_dir is used to move inside the test_dir directory.
 touch example.txt creates a new empty file named example.txt inside the folder.
 
c) mv example.txt renamed_example.txt
This command is used to rename a file.
 Here, the file name is changed from example.txt to renamed_example.txt.

------------------------------------------------------------------------------------------
2. Viewing File Contents
a) cat /etc/passwd
This command displays the full content of the file on the terminal screen.

b) head -n 5 /etc/passwd
This command shows only the first 5 lines of the file.
 It is useful when you want to quickly check the beginning of a large file.

c) tail -n 5 /etc/passwd
This command shows only the last 5 lines of the file.
 It is useful when you want to check the ending part of a file.

------------------------------------------------------------------------------------------
3. Searching for Patterns
a) cat /etc/passwd | grep root
This command searches for the word "root" inside the file.
 It displays only those lines that contain the word "root".

------------------------------------------------------------------------------------------
4. Zipping and Unzipping
a) zip test_dir.zip test_dir
This command compresses the test_dir folder into a zip file named test_dir.zip.
 Compression helps reduce file size and makes sharing easier.

b) unzip test_dir.zip -d unzipped_dir
This command extracts the contents of the zip file into a new folder named unzipped_dir.

------------------------------------------------------------------------------------------
5. Downloading Files
a) wget <URL>
This command downloads a file from the given URL and saves it in the current directory.
 It works like downloading a file from a browser.

------------------------------------------------------------------------------------------
6. Changing Permissions
a) touch secure.txt and chmod 444 secure.txt
touch secure.txt creates a new file named secure.txt.
 chmod 444 secure.txt makes the file read-only for everyone.
 After this, no one can modify or delete the file; they can only read it.

------------------------------------------------------------------------------------------
7. Working with Environment Variables
a) export MY_VAR="Hello, Linux!" and echo $MY_VAR
export is used to create an environment variable.
 echo $MY_VAR displays the value stored in that variable.
 This variable is temporary and works only for the current terminal session.

