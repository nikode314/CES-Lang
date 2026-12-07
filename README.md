# CES-Lang.
- Lenguaje de programación CES creado por la empresa Nikode 3.14.
- Sigue en desarrollo. Sintaxis sencilla, en español y un único ejecutable.

# Comandos de CES-Lang (0.1, actual):
## 1. Variables

| Comando | Función  |
|---|---|
| `var nombre = "texto"` | Crea una variable de texto. |
| `var nombre = numero` | Crea una variable de numeros decimales. |
| `var nombre = falso` | Crea una variable bool falsa. |
| `var nombre = verdadero` | Crea una variable bool verdadera. |
| `var nombre = otra_variable` | Crea una variable con el valor de otra variable. |
| `preguntar nombre, tex, "texto"` | Solicita un texto al usuario con el promt "texto". |
| `preguntar nombre, num, "texto"` | Solicita un número con el promt "texto". |
| `preguntar nombre, vof, "texto"` | Solicita un booleano (`verdadero` o `falso`) con el promt "texto". |
| `preguntar nombre, tipo_de_variable, variable` | Utiliza el contenido de una variable `tex` como mensaje de entrada. |
| `preguntar nombre, tipo_de_variable` | También se puede hacer sin texto. |
| `sumar var1, var2` | Suma la primera variable num con la segunda variable o número (modifica la variable). |
| `sumar var1, doble` | Suma el doble de var1, modificando la variable. |
| `quitar variable, tipo` | Elimina la variable escrita. |
| `tipo variable` | Muestra el tipo de la variable y su valor. |

### Tipos de variables
| Nombre | Valoe |
|---|---|
| `tex` | texto. |
| `num` | número. |
| `vof` | booleano. |

## 2. Mostrar información

| Comando | Función |
|---|---|
| `decir "texto"` | Imprime texto y salta de línea. |
| `decir variable` | uestra el valor de una variable y salta de línea. |
| `decirl "texto"` | Imprime texto sin saltar de línea. |
| `decirl variable` | Muestra el valor de una variable sin saltar de línea. |
| `"texto"` | Imprime texto y salta de línea. |
| `variable` | Muestra el valor de una variable y salta de línea.

## 3. Condiciones

| Comando | Función |
|---|---|
| `cuando variable:` | Ejecuta el bloque si la variable `vof` es verdadera. |
| `cuando no variable:` | Ejecuta el bloque si la variable `vof` es falsa. |
| `si a == b:` | Ejecuta el bloque si ambos valores son iguales (Solo usan las variables `tex`, `num`, texto entre comillas ("") y numero decimales o enteros). |
| `si no a == b:` | Ejecuta el bloque si ambos valores son distintos. |
| `si mayor a == b:` | Ejecuta el bloque si el valor a es mayor al de b. |
| `si menor a == b:` | Ejecuta el bloque si el valor a es menor al de b. |
| `si igual o mayor a == b:` | Ejecuta el bloque si el valor a es igual o mayor al de b. |
| `si igual o menor a == b:` | Ejecuta el bloque si el valor a es igual o menor al de b. |
| `fin` | Cierra un bloque condicional. |

## 4. Control y utilidades

| Comando | Función |
|---|---|
| `esperar numero` | Pausa la ejecución durante los segundos indicados, puedes usar numeros o variables num. |
| `lmp` | Limpia la terminal. |
| `sal` | Termina la ejecución del intérprete. |
| `<Comentario>` | Añade un comentario que no se ejecuta. |
| `pasar` | No hace nada. |
| `titulo "algo"` | Cambia el titulo de la ventana, puedes usar comillas o una variable tex. |
| `final` | Hace una pausa infinita. |
| `reiniciar` | Reinicia la ejecución actual, pero no las variables. |
| `ejecutar "archivo.ces/nces"` | Ejecuta un archivo de CES, también puedes usar una variable tex. |

## 5. Ejecución

| Comando | Función |
|---|---|
| `archivo.ces/nces` | Ejecuta un archivo de CES. |
| `--version` | Muestra la versión del intérprete. |
| `--ayuda` | Muestra los comandos disponibles. |
| `--github` | Muestra el reposotorio de CES. |
| `--comandos` | Mustra los comandos de CES. |

## 6. Variables Por Defecto
| Comando | Funcion |
|---|---|
| `inicio` | Es una variable que viene por defecto activada. (`vof`) |
| `maxe` | Define  cual es el maximo de ejecuciones, por defecto es 531. (`num`) |

## 7. Características adicionales

- Puedes poner los comandos en mayusculas (ej. DECIR "hola").
- Los bloques condicionales pueden anidarse.
- Si una variable num tiene un valor demasiado grande se convierte en 0.
- Las variables conservan sus valores entre las repeticiones del archivo.
- No tiene REPL, solo lee archivos .ces y .nces.
- Anteriormente dicho, solo lee los archivos que terminan en .ces y .nces.
- Si el archivo es un .ces, el intérprete admite hasta 531 ejecuciones del archivo, si es un .nces, se repetirá 1 sola vez..
- Solo hay un ejecutable de Windows (.exe), no hay ejecutables de Linux, pero puedes intentar con Wine.

---

# Ejemplos
el clasico "Hola mundo" (para .nces):

```
decir "Hola Mundo."
```

para .ces:

```
decir "Hola Mundo."
sal
```

Juego:
```
<Este archivo sería un .ces, para que se repita para siempre.>

titulo "Adivina el numero"

cuando inicio:
    decir "=========================="
    decir "   ADIVINA EL NUMERO"
    decir "=========================="

    var secreto = 42
    var intentos = 0
    var respuesta = 0
    var jugando = verdadero
    var inicio = falso
fin

cuando jugando:
    preguntar respuesta, num, "Introduce un numero: "
    sumar intentos, 1

    si igual o mayor intentos == 5:
        decirl "perdiste, el numero era: "
        decir secreto
        final
    fin

    si respuesta == secreto:
        decirl "¡Correcto! Has ganado con "
        decirl intentos
        decir " intento(s)."
        var jugando = falso
    fin

    si mayor respuesta == secreto:
        decir "Demasiado grande."
    fin

    si menor respuesta == secreto:
        decir "Demasiado pequeño."
    fin
fin

cuando no jugando:
    decir "Gracias por jugar."
    final
fin
```

Calculadora super-basica:

```
<Este otro sería un .nces, porque no hace falta que se repita>

titulo "Calculadora - CES-Lang"

decir "======================"
decir "     CALCULADORA"
decir "======================"

var numero1 = 0
var numero2 = 0
var resultado = 0

preguntar numero1, num, "Introduce el primer numero: "
preguntar numero2, num, "Introduce el segundo numero: "

sumar resultado, numero1
sumar resultado, numero2

decirl "El resultado es: "
decir resultado
```

# Feliz Jueves.
