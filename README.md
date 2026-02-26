# ScpContainAnnouncer

Plugin para **SCP: Secret Laboratory** (EXILED/LabAPI) que anuncia cuando se contiene un SCP.

## Funcionalidad

- Detecta cuando un SCP es contenido (muerto/recapturado).
- Muestra anuncios en pantalla/HUD.
- Compatible con EXILED y LabAPI.
- Notifica a todos los jugadores sobre el estado de SCPs.

## Configuración

| Opción | Descripción | Default |
|--------|-------------|---------|
| `IsEnabled` | Activa/desactiva el plugin | `true` |
| `Debug` | Muestra logs de depuración | `false` |

## Compilación

```bash
dotnet build .\ScpContainAnnouncer\ScpContainAnnouncer.csproj -c EXILED
```

## Instalación

Copiar `ScpContainAnnouncer-EXILED.dll` a `EXILED/Plugins/` y reiniciar el servidor.
