# Alias para cambiar de directorio en PowerShell

## Método recomendado (función + alias)
```powershell
function GoTo-Cg2 { Set-Location "ruta\completa\al\directorio" }
Set-Alias cg2 GoTo-Cg2
```

## Hacerlo permanente:
1. Editar perfil:
```powershell
notepad $PROFILE
```
2. Pegar el código de la función y alias
3. Guardar

## Uso:
```powershell
cg2
```