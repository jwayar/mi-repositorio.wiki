# Crear un alias para cambiar de directorio en PowerShell

**Crear un alias para un comando `cd` a una ruta específica** (en PowerShell).

## 1. ¿Cómo se llama esto?
- **Alias de PowerShell**: Un atajo para comandos
- **Función personalizada**: Puedes crear una función que haga el `cd` y luego asignarle un alias
- **Variable de entorno**: También podrías crear una variable con la ruta

## 2. Cómo hacerlo

### Opción 1: Crear una función (recomendado)
Abre PowerShell y escribe:

```powershell
function Set-Cg2Path { Set-Location "D:\Proyectos\emtech\code_generator-push\Emtech_Verification\src\scripts\code_generator_v2" }
Set-Alias cg2 Set-Cg2Path
```

### Opción 2: Directamente con Set-Alias
```powershell
Set-Alias cg2 "Set-Location D:\Proyectos\emtech\code_generator-push\Emtech_Verification\src\scripts\code_generator_v2"
```

### Para hacerlo permanente:
Los alias creados así son temporales. Para hacerlos permanentes:

1. Abre tu perfil de PowerShell:
```powershell
notepad $PROFILE
```
(Si no existe, créalo con `New-Item -Type File -Path $PROFILE -Force`)

2. Agrega las líneas de la función y el alias al archivo
3. Guarda y cierra

## Alternativa con variable:
```powershell
$cg2 = "D:\Proyectos\emtech\code_generator-push\Emtech_Verification\src\scripts\code_generator_v2"
Set-Alias cg2 "Set-Location $cg2"
```

Ahora con `cg2` se puede cambiar a ese directorio.