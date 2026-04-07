BURPSUITE: it is a penetration tester process to main tool.
procedure to run burpsuite in terminal:
step1: start the linux open the terminal and use the command "burpsuite" and enter. one browser will be open for the access.
step2: in that you can access the dashboard, interceptor, proxy, HTTP history, intruder, repeater and etc tools where been used here.
step3: select the HTTP history and also turn on the interceptor then open a browser and enter client web domain name.
step4: After that you will get the access to read the code and also get the information's. like "GET, HOST" we can edit that to check is there any bug are present.
step5: While you are in the interceptor you can click the URL and forward it. login page will be opened in the browser.
step6: while http history you can edit the code to check the bug. and also it can forwarded to the intruder & repeater. 
step7: after forwarding to intruder  you can brute force the domain by using payloads commands to crack the username and password. 
step8: after forwarding to the repeater it can run multiple times to burteforce.
 
HTTP STATUS CODE TO KNOW:
 It is a 3-digit code response through the server  that indicating the outcome of a client request and deliver into a 5 categories.

**1XX category: Informational**
>100 means continue: Server has received request.
>101 means switching protocols: server agrees to switch protocol.
**2XX category: success**
>200 means OK :request succeeded.
>201 means created: request fulfilled ,resulting in a new resources.
>202 means accepted: request accepted for processing but not yet completed.
**3XX category: Redirection**
>304 means Not modified: resource has not changed  since last request
>301 means moved permanently: resource permanently  moved to new URL.
>302 means found: "previously moved temporarily" temporary redirection.
**4XX category: Client Error**
>400 means Bad request: Server cannot process request due to client error.
>401 means Unauthorized: authentication is required and failed/ not provided.
>403 means Forbidden: server refuse to authorize the request.
>404 means Not found: resources not found.
**5XX category: Server Error**
>501 means Not implemented: server does not support the functionality 
>504 means Gateway timeout upstream: server failed to respond in time.

SQL INJECTION BASICS:
What is SQL injection ?
It is a web security vulnerability that allows an attacker to interfere with the queries that an application makes to its database.
What is the impact of a successful SQL injection attack?
A successful SQL injection attack can result in unauthorized access to sensitive data. 
such as, password, credit card details, personal user information.

**hint to remember. in the URL if the equal(=) is present that can possible for the SQL injection to checking process.**
hint to check possible for SQL injection.
['] single quote
['OR 1=1] if that is true server will open. but if it's false it will show server not found.
in SQL the commands are said to be "queries".
