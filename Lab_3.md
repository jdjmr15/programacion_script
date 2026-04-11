# 🧠 Escenario 3: Flujo completo con control, edición y limpieza

## 🎯 Contexto

Eres un asesor tecnológico y debes diseñar un flujo completo de trabajo automatizado.

El objetivo es integrar múltiples acciones en un solo flujo utilizando la terminal, permitiendo crear, modificar, validar y limpiar información de forma eficiente.

---

## 🧩 Tareas
Crear este procedimiento en una carpeta `Lab_3` dentro de la carpeta `Lab_260415`.
- Crear una carpeta llamada `flujo`
- Crear archivos de trabajo
- Editar el contenido de uno de los archivos
- Generar una copia del archivo editado
- Eliminar archivos innecesarios
- Registrar resultados en un archivo de log
- Validar la ejecución final utilizando `$?`

---

## ✅ Resultado esperado
- Archivos creados correctamente (archivo1.txt, archivo2.txt)
- Contenido editado en ``archivo1.txt``
- Archivo `copia.txt` generado
- Archivo `respaldo.txt` creado
- Archivo `archivo2.txt` eliminado
- Archivo `log.txt` con registro de ejecución

--

## 💻 Solución

```bash
mkdir flujo; cd flujo; touch archivo1.txt archivo2.txt

nano archivo1.txt

cat archivo1.txt > copia.txt

cp copia.txt respaldo.txt && rm archivo2.txt || echo "Error en limpieza" >> errores.txt

pwd >> log.txt
ls >> log.txt

echo "Código final: $?" >> log.txt
```