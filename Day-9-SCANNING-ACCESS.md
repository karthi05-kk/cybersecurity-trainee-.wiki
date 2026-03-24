scanning: it's used to scan to find the vulnerability of the domain or website and to check the ports are open or closed and also used to check version.
command: nmap -p- google.com.
metaslopitable 2:it is a vulnerable os.
Netdiscover -r (victim ip adddress) -->to find the device os in which are in our devices.
its runs only in the root user
nmap -p- victim ipadd => to check the vulnerability & opened ports.
nikto -h http://victim ipadd => to find the server & outdated version of the apllication.


SSH brute force:
metslopit---> penetration testing tool
used for brute forcing to identify the username & password
for that one tool is being used like hydra . another tool is metaslopit.
how to use?
step 1: write the command sudo msfconsole
step 2:msgf> search ssh login
[used to search the module]
step 3:search the suitable module by name or number 
         msf> use number (14)
         msf> [auxiliary (scanner/ssh/ssh_login)]
         msf> set RHOSTS victim IPadd
        RHOSTS=>(192.168.31.197)[ means the module set and runed]
*help command is used to read the description and details about the command.
step 4: set pass_file /path/to/your/wordlist.txt.
eg: set pass_file /usr/share/wordlist/rockyou.txt
*if you know the PASSWORD means enter the password.or else use pass_file
step 5:set user_file /usr/share/wordlist.txt
*it also same like as (pass_file) instead of this use user_file. same as if know the name just enter the USERNAME.
step 6: set STOP_ON_SUCCESS true.
*this command is used until the true password and username identified .
step 7: set VERBOSE true
*it indicates the error and failed values under this process.
step 8:set THREADS 10 
*it is used for parallel attempt by opening another terminal to do same brute force but only using different wordlist.
step 9: run

basics commands to know ; 
==> find -name file.txt
*to find the txt file location in which directory.
==>find /-name file.txt
*to find the file in root user. if the command has permission denied then use root server "sudo su".
==>find .-name file.txt 2>/dev/null
*it is used to remove the error while using the find command to search  the directory.
==> grep "name" file.txt
* grep command used to search the "name" inside the file and it will display in the terminal. without  calling cat command .

BASH .sh
=>ls
*listing
=>nano file.sh
    #! /bin/bash

     echo "xxxx"
=> chmod +x file.sh
*this command used to get permission and  execute.
=> ./file.sh
*this command i used to print the content inside the echo.
=>./file.sh &
*this command will progressed backgroud automatically.
eg: there will be one code present by using that code we can stop this process.
=>mkdir cyber && cd cyber
*it's used to open directory directly.

                                                            FTP BRUTE FORCE
FTP -> file transfer protocol.
ftp is used to transfer the file by using command. it has default name "anonymous"
nmap -p- ipadd
nmap -sV (victim ip add) * to find the version.
 
metaslopitable 2 
DVWA vulnerable web [admin: admin, pass: password]
xss--> cross site scripting
      reflected, stored,DOM. 


