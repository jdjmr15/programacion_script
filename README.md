# Programación de Scripting — Labs

Repositorio de laboratorios prácticos para el curso de Programación de Scripting correspondiente al módulo 2. Cada laboratorio cubre un tema fundamental del trabajo en terminal/línea de comandos.

---

## Laboratorios

### Lab 1 — Comandos básicos y navegación

**Objetivo:** Aprender a moverse en el sistema de archivos y manipular archivos y carpetas desde la terminal.

| Acción | Comando |
|---|---|
| Ver ubicación actual | `pwd` |
| Listar archivos | `ls` |
| Crear carpeta | `mkdir laboratorio` |
| Entrar a carpeta | `cd laboratorio` |
| Crear archivos | `touch archivo1.txt archivo2.txt` |
| Crear subcarpeta | `mkdir documentos` |
| Mover archivo | `mv archivo1.txt documentos/` |
| Copiar archivo | `cp archivo2.txt copia.txt` |
| Eliminar archivo | `rm copia.txt` |

---

### Lab 2 — Rutas absolutas y relativas

**Objetivo:** Comprender cómo moverse usando rutas absolutas y relativas.

| Acción | Comando |
|---|---|
| Crear estructura de directorios | `mkdir -p practica/ruta/ejemplo` |
| Navegar con ruta relativa | `cd practica/ruta/ejemplo` |
| Subir un nivel | `cd ..` |
| Ir directo con ruta absoluta | `cd ~/practica/ruta/ejemplo` |

---

### Lab 3 — Permisos con chmod

**Objetivo:** Aplicar permisos a archivos y entender su impacto en la ejecución de scripts.

| Acción | Comando |
|---|---|
| Crear archivo | `touch calc_promedio.py` |
| Ver permisos | `ls -l calc_promedio.py` |
| Agregar shebang | `echo '#!/usr/bin/env python' >> calc_promedio.py` |
| Escribir contenido con heredoc | `cat << 'EOF' >> calc_promedio.py` |
| Ver contenido | `cat calc_promedio.py` |
| Asignar permisos (rwxr-xr-x) | `chmod 755 calc_promedio.py` |
| Restringir grupo y otros | `chmod 711 calc_promedio.py` |
| Agregar bit de ejecución | `chmod +x calc_promedio.py` |
| Ejecutar el script | `./calc_promedio.py` |

El Lab 3 incluye un script Python (`calc_promedio.py`) que calcula el promedio de una lista de números e imprime los valores mayores al promedio.

---

## Estructura del repositorio

```
labs/
├── README.md
├── Lab_1.md   # Comandos básicos y navegación
├── Lab_2.md   # Rutas absolutas y relativas
└── Lab_3.md   # Permisos con chmod
```
