# My developer tools
This repository contains custom CLI tools and automation scripts I use for my daily workflow to save precious time and avoid typing too much for simple tasks

## Tools included

###1. 'newbash'
A utility that automates the creation of new shell scripts 
- **Usage** 'newbash filename'
- **What it does** 
 - Checks if the file already exists to avoid overwriting while preventing the  creation of files without a name
 - Adds the '#!/bin/bash' shebang to the shell script
 - Appends '.sh' if forgotten by the user while preventing the creation of files such as 'file.sh.sh'
 - Automatically opens the file using vim
 - Automatically makes the file executable using 'chmod u+x filename.sh

###2. 'exc'
A tool to quickly compile, run and clean up C files 
- **Usage** 'exc filename.c'
- **What it does**
 - Prevents the user from entering file names without the ".c" extension 
 -compiles the C code using gcc, runs it and immediately deletes the compiled binary after the execution is over