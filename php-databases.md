<?php 

$servidor = "localhost";
$usuario = "marcadores";
$pass = "marcadores";
$basedatos = "marcadores";

/**
*conectar a la base de datos
*/
$conexion = mysql_connect($servidor,$usuario,$pass);
//Si la conexión fallara
if (!$conexion){
	die ('No he podido conetar: '.mysql_error());
}


// //preparo peticion de datos para crear una tabla en la base de datos
// mysql_select_db($basedatos,$conexion);
// $sql = "CREATE TABLE Agenda
// (
// personaID int NOT NULL AUTO_INCREMENT,
// PRIMARY KEY(personaID),	
// Nombre varchar (15),
// Apellido varchar (15),
// Edad int,
// Telefono int
// )";

// //Ejecuto la peticion
// mysql_query($sql,$conexion);

//Introducción de datos en la tabla Agenda
mysql_select_db($basedatos, $conexion);

mysql_query("INSERT INTO Agenda (Nombre, Apellido, Edad, Telefono)
VALUES ('Maria','Garcia',33,'635984215')");

mysql_query("INSERT INTO Agenda (Nombre, Apellido, Edad, Telefono)
VALUES ('Eduard','Tormo',35,'636912354')");


//finalizar la conexion a la base de datos
mysql_close($conexion);

//creando una nueva base de datos (primerabase o nombre que queramos)
function creadatabase($nombre){
	if (mysql_query("CREATE DATABASE". $nombredb , $conexion)){
		echo "Se ha creado la base de datos";
	}
	else{
		echo "No se ha podido crear la base de datos  ". mysql_error();
	}
}


?>
