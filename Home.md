# Estructura del Proyecto

El proyecto consta de un back-end realizado en google Drive, el front está construido con el framework boostrap y php.


## Back-end:

La estructura es simple, es una tabla con las variables, para evitar errores se recomienda agregar 
nuevas variables al final del documento. La actualización tarda uno 10 min, 
.Tambien es recomendable utilizar una fila para ver el indece del vector, 
el cuál es necesario para que al programa php no se pierda.

## Front-end:

La estructura de los archivos es :

### Index.php : 
En este archivo se toma el usuario y password, se pasán por una función php hash('WHIRLPOOL', $p),
la cuál compara su resultado con la el back-end en Drive, así da a acceso al sistema. En este archivo también se definen 
las variable que se leerán desde el back end ($a = array( "c"=>$data[0],
        "i"=>$data[1]...)). Por ende al crear una nueva variable desde el drive, esta debe definirse en este arreglo con el 
        indice que corresponda según la tabla excel en el drive.

### info-sucursal-azul.php: 
En este archivo se encuentra la información del perfil azul,
es el archivo inicial desde donde se controla el contenido del perfil.
Lo mismo ocurre para los perfiles morado, rojo, verde y naranjo (info-sucursal-morado.php: 
,info-sucursal-naranja.php ,info-sucursal-rojo.php ,info-sucursal-verde.php )

### galeria1.html: 
Este archivo es llamo como un iframe desde los perfiles info-sucursal*,
por ende su modificación es independiente de los otros módulos.

![](https://s3-sa-east-1.amazonaws.com/patoradio/imagenArchivos.png)

