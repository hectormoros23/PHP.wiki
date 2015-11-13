Welcome to the PHP wiki!

// Redireccion a otro fichero php

<?php

	if ($_POST['[nombre]'])
        {
		header('Location:(nombre_fichero).php');
	}
	
	else
        {
		header('Location:(nombre fichero).php');
	}	
?>

// Ejemplo Formulario

//<form action="resumen_alquiler.php" method="post">

//<h4>Nombre y Apellido<input type="text" name="nombre" required="required"> <input type="text" //name="apellido" required="required">  </h4>

//<h4> DNI <input type="text" name="DNI" required="required"></h4>

//<h4> Fecha de Nacimiento <input type="date" name="fechanac" required="required"></h4>

//<h4> Años con el carnet de conducir <input type="number" name="numCarnet"  value="0" required="required"></h4>

//<h4>Elige el numero de puertas:</h4>
//<select name="puertas">
//<option value="3">3 puertas</option>
//<option value="5"selected="selected">5 puertas</option>		
//</select>

/*
	
<h4>Escoge el tipo de coche</h4>
<input type="radio" name="radio1" value="Compacto" required="required">Compacto</br>
<input type="radio" name="radio1" value="Familiar" required="required">Familiar</br>	
<input type="radio" name="radio1" value="Superior" required="required">Superior</br>

<h4> Dias de alquiler <input type="number" name="diasAlquiler" min="1" max="7"  value="2"></h4>

<h4>Escoge los extras</h4>

<input type="checkbox" name="opciones[]" value="Aire acondicionado"/>Aire acondicionado</br>
<input type="checkbox" name="opciones[]" value="GPS"/>GPS</br>
<input type="checkbox" name="opciones[]" value="Seguro"/>Seguro</br>	
<input type="checkbox" name="opciones[]" value="Cadenas para la nieve"/>Cadenas para la nieve</br>

</br></br> <input type="submit" name="enviar" value="Enviar"> <input type="reset" name="limpiar" value="Borrar datos del formulario">

</form>


// Mostrar Datos del formulario anteriormente introducido

<?php 

$incremento = 0;
$extra = 0;
$letraDNI = $_POST['DNI'];
$letraDNI = $letraDNI[8];
$numero = $_POST['DNI'];
//TEXT
 echo "Nombre y Apellido del cliente: " .  $_POST['nombre'] . " " .$_POST['apellido']."</br>";
 echo "DNI:" . $_POST['DNI']."</br>";
 
 //FECHA	
 echo "Fecha de nacimiento " . $_POST['fechanac']."</br>";
 
 //NUMBER
 echo "Años con el carnet de conducir " . $_POST['numCarnet']."</br>";
 
 //OPTION
for ($i=0;$i<count($_POST['puertas']);$i++)    
{     
	echo "<br> El numero de puertas elegidas es " . $_POST['puertas'] ."</br>" ;   

		
}

//RADIO

	if (isset($_POST['radio1'])) {
		echo "El tipo de coche elegido es " .$_POST['radio1']. "</br>";
	}
	
	
	
//NUMBER

 echo "Dias de alquiler " . $_POST['diasAlquiler']."</br>";
 
 // OPTION MULTIPLE
 

	
	$count = 0;
   $opciones = $_POST['opciones'];
   $count = count($opciones);
   echo"Los extras son";
	if ($count!=0)
	{	
		
		 
		for ($i = 0; $i < $count; $i++) {
			echo " " . $opciones[$i];}	
	}

// Calcular edad de un persona

date_default_timezone_set('Europe/Madrid');

	$diaNaci=date("j", strtotime($_POST['fechanac'])); 
	$mesNaci=date("n", strtotime($_POST['fechanac'])); 
	$anoNaci=date("Y", strtotime($_POST['fechanac']));

	$diaActual =date("d"); 
	$mesActual =date("m"); 
	$anoActual =date("Y");

	$ano_diferencia  =   $anoActual - $anoNaci;
	$mes_diferencia =  $mesActual - $mesNaci;
	$dia_diferencia   = $diaActual - $diaNaci;  
	if ($dia_diferencia < 0 || $mes_diferencia < 0){
		$ano_diferencia--;
*/
}

