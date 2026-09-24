# Juego de Cartas

## Descripción

Proyecto académico desarrollado en C++ utilizando programación orientada a objetos.

## Clases principales

### Carta

Representa las cartas mediante un número y un color.

### Jugador

Administra el nombre, las cartas de la mano, las cartas ganadas y los puntos.

### Mazo

Crea, mezcla y administra las cartas disponibles.

### Juego

Controla las rondas, condiciones, ganadores, puntajes y el guardado y carga de partidas.

## Reglas

El mazo contiene 32 cartas: números del 1 al 16, cada uno con color rojo y azul.

Cada jugador inicia con 4 cartas.

Las condiciones de cada ronda pueden ser:

- Azul más bajo
- Azul más alto
- Rojo más bajo
- Rojo más alto

El ganador de la ronda recibe las cartas jugadas y obtiene como puntos la suma de los números de esas cartas.

## Guardado y carga

El juego permite guardar y cargar una partida mediante serialización utilizando un archivo binario.

## Tecnologías

- C++
- Programación Orientada a Objetos
- Git
- GitHub
- Archivos binarios