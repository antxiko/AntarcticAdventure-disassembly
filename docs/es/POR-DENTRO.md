# Por dentro

## Empezar

### Lo que hace falta

`pasmo` y `z80dasm` para ensamblar y desensamblar, y Python 3 para las
herramientas.

El cartucho no se distribuye con este repositorio, solo el trabajo de
documentación, así que hace falta tu propia copia con el nombre
`antarctic.rom` en la raíz del proyecto. Son 16384 bytes exactos y tiene que
dar este sha256:

    a33f9298bf6f740ebe8d88bdc8ed75c855404d804e07679d6c2f2ad00dc3c452

Si el tuyo no da eso, es otra versión y el listado no reensamblará. `make
comprueba` te lo dice en una línea.

### Las órdenes

```sh
make          # traza, genera el listado y lo comprueba todo
make verify   # solo la prueba de fuego: ¿vuelve a salir el cartucho?
make graficos # descomprime los dibujos y los saca a PNG
```

`make` a secas hace el ciclo entero y falla si algo no cuadra: si el listado
deja de reproducir el cartucho byte a byte, si el trazador se ha metido en una
zona declarada como datos, o si un punto de entrada cae dentro de esa zona.

### La prueba que decide

Lo único que convierte un desensamblado en algo fiable es que vuelva a dar el
original. Aquí eso es `make verify`, y lo que hace es ensamblar el listado
publicado y comparar el sha256 con el del cartucho:

    ensamblado : 16384 bytes  a33f9298...dc3c452
    original   : 16384 bytes  a33f9298...dc3c452
    OK: reproducible byte a byte

Mientras esa línea salga, ni un comentario de este repositorio puede haberse
comido un byte por el camino.

### Sin el cartucho

Se puede leer igualmente el listado de `src/jap2/antarctic.asm` y las notas, que es
donde está de verdad el trabajo: 394 rutinas con nombre, 713 comentarios
anclados a su dirección y 63 rangos de datos con su explicación al lado.

### Cómo está organizado

El listado **no se toca a mano**. Se genera, y lo gobiernan tres ficheros:

| | |
|---|---|
| `src/jap2/antarctic.entries` | los puntos de entrada: por dónde empieza a trazar |
| `src/jap2/antarctic.nocode` | las zonas que NO son código, y por qué se sabe |
| `src/jap2/antarctic.notes` | los nombres, los comentarios y los rangos de datos |

De ahí sale `src/jap2/antarctic.asm`. Si quieres cambiar un comentario o bautizar
una rutina, va en el `.notes`, anclado a su dirección; así el comentario
sobrevive a un retrazado y nunca se despega de la instrucción que explica.

Esa separación es justo lo que evita que el listado y su comprobación se
distancien con el tiempo, porque el fichero que se publica es el mismo que se
verifica.

#### Como salen los bloques de datos

Cada rango de datos declarado en el `.notes` sale como un bloque aparte: su
cabecera diciendo para que sirve, su etiqueta y el volcado alineado a su primer
byte, de modo que se ve de un golpe donde acaba una tabla y empieza la
siguiente. Una linea opcional le da al bloque la anchura de fila de su
estructura real -dos bytes por fase, ocho por lista, `defw` si es una tabla de
punteros- y cuando un puntero cae en un bloque
que tiene nombre, ese nombre se escribe al lado.

### Las herramientas

En `tools/` está todo lo que hace falta, y cada una lleva escrito en su
cabecera qué hace y por qué se hizo así:

| | |
|---|---|
| `z80trace.py` | sigue el flujo desde los puntos de entrada |
| `mkasm.py` | monta el listado con las notas ancladas |
| `descomprime.py` | el descompresor del juego, reimplementado |
| `refs.py` | qué instrucciones apuntan a un rango, sin inventarse punteros |
| `render_tiles.py` | dibuja las casillas y los sprites desde la VRAM |
| `render_banderas.py` | las banderas de las diez paradas |
| `render_decorados.py` | los decorados, con el intérprete del propio juego |
| `render_pista.py` | los siete obstáculos, montados paso a paso |
| `render_foca.py` | la foca que sale de los agujeros, fotograma a fotograma |
| `render_pinguino.py` | las diez posturas del pingüino, en su color |

## El cartucho

Son 16384 bytes, y ya está. No hay cargador, ni bloques, ni nada que esperar:
el MSX mapea el cartucho en 0x4000-0x7FFF y lo que hay ahí es lo que hay para
siempre. Eso hace el reparto de bytes mucho más limpio de lo que suele ser,
porque no hay dos cosas distintas ocupando la misma dirección en momentos
distintos: una sola foto de la memoria, sin solapes.

### Por dónde entra

Los primeros dieciséis bytes son la cabecera que lee la BIOS:

    41 42 10 40 00 00 00 00 00 00 00 00 00 00 00 00
    'A' 'B'  \_ INIT = 0x4010

Las dos letras son la firma que le dice a la máquina que ahí hay un cartucho
ejecutable, y detrás van cuatro vectores de dos bytes. Solo el primero está
puesto: los otros tres —los que servirían para añadir instrucciones al BASIC o
para declarar un dispositivo— están a cero. Este cartucho es un juego y nada
más.

Así que la BIOS termina de arrancar la máquina y llama a 0x4010. Y de ahí ya no
se vuelve.

### Lo que hace el arranque

Poco, y muy medido:

- apaga las interrupciones y rellena de `ret` los 512 bytes de ganchos de la
  BIOS, para que ninguno haga nada;
- engancha el suyo en el gancho del temporizador, que es el que la BIOS llama
  en cada retrazado de pantalla;
- pone la pila en 0xE400 y borra los 2 KB que hay justo encima, que es donde va
  a vivir todo el estado del juego;
- escribe los registros del chip gráfico, calla el chip de sonido y deja la
  memoria de vídeo a cero;
- y se mete en un bucle vacío de dos bytes.

Ese bucle vacío es el programa principal. **A partir de ahí el juego entero
corre dentro de la interrupción**, cincuenta o sesenta veces por segundo, y el
hilo que arrancó la máquina no vuelve a hacer nada nunca.

### Dónde vive el estado

En el cartucho no hay ni una variable, porque es ROM. Todo lo que el juego
apunta vive en la RAM del MSX a partir de 0xE000, y por eso el listado está
lleno de direcciones que empiezan por 0xE0: no son datos del cartucho, son
variables.

Las que más se leen:

| | |
|---|---|
| 0xE000 | el estado del juego, de 0 a 15 |
| 0xE001 | el paso dentro de ese estado |
| 0xE003 | el contador de fotogramas, que hace de reloj para todo |
| 0xE005 | el cerrojo que impide que la interrupción se pise a sí misma |
| 0xE009 | lo que se está pulsando, y en 0xE008 lo del fotograma anterior |
| 0xE040 | el récord, y en 0xE043 el marcador |
| 0xE078 | los cuatro sprites del pingüino |
| 0xE100 | la velocidad |
| 0xE112 | las fichas de los obstáculos |

### La pantalla, puesta del revés

El juego no se conforma con lo que deja la BIOS: escribe él mismo los ocho
registros del chip gráfico, con una tabla de ocho bytes que lleva dentro. Y el
reparto que le sale es el contrario del habitual.

| | |
|---|---|
| 0x0000 | los colores |
| 0x1800 | los patrones de sprite |
| 0x2000 | los patrones |
| 0x3800 | la tabla de nombres |
| 0x3B00 | los atributos de sprite |

Lo normal es tener los patrones abajo y los colores arriba; aquí es al revés, y
eso importa más de lo que parece, porque dibujar el cartucho con las bases
cambiadas **no da un error**: da una imagen, y encima convincente, porque una
tabla de colores leída como dibujo tiene toda la pinta de un dibujo. Por eso
las herramientas de este repositorio sacan las bases de los registros que
escribe el juego, y no de una constante puesta a mano.

El modo es el gráfico de 256x192 con sprites de 16x16 sin ampliar, y el borde
queda en azul oscuro.

### Los tres bancos, y las dieciséis casillas de color liso

En este modo la pantalla se parte en tres tercios y cada uno tiene su propio
juego de 256 dibujos. El cartucho monta los tres iguales de salida: la misma
tipografía y los mismos gráficos escritos tres veces, 1792 bytes de dibujo y
otros 1792 de color en cada tercio.

Y hay un detalle que se paga solo: **las dieciséis primeras casillas de cada
tercio son cuadrados de color liso**, una por color de la paleta. Se montan a
mano, sin comprimir, escribiendo el número de color repetido ocho veces. Con
eso, pintar el cielo o el hielo no cuesta ningún dibujo: se rellena la fila con
la casilla del color que toque.

### Y todo lo demás va comprimido

Ni un gráfico está en crudo. Hay un descompresor de 61 bytes que lee un formato
de los que se entienden a la primera —un byte dice si lo que viene se repite
tantas veces o si son tantos bytes tal cual— y cuatro puertas distintas para
entrar en él según de dónde tenga que sacar el destino, o según si hay que
espejar el dibujo por el camino.

De los 16 KB del cartucho, 10437 bytes son datos y 5947 son código.

### El reparto completo

Ni un byte sin dueño. Esto es lo que hay, de arriba abajo:

| | |
|---|---|
| 0x4000-0x4010 | la cabecera |
| 0x4010-0x44DF | arranque, interrupción, mandos y máquina de estados |
| 0x44DF-0x4787 | vídeo, cadenas, descompresor y marcador |
| 0x4787-0x4843 | las tablas de decorado por fase |
| 0x4843-0x4A01 | el rótulo, el acceso a la memoria de vídeo y el mapa |
| 0x4A01-0x4B01 | el dibujo del mapa, el recorrido y las diez fases |
| 0x4B01-0x53E1 | el pingüino, los choques, la pista y los obstáculos |
| 0x53E1-0x55D9 | las curvas y los siete horizontes |
| 0x55D9-0x5839 | los nombres de las bases, las banderas y los rótulos |
| 0x5839-0x588A | la pantalla de título y la grabación de la demo |
| 0x588A-0x6BE9 | la tipografía y todos los dibujos, comprimidos |
| 0x6BE9-0x7241 | los 92 trozos con los que se montan los obstáculos |
| 0x7241-0x7519 | el árbol de decorados |
| 0x7519-0x78C1 | la meta, el pez, la velocidad y los sprites de fondo |
| 0x78C1-0x79C9 | los fotogramas del bicho de los agujeros |
| 0x79C9-0x7B37 | el reproductor de sonido |
| 0x7B37-0x7EB7 | las notas, las duraciones y los flujos de sonido |
| 0x7EB7-0x8000 | el relleno hasta los 16 KB |

## El código

### Todo pasa dentro de la interrupción

El programa principal de este juego son dos bytes: un salto a sí mismo. Lo de
verdad ocurre en el gancho del temporizador, que la BIOS llama en cada
retrazado de pantalla, y que hace tres cosas en este orden: atiende el sonido,
mueve al pingüino y el reloj, y da **un paso** de la máquina de estados.

Ese tercer paso puede durar más de un fotograma, así que va protegido por un
cerrojo. Si la vuelta anterior sigue trabajando, esta se salta el paso entero y
se va por la puerta de al lado, en vez de reentrar. El fotograma se pierde y no
pasa nada.

### La máquina de estados

Un byte dice en qué estado está el juego —de 0 a 15— y otro en qué paso dentro
de ese estado. En cada fotograma se ejecuta el paso que toque y ya está. Los
dieciséis destinos son:

| | | | |
|---|---|---|---|
| 0 | parado | 8 | el menú de mando |
| 1 | arranca la presentación | 9 | prepara la fase |
| 2 | sube el logotipo | 10 | entra en la fase |
| 3 | espera | 11 | **la partida** |
| 4 | dibuja el rótulo | 12 | se acabó el tiempo |
| 5 | espera | 13 | fin de partida |
| 6 | cortinilla | 14 | la meta |
| 7 | la demo | 15 | el mapa de la Antártida |

Y el camino normal es: presentación, demo, menú, preparar, mapa, entrar, jugar,
meta, y vuelta a preparar la siguiente. Si se acaba el reloj, en cambio, se sale
por el 12 y el 13 y se vuelve a la demo.

Lo que hace que esto se lea bien son seis rutinas encadenadas que sirven de
salida. Cada una hace lo suyo y **cae en la siguiente**, de más a menos: las
tres de arriba pasan al estado siguiente y ponen el paso a cero, las tres de
abajo solo pasan al paso siguiente, y las que llevan espera dejan puesto un
contador antes de caer. Con eso, casi todos los pasos del juego terminan en un
salto de tres letras.

### El despachador, con la tabla metida detrás del CALL

El corazón de todo esto son diez bytes:

```asm
DESPACHA:
    add a,a           ; el índice, por dos
    pop hl            ; ...y esto NO es un dato de la pila
    call SUMA_A_HL
    ld e,(hl)
    inc hl
    ld d,(hl)
    ex de,hl
    jp (hl)
```

El `pop hl` no recoge nada que nadie haya empujado: recoge **la dirección de
retorno**, que es justo el byte siguiente al `call`. Y ahí es donde está la
tabla. O sea que quien llama escribe la tabla pegada detrás de la llamada, y el
despachador la encuentra sin que nadie se la pase.

Es elegante y tiene un efecto lateral incómodo: un trazador que siga el flujo se
mete de cabeza en la tabla y lee punteros como si fueran instrucciones. Por eso
las seis tablas de este cartucho están declaradas a mano.

Lo bueno es que se delimitan solas. La última palabra de cada tabla acaba
**exactamente** en el byte donde empieza su primer destino, así que solo hay un
tamaño posible: se prueba con N entradas y solo una N cierra. Las seis cierran,
y entre todas dan 42 destinos.

Hay además un segundo despachador que funciona de otra manera. En vez de
indexar direcciones, indexa **código**: cuatro trozos de exactamente cuatro
bytes, colocados para que el índice caiga clavado en uno de ellos. Sirve para
los cuatro movimientos con los que se traza el recorrido en el mapa.

### Los mandos, y tres sitios de donde salen

Lo que se está pulsando acaba siempre en el mismo byte, con el mismo formato:
cuatro direcciones y dos botones. Pero puede venir de tres sitios distintos, y
lo decide un solo byte de banderas: del joystick por el chip de sonido, del
teclado leyendo dos filas de la matriz y recolocando los bits, o **de una
grabación que va dentro del cartucho**, que es lo que mueve la demo.

Como las tres fuentes acaban en el mismo sitio y con la misma forma, el resto
del juego no tiene ni idea de cuál de ellas está usando.

### El pingüino son cuatro sprites

Un sprite de este MSX es de 16x16, así que el pingüino se monta con cuatro
puestos en cuadro: 32x32 píxeles. Solo se lleva la cuenta de la posición del
primero, y las otras tres salen de sumarle dieciséis a lo alto, a lo ancho o a
las dos cosas.

Las posturas viven en una tabla de diez, cuatro bytes cada una, que son los
cuatro dibujos que le tocan a cada sprite. Cambiar de postura es copiar cuatro
bytes salteados.

Andar son tres posturas que rotan cada ocho fotogramas. Saltar son once pasos,
uno cada cuatro, con una curva de doce correcciones que sube al pingüino cuatro
píxeles y lo vuelve a bajar; y si el botón se pulsó con una dirección metida,
además se mueve al doble de velocidad hacia ese lado. Caerse son veintiún pasos
con su propia curva y su propia tabla de rodadas.

### Los obstáculos son fichas de seis bytes

Hay sitio para cuatro obstáculos a la vez, y para cinco a partir de la quinta
fase. Cada uno ocupa una ficha:

| | |
|---|---|
| +0 | en qué paso va, de 1 a 15; con 0 la ficha está libre |
| +1 | el tipo, de 0 a 6 |
| +2 | puntero al trozo de dibujo que toca ahora |
| +4 | puntero a los cuatro bytes con los que se mira el choque |

Y lo interesante es el puntero de dibujo, porque **avanza solo**. Los 92 trozos
que hay entre 0x6BE9 y 0x7241 no son pantallas: cada uno pone entre una y seis
casillas, o sea que son incrementos. La ficha ejecuta el trozo que le toca,
guarda por dónde se quedó, y en el paso siguiente sigue por ahí. Acumulados, lo
que se ve es el obstáculo acercándose.

Que esa es exactamente la lectura buena se comprueba solo: si se encadenan los
quince pasos de los siete tipos, las siete cadenas **embaldosan la zona entera
sin dejar ni un byte suelto**, y cada una acaba justo donde empieza la
siguiente.

### Dibujar es ejecutar

Los decorados de los bordes y los trozos de pista están escritos en un pequeño
lenguaje, y hay un intérprete de 45 bytes que lo ejecuta. Un byte dice en qué
columna y en qué tercio se empieza, y luego, por cada fila, un desplazamiento
y las casillas que se escriben seguidas; un byte alto cierra la fila y abre la
siguiente, y un cero cierra el bloque.

Con eso, los decorados de los lados salen de un árbol de dos niveles —cuatro
grupos de cuatro— y los dieciséis bloques que cuelgan de él embaldosan su zona
sin dejar hueco.

### La pista se mueve sin mover un solo píxel

La fila del horizonte no se dibuja directamente en la pantalla. Se compone en
memoria: 32 casillas, con dos bytes delante que dicen a qué sitio de la
pantalla van y un byte detrás que cierra. Cuando la pista tiene que torcerse,
lo que se hace es **rotar esa fila** con una sola instrucción de copia en
bloque, hacia un lado o hacia el otro, y volver a mandarla.

La curva que toca en cada momento sale de una tabla de nibbles, dos curvas por
byte, y hay siete dibujos de horizonte distintos —recto, torcido a un lado,
torcido al otro, y los cuatro de la llegada a la base— que se eligen con un
índice.

### El sonido: el número es la prioridad

Tres canales, uno por voz del chip, con diez bytes de estado cada uno. Para
pedir un sonido se le pasa un número, y ese número hace dos cosas a la vez:
dice qué flujo suena y **cuánto manda**. Si lo que ya está sonando tiene un
número mayor, la petición se cae ahí mismo sin hacer nada.

Y el número dice además cuántos canales se lleva: por debajo de 0x8A uno solo,
hasta 0x8C dos, y de ahí para arriba los tres. Los efectos son de un canal y la
música de tres, así que un efecto nunca corta una melodía por la mitad.

Cada nota es **un byte**: el nibble bajo es la nota dentro de una octava
cromática de doce, y el nibble alto es la duración, que se busca en otra tabla
de doce que está pegada a la primera. Las dos tienen doce entradas y están una
al lado de la otra, lo cual invita a leerlas como si fueran lo mismo; no lo
son. Subir de octava es doblar el periodo tantas veces como haga falta, y hay
un byte de control para cambiarla, otro para repetir un trozo y otro para
acabar.

De los veinticuatro punteros de flujo, uno apunta fuera del cartucho —el del
sonido cero, que no se pide nunca— y tres apuntan al mismo sitio: a un byte de
fin. Ese es el silencio, y es lo que el arranque pide para dejar el chip
callado.

## Código compartido con otros cartuchos de Konami

Este desensamblado se ha comparado, instrucción por instrucción, con
todos los demás de Konami de la serie. Cuenta un bloque cuando las
mismas instrucciones, al menos seis desde una etiqueta hasta su `ret`
o su salto sin condición, están en los dos cartuchos; las direcciones
no se miran, porque cambian de un cartucho a otro. De los otros 57,
**48** tienen al menos un bloque en común con este; estos son los
que más comparten:

| Cartucho | Bloques | Instrucciones | Por ejemplo (aquí = allí) |
|---|---:|---:|---|
| [Athletic Land](https://antxiko.github.io/AthleticLand-disassembly/es/) | 14 | 222 | `CANAL_SIGUE` (0x79F4) = `SUENA_PASO` |
| [Monkey Academy](https://antxiko.github.io/MonkeyAcademy-disassembly/es/) | 9 | 184 | `VOLUMEN_MIRA_FD` (0x7A76) = `MUSICA_EVENTO` |
| [Super Cobra](https://antxiko.github.io/SuperCobra-disassembly/es/) | 6 | 98 | `VOLUMEN_MIRA_FD` (0x7A76) = `MUSICA_EVENTO` |
| [Circus Charlie](https://antxiko.github.io/CircusCharlie-disassembly/es/) | 5 | 51 | `PINTA_FASE` (0x4709) = `pinta_el_numero_de_fase` |

La matriz entera, los 58 cartuchos entre sí, está en
[Las rutinas](https://antxiko.github.io/MSX-disassembly-database/es/LAS-RUTINAS.html) de la base de datos de la
serie, con el método y el programa que la mide.
