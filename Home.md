WIKI DEL SCAPE BOOM.

# CONTENIDO DEL TRABAJO Y OBJETIVOS.

El trabajo "SCAPE BOOM" consiste en un scape room virtual en el cual una bomba ha sido activada y entre uno o varios jugadores deberán desactivarla respondiendo una serie de preguntas. Estas preguntas tienen tres niveles de dificultad y, a su vez admiten unos errores máximos dependiendo de ella:

 - Fácil: se podrá tener hasta 4 errores.
 - Media: se podrá tener hasta 2 errores.
 - Difícil: se podrá tener únicamente 1 fallo.

Los objetivos del trabajo eran:

 - Tener varios niveles de dificultad.
 - Que las preguntas puedan ser ampliadas o cambiadas con facilidad.
 - Que pudiesen jugar uno o varios jugadores.
 - Recibir recompensas y penalizaciones.

En el resultado final, podemos ver que se cumplen todos menos el de "recibir recompensas y penalizaciones".

TUTORIAL DE USO

1- En primer lugar aparecerá la pantalla principal presentando en juego.

![](https://github.com/aigora/twE105_2122-pfeb/blob/master/Images/pantalla_principal.png)

2- EN segundo lugar saldrá el menú principal, pidiendo que se seleccione una de las opciones.

![](https://github.com/aigora/twE105_2122-pfeb/blob/master/Images/menu_principal.png)

3- En el caso de seleccionar la opción de instrucciones, estas se mostrarán en la pantalla. Por el contrario, si se selecciona la opción de "registrarme y jugar" se pedirá el numero de jugadores, los nombres y el nombre del grupo.

![](https://github.com/aigora/twE105_2122-pfeb/blob/master/Images/registro.png)

4- Por último, se pedirá la selección de la dificultad y aparecerán las preguntas correspondientes, si se responden correctamente respetando los errores necesarios la bomba se neutralizará con éxito y de lo contrario explotará.

![](https://github.com/aigora/twE105_2122-pfeb/blob/master/Images/seleccion_dificultad.png)

EXPLICACIÓN DEL CÓDIGO (de arriba a abajo)

En primer lugar tenemos la estructura "datos" en la cual almacenamos los datos de los jugadores.

```
typedef struct
{
	char nombre[50];
	char apellido1[50];
	char apellido2[50];
} datos;
````

A continuación vemos las siguientes funciones:

`void instrucciones()` la cual es usada para imprimir las instrucciones del juego.

`int printDificultad()` cuya finalidad es imprimir los niveles de dificultad.

`int preguntas(int dificultad, char *ng, int *fallos)` la cual es la más compleja y sire para imprimir los ficheros de las preguntas, comprobar si las respuestas son correctas, sumar los fallos y en caso de superar los permitidos detonar la bomba y, por último para dejar más limpio el main.


Para abrir y mostrar el contenido de los ficheros, ya sea de la pantalla principal, las preguntas, la nuetralización o desactivación, ha sido empleado el siguiente proceso.
```
f = fopen("BOMABA.txt", "r");
	if (f == NULL)
	{
		printf("No se he podido abrir el fichero\n");
	}
	while (!feof(f))
	{
		fgets(aux2, 100, f);
		printf("%s", aux2);
	}
```
Para ver si es la respuesta es correcta o no
```
if (buffer[0] != solus[j])
		{
			(*fallos)++;
			if ((*fallos) >= max_fallos)
			{
				fclose(f);
```