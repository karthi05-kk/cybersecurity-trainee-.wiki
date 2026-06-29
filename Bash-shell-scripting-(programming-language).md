# 1.It used to automated the manual commands.
**step 1:first to create a file ** nano file.sh****
**step 2:after creating a file.** #!/bin/bash ****
**step 3:echo "automation scanning"**
**step 4:nmap -p- ip address**
**step 5:exit from nano file**
**step 6:give the permission to that file ** chmod +x file.sh****
**step 7:run bash file ** ./file.sh****
**step 8:after all this it will start process.**
 
hint: In the scripting we can enter multiple no.of command to run

# 2.variable commands:
single variable : **#!/bin/bash       output: name**
                  **name="hello"**
                  **echo "$name"**
                   
double variable: **#!/bin/bash                output: hi,hello**
                 **name1="hi"**
                 **name2="hello"**
                 **echo " $name1, $name**2 "
# 3.check the user path:
**#!/bin/bash**
**echo " PATH " hint: path should be in capital only.**
**output:/home/karthick/.local/bin:/usr/local/sbin:/usr/sbin**
# 4.Arithmetic operation:
**#!/bin/bash**
**num1=5**
**num2=10**
**num3=$((num1 + num2))**
**echo "$num3"**
**ouput:15**
# ARITHMETIC operations with multiple symbols:(addition, subtraction, multiplication, division, etc..)
**#!/bin/bash**
**num1=5**
**num2=5**
**sum= $((num1 + num2))                                           output: sum:10, difference:0, multiple:25, divide:1**
**difference= $((num1 - num2))**
**multiple= $((num1 * num2))**
**divide= $((num1 / num2))**
**echo " sum:$sum, difference:$difference, multiple:$multiple, divide:$divide "**

# 5.To get user input:
**#!/bin/bash                                output: enter ur name**
**read frnd                                           sky**
**echo " ur name is $frnd "                           ur name is sky**
 
#multiple user name to print:
**#!/bin/bash**
**echo " enter ur name " **
**echo " enter ur age "**
**echo " enter ur phone number "**
**read name, age, phone number**
**echo " ur name is $name "**
**echo " ur age is $age "**
**echo " ur phone number is $phone number "**
           (OR)
**#!/bin/bash**
**read -p "enter username:" username**
**read -p "enter ur age:" age**
**read -p "enter  phone number:" phone number**
**echo "username $username"**
**echo "ur $age"**
**echo "phone number $phonenumber"**

#6.input without display password:
**#!/bin/bash**
**echo "ur password"**
**read -s password**
**echo "my password is $password"**

7.To read the file
[hint:while using the read for reading the file. the file should be in your own path]
**#!/bin/bash**
**while read line**
**do**
**echo $line**
**done < filename**

#8. Using the conditional statements commands:
**#!/bin/bash**
**echo " enter the number "**
**read num**
**if [" $num " -gt 10]**
**then**
**echo "greater than 10"**
**else**
**echo "less than or equal to 10"**
**fi**
            (OR)
**#!/bin/bash**
**echo " enter the number "**
**read num**
**if [ "$num" -le 10]; then**
**echo " less than or equal to 10 "**
**fi**

#9.To checking the existing local file or not:
**#!/bin/bash**
**if [ -f filename ]**
**then **
**echo " its available "**
**else**
**echo " its not available "**
**fi**
      
reminder: while writing a code in bash scripting make the file in(.sh) form
make sure to give permission for that file
#!/bin/bash is common for every program of bash shell scripting.
