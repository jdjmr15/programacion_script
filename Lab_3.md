# 🧪 Laboratorio 3: Permisos con chmod
## 🎯 Objetivo
Aplicar permisos y entender su impacto.

### Crear archivo
```
touch calc_promedio.py
```
### Ver permisos
```
ls -l calc_promedio.py
```
### Agregar el shebang para indicar el intérprete
```
echo '#!/usr/bin/env python' >> calc_promedio.py
```

### Agregar contenido al archivo
EOF (End Of File) se usa para escribir múltiples líneas de texto en un archivo desde la terminal o un script, sin necesidad de usar un editor de texto.
```
cat << 'EOF' >> calc_promedio.py 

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
EOF
```
### Ver el contenido del archivo
```
cat calc_promedio.py
```
### Cambiar permisos (lectura, escritura, ejecución)
```
chmod 755 calc_promedio.py
```
### Ver cambios
```
ls -l
```
### Quitar permisos de escritura y lectura para grupos y otros.
```
chmod 711 calc_promedio.py
```
### Agregar ejecución
```
chmod +x calc_promedio.py
```
### Ejecutar el script
```
./calc_promedio.py
```