# Laboratorio de Python
## Título
Procesamiento simple de datos con Python

## Objetivo
Crear un script en Python que lea una lista de números, calcule suma, promedio y determine cuáles son mayores al promedio.

## Requisitos previos
- Tener Python 3 instalado.
- Poder ejecutar scripts desde terminal o desde un editor como VS Code.

## Pasos
1. Crear un archivo llamado `analisis_datos.py`.
2. Definir una lista de números dentro del script.
3. Crear una función para calcular el promedio.
4. Recorrer la lista con un bucle.
5. Mostrar qué valores están sobre el promedio.
6. Ejecutar el script y revisar la salida.

## Código
```python
# Autor: Estudiante
# Propósito: Analizar una lista de números

numeros = [10, 15, 8, 20, 12, 30, 18]

def calcular_promedio(lista):
    return sum(lista) / len(lista)

promedio = calcular_promedio(numeros)

print("Lista de números:", numeros)
print("Suma total:", sum(numeros))
print("Promedio:", promedio)

print("\nNúmeros mayores al promedio:")
for numero in numeros:
    if numero > promedio:
        print(numero)
```

## Comando para ejecutar
```bash
python3 analisis_datos.py
```

## Resultado esperado
- Se muestra la lista.
- Se imprime la suma total.
- Se calcula el promedio.
- Se listan solo los números mayores al promedio.

## Variante opcional
Pedir al estudiante que reemplace la lista fija por datos ingresados manualmente.

## Qué se refuerza
- Variables
- Operadores aritméticos
- Funciones
- Bucles
- Condicionales
- Procesamiento automático de datos

## Pregunta de reflexión
¿Por qué Python es una buena opción cuando se necesita automatizar tareas con datos y no solo tareas del sistema operativo?
