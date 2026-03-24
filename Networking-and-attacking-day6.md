networking about the gws-- google web server , aws-- amazon web server. 
nmap -A  (-A means aggression --> to get more information)
ATTACKING
ssh bruteforce attack --> to crack the user name & password.
hydra Tool --> is used to control for website like FTP,SSH,HTTP
FTP,SSH -->  it is a remote connection.
I have learned about the new tool, (Hydra tool) in which it used to identify the usernames, password by using specific command function.to crack the password and username.
Hydra -l username -p password ssh://http ipaddress 
lowercase(l) (p)--> means i know the username.
uppercase(L) (P)--> means i don't the username.
(-t)-->time, (-o)--> output.
to use the hydra command there is need for to use wordlists 
cd /usr/share/wordlists/
WC --> command used to find the word count of the wordlist.
gunzip---> to unzip the gz file.
to count the word count in the files ( wc -filename)---> used to check word count eg:14344392
