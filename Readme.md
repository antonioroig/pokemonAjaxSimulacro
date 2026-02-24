# EXAMEN DWEC  
## CRUD de Pokémon con AJAX y Fetch API

---

## 1. Contexto

En este examen se trabajará contra una API REST ya desplegada en Vercel.

Dirección base de la API:

```
https://pokeapi-serverless.vercel.app/api/
```

Recurso:

```
pokemon
```

URL base del recurso:

```
https://pokeapi-serverless.vercel.app/api/pokemon
```

El objetivo es desarrollar un archivo `examen.js` que implemente un CRUD completo utilizando **Fetch** y manipulación dinámica del DOM.

**Importante:** no se permite “simular” la persistencia con arrays locales como fuente de verdad.  
El listado siempre debe salir de la API mediante `fetch`.

---

## 2. Estructura de los objetos Pokémon

Cada Pokémon sigue esta estructura:

```json
{
  "id": 1,
  "name": "bulbasaur",
  "types": ["grass", "poison"],
  "height": 7,
  "weight": 69
}
```

### Reglas de datos

- `id`: número (lo genera la API).
- `name`: string obligatorio.
- `types`: **array** de strings.  
  Si el usuario introduce tipos como texto separado por comas (por ejemplo `fire, electric`), debe transformarse a:
  ```js
  ["fire", "electric"]
  ```
- `height` y `weight`: números. Si el usuario introduce algo no válido, se usará `0`.

---

## 3. Endpoints disponibles y qué enviar/recibir

### 3.1 Obtener todos los Pokémon

**GET**  
URL:

```
/api/pokemon
```

Devuelve:

```json
{
  "count": 2,
  "results": [ ... ]
}
```

---

### 3.2 Obtener un Pokémon concreto

**GET**  
URL:

```
/api/pokemon?id=3
```

Devuelve el objeto Pokémon si existe.

Si no existe:

```json
{ "message": "Not found" }
```

---

### 3.3 Crear un Pokémon

**POST**  
URL:

```
/api/pokemon
```

Body (JSON):

```json
{
  "name": "pikachu",
  "types": ["electric"],
  "height": 4,
  "weight": 60
}
```

Devuelve el Pokémon creado (incluye `id` asignado por la API).

---

### 3.4 Actualizar un Pokémon

**PUT**  
URL:

```
/api/pokemon?id=3
```

Body (JSON):

Se enviarán **solo** los campos que se quieran modificar (o todos, si se prefiere):

```json
{
  "name": "pikachu",
  "types": ["electric"],
  "height": 4,
  "weight": 65
}
```

Devuelve el Pokémon actualizado.  
Si el `id` no existe:

```json
{ "message": "Not found" }
```

---

### 3.5 Borrar un Pokémon

**DELETE**  
URL:

```
/api/pokemon?id=3
```

Devuelve:

```json
{ "message": "Deleted" }
```

Si el `id` no existe:

```json
{ "message": "Not found" }
```

---

## 4. Ejercicios a realizar (examen.js)

Crear el archivo:

```
examen.js
```

### 4.1. (1 punto) Función `cargarPokemons()`

- Se ejecuta al cargar la página.
- Hace una petición **GET** a la API (`/api/pokemon`).
- Obtiene el array `results`.
- Llama a `muestraWeb(results)`.

---

### 4.2. (1 punto) Función `muestraWeb(pokemons)`

- Limpia el contenido de `#listado`.
- Crea un `<h1>` centrado con el texto:
  ```
  Listado de Pokémon
  ```
- Crea una lista ordenada `<ol>`.
- Para cada Pokémon, llama a `muestraPokemon(pokemon)` y lo inserta en la lista.

---

### 43. (1 punto) Función `muestraPokemon(pokemon)`

Por cada Pokémon:

- Crea un `<li>` con un `<div>` dentro.
- Muestra sus propiedades en `<p>`.
- Añade:
  - Botón **Editar**
  - Botón **Borrar**
- Cada botón debe asociarse a su manejador correspondiente.

---

### 4.4. (1,5 puntos) Manejador `BorrarHandle`

Función constructora de objeto manejador de evento que:

- Reciba el `id` del Pokémon como propiedad del mismo objeto manejador.
- Haga petición **DELETE** a `/api/pokemon?id=...`.
- Si todo va bien, recargue la lista llamando a `cargarPokemons()`.

---

### 4.5. (2 puntos) Manejador `EditarHandle`

Función constructora de objeto manejador de evento que:

- Inserte el formulario clonando el `<template>` del HTML.
- Rellene los campos con los datos del Pokémon actual.
- Al hacer `submit`:
  - Construya el JSON correctamente (types array, height/weight number).
  - Haga petición **PUT** a `/api/pokemon?id=...`.
  - Recargue el listado con `cargarPokemons()`.
- Al pulsar **Cancelar**, elimina el formulario sin cambios.

---

### 4.6. (1 punto) Función `anyadePokemon()` (prompts)

Asociada al botón del HTML con id `anyadeCli`.

- Pide datos con `prompt`.
- Convierte y valida tipos (`types`, `height`, `weight`).
- Hace **POST** a `/api/pokemon`.
- Recarga el listado.

---

### 4.7. (1,5 puntos) Función `anyadePokemonFormulario()`

Asociada al botón del HTML con id `anyadeCliForm`.

- Clona el `<template>` del HTML.
- Inserta el formulario.
- En `submit`:
  - Hace **POST** a `/api/pokemon`.
  - Recarga el listado.
- En `cancelar`, elimina el formulario.

---

### 4.8. (1 punto) Conversión y validaciones

Se evaluará:

- Uso correcto de `fetch` (GET/POST/PUT/DELETE).
- Conversión correcta:
  - `height` y `weight` a Number.
  - `types` a array.
- No recargar la página.
- Código ordenado y legible.

---