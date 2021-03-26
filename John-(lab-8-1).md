You have to obtain the /etc/passwd and /etc/shadow file 

use command: unshadow /etc/passwd /etc/shadow > name_of_file

then you can use the command: john name_of_file 
this will attempt to brute force the passwords should only take a few minutes (process doesn't stop)