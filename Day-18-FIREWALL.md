Firewall: It means the security system manages the incoming and outgoing network based on network rules.
Firewall important:
->protect system from attacks.
->control traffic
->prevents unauthorized access.
->ensures network security.

Types of Firewall:
->packet filtering firewall
->stateful firewall
->stateful firewall
->proxy firewall
->next-gen firewall

firewall basics rules:
>source IP
>destination IP
>port number
>protocol (TCP/UDP)
>Action(allow/deny)
example: allow TCP traffic from 192.168.1.10 to port 80 : deny all other traffic

Rule order importance 
>firewall processes rules top to bottom
>first match rule is applied

Real firewall rule(linux iptables):
>iptables-A INPUT-p tcp --dport80-j ACCEPT
>iptables-A INPUT-j DROP

firewall setup:
>identify requirements
>define rules
>configure firewall
>test rules
>monitor rules

hardware vs software firewall:
>hardware: Network-level protection
>software: Host-level protection

Common firewall tools:
>iptables
>ufw
>firewall
>Cisco ASA
>pfsense

HASHING:
hashing is a process of converting input data into a fixed length string using a mathematical algorithm.
properties of hashing:
>Determine >fixed output length >one-way function >fast computations >collision resistance 
types of hashing:
>MD5(128-bit insecure)
>SHA-1(160-bit weak)
>SHA-256(secure)
>SHA-512(more secure)

Hash identification:
>MD5->32 characters 
>SHA1->40 characters 
>SHA256->64 characters
>SHA512->128 characters 

tools for hash in linux identificaton:
hashid (kali linux)  hash  identifier Cyberchef

where hashing is used?
password storage fire integrity checking digital signature SSL/TLS encryption.

Hashing vs Encryption 
hashing is irreversible. encryption can be reversed using a key.

password security techniques 
salting bcrypt scrypt Argon 

hash cracking methods (ethical) 
brute forcing attack dictionary attack rainbow tables.

Tools for cracking :
john the ripper hashcat 

RAR password cracking using john 
1.rar2john file.rar>hash.txt
2.john hash.txt 
3.john--show hash.txt
4.john--wordlist=rockyou.txt hash.txt

CRACKING PASSWORD:
step1: select the folder in which you have the required data to protect.
step2: convert the folder into zipped file or rar format 
step3: And copy the folder into the kali linux 
step4: open the terminal call "cd" change the directory.
step5: used the command [rar2john filename.rar > hash.txt
step6: cat.hash.txt
step7: use the command wordlists rockyou.txt[cd/usr/share/wordlists]
step8: john --wordlists=/usr/share/wordlists/rockyou.txt hash.txt

COMMANDS:
>zip2john<archive.zip> hash.txt
>john hash.txt
>john--wordlist=<path> hash.txt
>john--show hash.txt
>rar2john(filename.rar)> rar hash.txt
>john--wordlist=wordlist.txt rar hash txt

