# ¿Quién es ese Pokémon?

Aparece la silueta de un Pokémon. Escribe su nombre y pulsa **Enter** para comprobar la respuesta. El juego revela el resultado y comienza otra ronda. La interfaz y casi todo el JavaScript ya están preparados: tu trabajo es leer código ajeno, localizar errores y añadir una interacción.

[Demo original](https://omiras.github.io/who-is-that-pokemon/) · [Repositorio original](https://github.com/omiras/who-is-that-pokemon)

## Preparación

Abre `index.html` con Live Server u otro servidor local. Necesitas Internet: los datos llegan de [PokéAPI](https://pokeapi.co/) y las imágenes, de su repositorio de sprites. No hay que instalar paquetes ni usar Node.js. Ten abierta la consola del navegador.

Antes de editar, lee `index.html` y `action.js`. Identifica las variables globales, el evento de Enter, la función que carga datos, la que elige un Pokémon y la que lo revela. Sigue los comentarios y usa `console.log()` o puntos de interrupción si te ayudan.

El archivo conserva algunos `var` del código original para practicar la lectura de código antiguo. Las funciones `main()` y `fetchPokemonData()` están declaradas como funciones, según lo trabajado en clase.

## Tareas

1. **Primera generación.** La petición actual solo recupera diez Pokémon. Averigua cuántos pertenecen a la primera generación y ajusta el límite.
2. **Mayúsculas.** Una respuesta correcta escrita en mayúsculas se considera incorrecta. Localiza la comparación y haz que no distinga entre mayúsculas y minúsculas.
3. **Botón Check.** Añade un botón **Check** junto al campo. Al pulsarlo debe ocurrir lo mismo que al pulsar **Enter**. Reutiliza la función de comprobación existente.

Puedes resolver las tareas en cualquier orden. Tras cada cambio, prueba una respuesta correcta y otra incorrecta. Comprueba que Enter y el botón se comportan igual. La API devuelve los nombres en inglés.

## Ampliaciones opcionales

- **Audio:** `playPokemonMp3()` ya reproduce un sonido. Haz que se ejecute cuando el campo de respuesta reciba el foco. Busca el evento adecuado.
- **Índice aleatorio:** revisa `getRandomIntInclusive()`. Cambia temporalmente el límite a `1` y recarga varias veces. Compara los números que puede generar con los índices válidos de `pokemonData`. Explica el fallo, corrígelo y restaura el límite de la primera generación.

## Ayuda con IA

Copia **todo** [PROMPT-PARA-IA.md](PROMPT-PARA-IA.md) en la conversación con la IA antes de hacerle una pregunta. El prompt está diseñado para darte pistas graduales sin resolverte el ejercicio.

## Créditos

Adaptación didáctica del ejercicio de [omiras](https://github.com/omiras/who-is-that-pokemon), basado en el juego de [Marinsborg](https://www.marinsborg.com/simple-pokemon-guessing-game-javascript). Pokémon y sus imágenes pertenecen a sus respectivos titulares.
