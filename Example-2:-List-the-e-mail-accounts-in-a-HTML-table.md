```php
<?php
include("vistapanelapi.php");
$VISTAPANEL_USERNAME = "the username here.";
$VISTAPANEL_PASSWORD = "the password here.";

$vistapanelapi = new vistapanelApi; // Initalize new library session.
$vistapanelapi->cpanel_url = "http://cpanel.byethost.com"; // Set the URL of our VistaPanel. (WITHOUT THE SLASH AT THE END)
$vistapanelapi->Login($VISTAPANEL_USERNAME, $VISTAPANEL_PASSWORD); // Login.

// List the MySQL databases and their PhpMyAdmin links in a HTML table
$emailaccounts_array = $vistapanelapi->listEmailAccounts();
echo "<table border='1'>
<tr>
<th>E-mail Address</th>
</tr>";
foreach( $emailaccounts_array as $email => $key ) {
    echo "<tr>";
    echo "<td>" . $email . "</td>";
    echo "</tr>";
}
echo "</table>";
?>
```


# Result:
![Result](https://clients.cool/b1S.png)