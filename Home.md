Al abrir el programa se van a encontrar un menú con dos opciones: puede elegir jugar al juego o salirse del juego. 

![Captura de pantalla (124)](https://user-images.githubusercontent.com/100775699/170692576-16c3f498-0dc3-4ce6-860c-9de3d1dc3d44.png)

Este menú se ha programado utilizando un switch-case. Si elige la opción de salir el juego habrá finalizado. Si elige la opción de jugar dará comienzo el juego. Lo primero que se hará será introducir el número de jugadores y los nombres de cada uno. Empieza el juego.

```
printf("Elige la opcion deseada:\n");
printf("J - Jugar:\n");
printf("S - Salir\n");
scanf("%c", &opcion);
switch(opcion) {
    case 'J':
    case 'j':
        printf("Estas listo?\n");
        printf("Indica el numero de jugadores:\n");
        scanf("%d", &contador);
        for(i=0;i<contador;i++){
            printf("Introduce el nombre del jugador %d:\n", i+1);
            scanf("%s", persona[i].nombre);
            }
        printf("Empieza el juego\n\n");
        break;

    case 'S':
    case 's':
        printf("Fin del juego\n");
        return 0;

}
´´´

Se situará al jugador o jugadores en una de las plantas de la ETSIDI. Para averiguar cual es se tendrá que resolver una operación matemática que se comprobará si es correcta o no mediante un do-while.

```
printf("Estas en una de las plantas de la ETSIDI. La primera prueba consistira en adivinar que planta es.\n");

printf("Para ello, resuelve la siguiente operacion matematica: ((34+2*exp(0))/9)-(4*2).\n");

do{
    printf("Resultado: ");
    scanf("%d", &resultado);

}while(resultado != 1);
```

Una vez se haya adivinado la planta tendrá que dirigirse a la cafetería para conseguir alimento y continuar con el juego. Mediante un acertijo se adivina el nombre de la comida que deberá conseguir como premio. Para resolverlo hemos utilizado un string compare.

```
do {
    fflush(stdin);
    printf("Respuesta: ");
    gets(respuesta);
    comparacion = strcmp("manzana", respuesta);


} while (comparacion != 0);
```

Para conseguir dicho alimento se debe introducir el precio sin IVA para pagarlo con IVA.

```
do {
        printf("Para conseguir la manzana se debe pagar con el IVA incluido. En el cartel pone que el precio de la manzana es de 0'20€.\n");
        printf("Introducir el valor de la manzana para saber cuanto vale con IVA: ");
        scanf("%f", &precio);
        if (precio > 0) {
            iva_perct = 0.21;

            printf("El precio de %f euros con IVA es: %f euros\n", precio, precio_con_iva(precio, iva_perct));
        }
    } while (precio < 0);
```

Cuando se consigue el alimento, los jugadores tendrán que dirigirse hacia la puerta para salir de la ETSIDI. Pero no será tan fácil porque tendrán que resolver un tercer acertijo que les permita conseguir la llave. Esto se resuelve mediante diferentes preguntas cuyas soluciones se guardan en un vector cadena. En este acertijo, se resuelva correctamente o no, se pasará a la siguiente prueba.

```
printf("Palabra 1: introducir una palabra cuya primera letra sea la L.\n");
gets(palabra);

if (palabra[0] == 'l') {
    printf("Muy bien! Seguimos.\n");
} else {
    printf("Fatal! Bueno... continuamos.\n");
}

printf("Palabra 2: introducir una palabra cuya segunda letra sea la L.\n");
gets(palabra);

if (palabra[1] == 'l') {
    printf("Muy bien! Seguimos.\n");
} else {
    printf("Fatal! Bueno... continuamos.\n");
}

[...]

printf("Palabra 5: introducir una palabra cuya quinta letra sea la E.\n");
gets(palabra);

if (palabra[4] == 'e') {
    printf("Muy bien! Seguimos.\n");
} else {
    printf("Fatal! Bueno... continuamos.\n");
```

Cuando se sale de la ETSIDI los jugadores tendrán que elegir un medio de transporte mediante un fichero con 3 opciones que se elegirán sin saber cual les ha tocado. 

![Captura de pantalla (130)](https://user-images.githubusercontent.com/100775699/170696059-091399a0-c5c3-462c-936e-0b5b7672827f.png)

```
pfichero = fopen("Transporte.txt", "r");
    if (pfichero == NULL){
        printf("Error en la apertura del fichero\n");
        return 0;
    }
```

Para cada uno de los medios surgirá un problema que se resolverán con un mismo acertijo. 
```
switch(eleccion) {
    case 'A':
        printf("Has elegido la opcion de ir andando.Pero... Que lastima, te has tropezado\n");
        break;

    case 'B':
        printf("Has elegido la opcion de ir en bus.Pero... No me lo puedo creer, el bus no llega\n");
        break;

    case 'C':
        printf("Has elegido la opcion de ir en tren.Pero... No me lo puedo creer, ha habido una averia\n");
}
```

Este acertijo se resuelve mediante otro string compare.

```
do {
    fflush(stdin);
    printf("Donna Loli, una vecina de mi abuela, pregunta a donde lleva el bus C03.\nPista: la plaza tiene nombre de Diosa y es donde el Real Madrid celebra sus victorias.\nSugerencia: mirar la app de buses.\n");
    scanf("%s", answer);

    comparacion = strcmp("cibeles", respuesta);
    printf("Si la respuesta no ha sido 'Cibeles' dejame decirte que falta cultura en mitologia y en futbol\n");



} while (compar= 0);
```

Llegan a Atocha, pero debido a un problema técnico las pantallas no funcionan y no se puede ver en que andén está el tren. Por lo que tendrán que adivinar el número respondiendo a un acertijo sobre una película.

```
printf("Muy bien por ayudar a Loli. Has llegado a Atocha.\nDebido a un problema tecnico las pantallas no funcionan y no se pueden ver los andenes de los trenes.\n Habra que resolver un ultimo acertijo para saber cual es el anden correcto.\n");
printf("El numero correspondiente al anden es uno de los tres que compone el anden de Harry Potter, y sin querer ya te lo he dicho.\n");
scanf("%d", &numanden);
if (numanden == 3){
    printf("Genial, es el anden 3. Dirigete hacia el anden 3 y espera hasta que llegue el tren\n");
}else {
    printf("Bueno bueno, no me lo puedo creer, el anden correcto es el 3... Dirigete hacia el anden 3 y espera a que llegue el tren\n");
    }
```

Por último, cuando se suben al tren y parece que ya ha terminado el juego, viene un revisor que ha tenido un mal día y hace una serie de preguntas poco comunes a las que los jugadores deben responder. Estas preguntas están formuladas mediante una estructura que recoge los datos de los jugadores.

```
struct TDatos {
    char nombre[50];
    char apellido[50];
    int edad;
    char signoZodiaco[50];
    char heladoFav[50];
    char legumbreFav[50];
    char superFav[50];
    char estilo[50];
    int numFav;
};

```

![Captura de pantalla (133)](https://user-images.githubusercontent.com/100775699/170697757-7ce8d1a4-f8d5-4094-9a6a-d2c94c30dd3b.png)


Una vez respondidas las preguntas, el juego ha terminado y el tren arranca en dirección a Guadalajara.
