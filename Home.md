# Modding de Warhammer 40,000: Space Marine 2

Guía en español para crear mods de Space Marine 2 con las **herramientas oficiales** de Saber Interactive.

No es una traducción del PDF oficial. Cada paso de aquí se ejecutó en una máquina real, de la instalación hasta ver el mod funcionando dentro del juego, y se documenta lo que pasó de verdad — incluido lo que el PDF no cuenta.

## Páginas

| Página | Qué cubre |
|---|---|
| [Montar el entorno](Montar-el-entorno) | Instalar las Mod Tools, extraer las fuentes y el primer arranque del editor |
| [Organización de archivos](Organizacion-de-archivos) | Las tres carpetas, los tipos de archivo y cómo funciona la herencia |

En camino: tu primer mod, arranque de IntegrationStudio en detalle, empaquetado en `.pak` y solución de problemas.

## Cómo leer esta wiki

Cada afirmación lleva una de estas marcas:

- ✅ **Verificado** — se ejecutó en una máquina real y se confirmó el resultado
- 📄 **Doc oficial** — sale del PDF de Saber, pero no se ha ejecutado aquí

Si algo está marcado como doc oficial y lo pruebas, abre un issue y lo promovemos a verificado.

## Versiones de referencia

Todo lo documentado se verificó contra estas versiones. ⚠️ **Si las tuyas no coinciden, espera diferencias.**

| Componente | Versión |
|---|---|
| Space Marine 2 | Steam app `2183900`, buildid `26074365` |
| Mod Tools | Steam app `3856330`, buildid `25986312` |
| IntegrationStudio | `2.3.4.0` (build 20261013204126) |

Para ver tu buildid:

```powershell
Get-Content "C:\Program Files (x86)\Steam\steamapps\appmanifest_2183900.acf" | Select-String '"buildid"'
```

> **Compatibilidad de versiones**
> Saber no garantiza compatibilidad hacia atrás. Usar archivos de mod de una versión del juego en otra es una causa habitual de cuelgues. Si Steam actualiza el juego, actualiza también las Mod Tools y rehaz la extracción de fuentes.

## Fuentes oficiales

La documentación de Saber viene incluida con las Mod Tools, en PDF:

```
...\steamapps\common\Warhammer 40,000 Space Marine 2 - Mod Tools\ModEditor\documentation\
```

- `SpaceMarine2_Modding_HowTo.pdf` — la guía general
- `CLS_File_Guide.pdf` — referencia de archivos CLS
- `Enum_Extension_Tutorial.pdf` — extender enumeraciones
- `Map_Converter_Guide.pdf` — conversión de mapas
