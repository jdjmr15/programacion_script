# Laboratorio de JavaScript (Navegador)
## Título
Interacción básica con el usuario usando JavaScript en el navegador

## Objetivo
Crear un script en JavaScript que interactúe con el usuario en el navegador, capture datos, realice cálculos simples y muestre resultados dinámicamente en la página.

## Requisitos previos
- Tener un navegador web (Chrome, Edge, Firefox).
- Editor de texto (VS Code recomendado).

## Archivos a crear
- `index.html`

## Pasos
1. Crear un archivo llamado `index.html`.
2. Crear una estructura básica HTML.
3. Agregar un script de JavaScript dentro del HTML.
4. Solicitar al usuario su nombre y edad.
5. Mostrar un mensaje personalizado en la página.
6. Validar si es mayor o menor de edad.
7. Abrir el archivo en el navegador.

## Código
```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Laboratorio JS</title>
</head>
<body>
    <h1>Laboratorio JavaScript</h1>
    <p id="resultado"></p>

    <script>
        // Solicitar datos al usuario
        let nombre = prompt("Ingresa tu nombre:");
        let edad = parseInt(prompt("Ingresa tu edad:"));

        // Lógica
        let mensaje = "";

        if (edad >= 18) {
            mensaje = "Hola " + nombre + ", eres mayor de edad.";
        } else {
            mensaje = "Hola " + nombre + ", eres menor de edad.";
        }

        // Mostrar resultado en pantalla
        document.getElementById("resultado").innerText = mensaje;

        console.log("Usuario:", nombre);
        console.log("Edad:", edad);
    </script>
</body>
</html>
```

## Cómo ejecutar
1. Guardar el archivo como `index.html`.
2. Hacer doble clic o abrir con el navegador.
3. Completar los datos en las ventanas emergentes.

## Resultado esperado
- El navegador solicita nombre y edad.
- Se muestra un mensaje personalizado en la página.
- Se imprime información en la consola del navegador.

## Variante opcional
- Agregar más validaciones (edad inválida).
- Mostrar mensajes con colores según resultado.
- Agregar botones en lugar de prompt.

## Qué se refuerza
- Variables
- Condicionales
- Interacción con usuario
- Manipulación del DOM
- JavaScript en navegador

## Pregunta de reflexión
¿Por qué JavaScript es clave para crear experiencias interactivas en páginas web?
