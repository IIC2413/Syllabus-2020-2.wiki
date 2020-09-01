Durante las entregas 2,3 y 5 ustedes deberán utilizar PHP. A continuación se les presenta un ejemplo de como se puede conectar un archivo php con la base de datos del servidor.

## Ejemplo

`index.php`

```bash
<?php
  $user = 'grupoXX';
  $password = 'grupoXX';
  $databaseName = 'grupoXX';
  $db = new PDO("pgsql:dbname=$databaseName;host=localhost;port=5432;user=$user;password=$password");

  $query_string = "SELECT * FROM tabla;";
  $query = $db -> prepare($query_string);
  $query -> execute();
  $result = $query -> fetchAll();
?>

<table>
  <tr>
    <th>ID</th>
    <th>Nombre</th>
    <th>Altura</th>
  </tr>
  
  <?php
    foreach ($result as $r) {
      echo "<tr><td>$r[0]</td><</tr>";
    }
  ?>
</table>
```