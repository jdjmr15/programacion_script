# Laboratorio de JavaScript
## Título
Verificación básica de archivos con JavaScript en Node.js

## Objetivo
Crear un script en JavaScript con Node.js que revise si existe un archivo, informe su estado y muestre un mensaje según el resultado.

## Requisitos previos
- Tener Node.js instalado.
- Saber ejecutar un archivo `.js` desde terminal.

## Archivo sugerido para practicar
- Archivo de prueba: `reporte.txt`

## Pasos
1. Crear un archivo de texto llamado `reporte.txt`.
2. Crear un archivo llamado `verificar_archivo.js`.
3. Importar el módulo `fs`.
4. Verificar si el archivo existe.
5. Mostrar un mensaje en consola.
6. Ejecutar el script con Node.js.

## Código
```javascript
// Autor: Estudiante
// Propósito: Verificar si existe un archivo

const fs = require("fs");

const archivo = "reporte.txt";

if (fs.existsSync(archivo)) {
  console.log(`El archivo "${archivo}" existe.`);
  const contenido = fs.readFileSync(archivo, "utf8");
  console.log("Contenido del archivo:");
  console.log(contenido);
} else {
  console.log(`El archivo "${archivo}" no existe.`);
}
```

## Comando para ejecutar
```bash
node verificar_archivo.js
```

## Resultado esperado
- Si el archivo existe, se muestra el mensaje y su contenido.
- Si no existe, se informa claramente.

## Variante opcional
Modificar el laboratorio para revisar varios archivos usando un arreglo y un bucle.

## Qué se refuerza
- Variables
- Condicionales
- Lectura de archivos
- Automatización básica
- JavaScript fuera del navegador

## Pregunta de reflexión
¿Qué ventaja tiene usar JavaScript con Node.js cuando ya se trabaja en entornos web o full-stack?
