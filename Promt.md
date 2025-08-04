# Personalizar el prompt de PowerShell para mostrar rutas cortas

Para modificar cómo se muestra el directorio actual en el prompt de PowerShell, puedes personalizar la función `prompt`:

## Solución 1: Mostrar solo el nombre de la carpeta actual
Agrega esto a tu `$PROFILE`:

```powershell
function prompt {
    $currentFolder = Split-Path -Leaf -Path (Get-Location)
    "PS $currentFolder> "
}
```

## Solución 2: Mostrar solo las últimas 2 carpetas
```powershell
function prompt {
    $path = (Get-Location).Path
    $folders = $path.Split('\')
    $shortPath = if ($folders.Count -gt 2) {
        $folders[-2..-1] -join '\'
    } else {
        $path
    }
    "PS $shortPath> "
}
```

## Solución 3: Mostrar nombre personalizado para rutas específicas (This)
```powershell
function prompt {
    $path = (Get-Location).Path
    $customName = switch -Wildcard ($path) {
        "*code_generator_v2*" { "repo_code_generator_v2" }
        "*other_path*" { "custom_name" }
        default { Split-Path -Leaf -Path $path }
    }
    "PS $customName> "
}
```

```powershell
function prompt {
    $path = (Get-Location).Path
    $customName = switch -Wildcard ($path) {
        "*code_generator_v2*" { "repo_code_generator_v2" }
        "*other_path*" { "custom_name" }
        default { Split-Path -Leaf -Path $path }
    }
    "PS $customName> "
}
```

## Para aplicar los cambios:
1. Edita tu perfil:
```powershell
notepad $PROFILE
```
2. Agrega una de las funciones anteriores
3. Guarda y cierra
4. Reinicia PowerShell o ejecuta:
```powershell
. $PROFILE
```