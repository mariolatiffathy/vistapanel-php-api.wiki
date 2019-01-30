```php
<?php
include("vistapanelapi.php"); // Include the library.

$VISTAPANEL_USERNAME = "the username here.";
$VISTAPANEL_PASSWORD = "the password here.";

$vistapanelapi = new vistapanelApi; // Initalize new library session.
$vistapanelapi->cpanel_url = "http://cpanel.byethost.com"; // Set the URL of our VistaPanel. (WITHOUT THE SLASH AT THE END)
$vistapanelapi->Login($VISTAPANEL_USERNAME, $VISTAPANEL_PASSWORD); // Login.

// List the MySQL databases and their PhpMyAdmin links in a HTML table
$databases_array = $vistapanelapi->listDatabases();
echo "<table border='1'>
<tr>
<th>DB name</th>
<th>Login to PhpMyAdmin</th>
</tr>";
foreach( $databases_array as $db => $key ) {
    echo "<tr>";
    echo "<td>" . $db . "</td>";
    echo "<td>" . '<a href="' . $vistapanelapi->getPhpmyadminLink($db) . '">Login Now</a>' . "</td>";
    echo "</tr>";
}
echo "</table>";

$vistapanelapi->Logout(); // logout
?>
```

# Result:
![Result](https://clients.cool/XID.png)