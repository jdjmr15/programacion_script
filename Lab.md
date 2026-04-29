
# Crear el archivo de registro



```
[08:01] Login exitoso IP: 192.168.1.10
[08:03] Acceso denegado IP: 10.0.0.5
[08:05] Login fallido IP: 10.0.0.5
[08:07] Acceso denegado IP: 172.16.0.3
[08:10] Login exitoso IP: 192.168.1.11
```

# Ejecutar el código de python para contar los eventos de "Acceso denegado"

``` python
contador = 0

with open("registro.txt", "r") as archivo:
    for linea in archivo:
        if "Acceso denegado" in linea:
            contador += 1
            print("Evento detectado:", linea.strip())

print("Total de accesos denegados:", contador)
```



# Ejecutar el código de powershell para contar los eventos de "Acceso denegado"
``` powershell
$contador = 0

Get-Content "registro.txt" | ForEach-Object {
    if ($_ -like "*Acceso denegado*") {
        $contador++
        Write-Output "Evento detectado: $_"
    }
}

Write-Output "Total de accesos denegados: $contador"
```