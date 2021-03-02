### Initializing Database
msfdb init

### Open the console

msfconsle 

### Creating workspace

workspace -a <workspaceName>

workspace - allows you to view current workspaces

workspace <NameOfWorkspace> - switched to the named workspace

### db_import

the above command will allow you to save the open ports that came as a result of a Nmap scan

### Using auxiliary/scanner

to access this use command: use auxiliary/scanner

two use command that incorporate this are:

use auxiliary/scanner/mysql/mysql_login (for brute forcing logins for MySQL)

use auiliary/scanner/ssh/ssh_login (for brute forcing ssh logins)

once here use "show options" for help

you can change the variable with "set <NameOfVariable> <value>"

hint: if you are having trouble trying setting some of the variables from false to true.



