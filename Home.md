Al abrir el programa se van a encontrar un menú con dos opciones: puede elegir jugar al juego o salirse del juego.

![Captura de pantalla (124)](https://user-images.githubusercontent.com/100775699/170692576-16c3f498-0dc3-4ce6-860c-9de3d1dc3d44.png)

Si elige la opción de salir el juego habrá finalizado. Si elige la opción de jugar dará comienzo el juego. Lo primero que se hará será introducir el número de jugadores y los nombres de cada uno. Empieza el juego.

Se situará al jugador o jugadores en una de las plantas de la ETSIDI. Para averiguar cual es se tendrá que resolver una operación matemática que se comprobará si es correcta o no mediante un do-while.

printf("Estas en una de las plantas de la ETSIDI. La primera prueba consistira en adivinar que planta es.\n");

printf("Para ello, resuelve la siguiente operacion matematica: ((34+2*exp(0))/9)-(4*2).\n");

do{
    printf("Resultado: ");
    scanf("%d", &resultado);

}while(resultado != 1);

Una vez se haya adivinado la planta tendrá que dirigirse a la cafetería para conseguir alimento y continuar con el juego. Mediante un acertijo se adivina el nombre de la comida que deberá conseguir como premio. Para resolverlo hemos utilizado un string compare.

Cuando se consigue el alimento, los jugadores tendrán que dirigirse hacia la puerta para salir de la ETSIDI. Pero no será tan fácil porque tendrán que resolver un tercer acertijo que les permita conseguir la llave. Esto se resuelve mediante diferentes preguntas cuyas soluciones se guardan en un vector cadena. En este acertijo, se resuelva correctamente o no, se pasará a la siguiente prueba.

Cuando se sale de la ETSIDI los jugadores tendrán que elegir un medio de transporte mediante un fichero con 3 opciones que se elegirán sin saber cual les ha tocado. Para cada uno de los medios surgirá un problema que se resolverán con un mismo acertijo. Este acertijo se resuelve mediante otro string compare.

Llegan a Atocha, pero debido a un problema técnico las pantallas no funcionan y no se puede ver en que andén está el tren. Por lo que tendrán que adivinar el número respondiendo a un acertijo sobre una película.

Por último, cuando se suben al tren y parece que ya ha terminado el juego, viene un revisor que ha tenido un mal día y hace una serie de preguntas poco comunes a las que los jugadores deben responder. Estas preguntas están formuladas mediante una estructura que recoge los datos de los jugadores

Una vez respondidas las preguntas, el juego ha terminado y el tren arranca en dirección a Guadalajara.
