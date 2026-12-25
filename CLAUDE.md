# Testing_Claude

Repositorio de pruebas para trabajar con Claude.

## Proyecto
- Stack: por definir
- Ejecutar: por definir
- Probar: por definir

## Flujo de trabajo
- Trabajar siempre en una rama y abrir un pull request; no hacer commits directos en `main`.
- Fusionar el PR solo cuando el usuario lo pida (la puesta en marcha inicial del repo lo incluye).
- No guardar contraseñas, tokens, datos personales ni información de empresa.

## Registro de cambios
Cada cambio importante (funcionalidad nueva, cambio que rompe compatibilidad, cambio de arquitectura) se añade a `CHANGELOG.json` en el mismo PR.

Campos de cada entrada:
- `fecha`: AAAA-MM-DD
- `version`: versión del proyecto (semver: MAYOR.MENOR.PARCHE)
- `codigo`: correlativo `CHG-0001`, `CHG-0002`...
- `pr`: número del pull request
- `descripcion`: resumen breve

`version_actual` coincide con la versión de la última entrada.
