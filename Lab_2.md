# 🧠 Escenario 2: Script de automatización con permisos

## 🎯 Contexto

Eres un asesor tecnológico y debes automatizar la organización de archivos mediante un script ejecutable.

El objetivo es crear una solución reutilizable que permita organizar archivos de forma eficiente utilizando la terminal.

---

## 🧩 Tareas
Crear este procedimiento en una carpeta `Lab_2` dentro de la carpeta `Lab_260415`.

- Crear un script llamado `organizador.sh`
- Incluir shebang (`#!/bin/bash`)
- Crear carpeta `respaldo`
- Copiar archivos `.txt` a la carpeta
- Manejar errores en el proceso con un archivo de `log`
- Generar un archivo de resultado con el listado de archivos organizados
- Asignar permisos 700 al script
- Ejecutar el script
- Crear los archivos `archivo_1.txt` y `archivo_2.txt` con contenido específico. [Archivos](#archivo)
- Ejecutar el script
--
## 📝 Archivo

```
cat <<EOF > archivo_1.txt
Este es el archivo 1.
EOF
```

```
cat <<EOF > archivo_2.txt
Este es el archivo 2.
EOF
```
--

## ✅ Resultado esperado
- Script ejecutable
- Carpeta respaldo creada
- Archivos copiados correctamente
- Registro en log.txt
- Archivo resultado.txt generado