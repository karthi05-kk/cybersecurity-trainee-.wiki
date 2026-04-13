SQL INJECTION TYPES:
=>Authentication based on sql injection :it will works inside the login page [example: 'OR 1=1--
=>Union based SQL injection: inside the URL parameters checking whether the url is vulnerability or not y using[' single quote] at end of the url. after entering it will show the internal server error.so it is vulnerability.
=>payload for finding the column: [' ORDER BY 1--] it is used to find the table of columns in URL. we will be checking until the code indicates the internal server error. [by increasing the values in the command]. this process is called union based column finding.
=>Error based SQL injection: if the page indicates error by using the single quote so it will be SQL STATE or SQL SYNTAX.

Cross fit scripting.
two types->high level vulnerability
         ->self based reflected
self based vulnerability:
it is only used for information types. In URL the payload will not reflect. it will not get any rewards from the client.
Reflected: It is a high level vulnerability. while the reflected command is used it will pop up in the respected site so it is bug as well as it is a vulnerability. it will get rewards from the client.
