# Montar el entorno

Instalar las herramientas oficiales y dejar las fuentes del juego listas para editar.

Tiempo: unos 20 minutos, casi todo esperando a que se descompriman 534 MB.

## Lo que necesitas

| | |
|---|---|
| El juego | Warhammer 40,000: Space Marine 2 (Steam app `2183900`) |
| Las herramientas | Warhammer 40,000: Space Marine 2 - Mod Tools (Steam app `3856330`) |
| Un descompresor | 7-Zip o equivalente |

Las Mod Tools son **gratuitas** y aparecen en tu biblioteca de Steam como un producto aparte. Si no las ves, búscalas en la tienda e instálalas.

> ⚠️ Instala ambas cosas con la **misma versión**. Saber no garantiza compatibilidad hacia atrás. Si Steam actualiza el juego, actualiza también las Mod Tools y rehaz el Paso 2.

## Las dos carpetas que vas a usar

Steam las instala por separado:

```
...\steamapps\common\
    ├── Space Marine 2\                                       <- el juego
    └── Warhammer 40,000 Space Marine 2 - Mod Tools\           <- las herramientas
            ├── ModEditor\
            ├── ModelConverter\
            └── SteamWSModUploader\
```

Las herramientas **no funcionan desde donde Steam las puso**. Hay que trasplantarlas al juego. Eso es el Paso 1.

## Paso 1 — Copiar el Mod Editor dentro del juego

✅ Verificado

Copia **el contenido de `ModEditor\`** (no la carpeta en sí, su contenido) a:

```
...\steamapps\common\Space Marine 2\client_pc\root\
```

Al terminar, dentro de `client_pc\root\` debes tener estas carpetas nuevas conviviendo con las que ya estaban (`bin`, `paks`, `prebuild`...):

```
client_pc\root\
    ├── documentation\      <- los PDF oficiales de Saber
    ├── mods_source\        <- por ahora casi vacía; se llena en el Paso 2
    ├── preload\
    ├── prjenv\
    ├── tools\              <- aquí vive IntegrationStudio.exe
    └── .project
```

## Paso 2 — Extraer las fuentes del juego

✅ Verificado — **el paso donde más gente la caga**

Hay que sacar las fuentes de dos archivos `.pak`. Son ZIP normales por dentro (empiezan con `PK\x03\x04`), así que 7-Zip los abre sin problema.

| | Archivo origen | Tamaño |
|---|---|---|
| Cliente | `Space Marine 2\client_pc\root\paks\client\default\default_other.pak` | 460 MB |
| Servidor | `Space Marine 2\server_pc\root\paks\server\default\default_other.pak` | 74 MB |

Los dos van al **mismo destino**, y se mezclan ahí:

```
Space Marine 2\client_pc\root\mods_source\default_other\
```

> ### 🛑 Fíjate en el `default_other\` final
>
> El PDF oficial dice "extrae a `mods_source\`" sin más. Tomado al pie de la letra, eso te deja el contenido suelto dentro de `mods_source\`, mezclado con los archivos que puso el editor en el Paso 1 — y el PDF avisa de que *cualquier alteración de este procedimiento rompe la generación de recursos*.
>
> Lo correcto: los dos paks se extraen dentro de una subcarpeta llamada `default_other`. Con 7-Zip sale solo si usas **"Extraer en `default_other\`"**, porque toma el nombre del archivo.

Si 7-Zip pregunta por archivos duplicados al extraer el segundo pak, reemplazar o saltar da igual: los dos traen las mismas rutas de primer nivel y el contenido que comparten es idéntico.

> ⚠️ **No te saltes el pak del servidor.** Sin él, IntegrationStudio genera archivos `.resource` inválidos y el juego crashea al arrancar con tu mod puesto. Es la causa número uno de crashes en gente que empieza, y cuesta encontrarla porque el síntoma aparece mucho después, al probar el mod.

## Paso 3 — Verificar que quedó bien

✅ Verificado

Al terminar, `mods_source\` tiene exactamente tres carpetas:

| Carpeta | Tamaño | De dónde salió |
|---|---|---|
| `default_other\` | ~522 MB | Los dos paks del Paso 2 |
| `ssl\` | ~1.2 MB | El Mod Editor del Paso 1 |
| `sdr_platforms\` | ~8 KB | El Mod Editor del Paso 1 |

Y dentro de `default_other\` deben estar estas seis:

```
fga_meta   mml_cfg   mtl_mutators   ssl   ui   xscenes
```

Para comprobarlo de un vistazo:

```powershell
$root = "C:\Program Files (x86)\Steam\steamapps\common\Space Marine 2\client_pc\root"
Get-ChildItem "$root\mods_source" | ForEach-Object {
  $mb = [math]::Round((Get-ChildItem $_.FullName -Recurse -File | Measure-Object Length -Sum).Sum/1MB,1)
  "{0,-16} {1,8} MB" -f $_.Name, $mb
}
```

Si `default_other\` no existe y en su lugar ves `ssl`, `ui`, `xscenes` sueltos dentro de `mods_source\`, extrajiste al nivel equivocado. Borra lo extraído y repite el Paso 2.

## Paso 4 — Primer arranque del editor

✅ Verificado

El editor es `IntegrationStudio.exe` y vive en:

```
Space Marine 2\client_pc\root\tools\ModEditor\IntegrationStudio.exe
```

> ### 🛑 Tarda ~100 segundos y Windows miente
>
> A mitad de la carga, IntegrationStudio deja de atender su ventana unos 20 segundos. Windows la pinta en gris con **"(No responde)"** y, si haces clic, te ofrece cerrar el programa.
>
> **No está colgado. No lo cierres.** Si Windows te ofrece cerrarlo, elige *"Esperar a que el programa responda"*.

Medición real de un arranque, desde fuera del proceso:

```
18:25:10   CPU= 11s   RAM=0.5 GB   Responde=SI
18:25:40   CPU= 67s   RAM=2.8 GB   Responde=NO   <- Windows lo pinta en gris
18:25:50   CPU= 86s   RAM=3.6 GB   Responde=NO
18:26:00   CPU=103s   RAM=3.6 GB   Responde=SI   <- se recupera solo
18:26:40   CPU=134s   RAM=4.3 GB   Responde=SI   <- cargado y listo
```

Si quieres ver con tus propios ojos que está trabajando en vez de adivinar, lanza esto en PowerShell mientras carga. Si la columna CPU sigue subiendo, está vivo:

```powershell
while ($true) {
  $p = Get-Process IntegrationStudio -ErrorAction SilentlyContinue
  if (-not $p) { "cerrado"; break }
  $p.Refresh()
  "{0}  CPU={1}s  RAM={2}MB  Responde={3}" -f (Get-Date -Format HH:mm:ss),
    [math]::Round($p.CPU,1), [math]::Round($p.WorkingSet64/1MB,0), $p.Responding
  Start-Sleep 10
}
```

Y para saber si en intentos anteriores lo mataste sin querer:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Application'; StartTime=(Get-Date).AddDays(-1)} |
  Where-Object { $_.Message -match 'IntegrationStudio' } |
  Select-Object TimeCreated, ProviderName
```

Un `Application Hang` ahí significa que el programa se cerró por "no responder", no que fallara.

### Presupuesto de memoria

El editor cargado ocupa **~4.3 GB de RAM** y no los suelta. En una máquina de 16 GB conviene cerrar el navegador antes de abrirlo, y cerrar el editor antes de lanzar el juego.

## Discrepancia con la doc oficial

📄 El PDF de Saber dice que copies `Toolset\CrashReporter\` a `client_pc\root\bin\pc` para tener informes de fallo detallados.

En la build actual de las Mod Tools (`25986312`) **no existe** ninguna carpeta `Toolset` ni `CrashReporter`. Las únicas subcarpetas son `ModEditor`, `ModelConverter` y `SteamWSModUploader`. Ignora ese paso; el PDF va por detrás de la build.

## Siguiente

Con el entorno montado, pasa a [Organización de archivos](Organizacion-de-archivos) para entender qué estás tocando antes de tocarlo.
