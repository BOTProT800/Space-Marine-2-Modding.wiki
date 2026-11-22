# Organización de archivos

Qué es cada carpeta, qué es cada tipo de archivo y por qué los CLS parecen estar medio vacíos.

Entender esto es la diferencia entre hacer mods y copiar pasos sin saber qué pasa.

## Las tres carpetas

Todo vive bajo `Space Marine 2\client_pc\root\`:

| Carpeta | Qué es | ¿La lee el juego? |
|---|---|---|
| `mods_source\` | **Tu taller.** Las fuentes del juego descomprimidas. Aquí editas. | ❌ Nunca |
| `local\` | **Tu mod en pruebas.** Archivos sueltos que pisan a los originales. | ✅ Sí |
| `mods\` | **Mods empaquetados.** Archivos `.pak` listos para distribuir. | ✅ Sí |

✅ Verificado: el juego ignora por completo `mods_source\`. Puedes editar ahí todo lo que quieras y no pasará nada en el juego hasta que copies el resultado a `local\`.

Ese reparto es a propósito. `mods_source\` es tu copia de trabajo, con sus 522 MB, y se queda intacta como referencia. `local\` contiene solo los dos o tres archivos que tu mod cambia.

### Por qué copiar y no mover

Cuando termines una edición, **copia** a `local\`, no muevas. Si mueves, pierdes la fuente editada y la próxima vez que quieras retocar el mod tendrás que empezar de cero.

## La regla de rutas

✅ Verificado — el error más común al instalar un mod

Para llevar un archivo de tu taller a `local\`:

> Coge la ruta completa, **borra todo hasta `mods_source\default_other\` incluido**, y recrea el resto dentro de `local\`.

Ejemplo real:

```
mods_source\default_other\ ssl\characters\player\marine\outfits\story_titus\archivo.cls
                   local\ ssl\characters\player\marine\outfits\story_titus\archivo.cls
                           └──────────── esta parte se conserva idéntica ────────────┘
```

Tienes que crear las carpetas intermedias a mano. Si la jerarquía no coincide **exactamente**, el juego no encuentra el archivo y tu mod no hace nada — sin avisar y sin error.

## Los tipos de archivo

### `.cls` — clases de actor

✅ Verificado

Un *actor* es cualquier cosa del juego con lógica propia: Titus, un bólter, un barril explosivo. Un `.cls` define una clase de actor.

Son **texto plano**. Puedes abrirlos con el Bloc de notas y leerlos. Así empieza el de Titus:

```
properties   =   {
   geom   =   {
      nameTpl   =   "cc_titus"
   }
   prop_character_tags   =   {
      tags   =   {
         CLASS   =   {
            __value   =   "MARINE_TITUS"
            __type   =   "CharacterTag"
         }
      }
   }
```

Y la **última línea del archivo** declara de quién hereda:

```
__type   =   "pc_marine_story_authority"
```

### `.prop` — propiedades

📄 Doc oficial

Describen propiedades sueltas que se le enchufan a un actor: geometría, sonido, animación. Hasta "poder recibir daño" es una propiedad, y por eso se le puede poner tanto a un enemigo como a un objeto del escenario.

### `.sso` — clases genéricas

📄 Doc oficial

Clases arbitrarias que no son actores: el sistema de checkpoints, la lógica de aparición de enemigos, los ajustes de accesibilidad. Por ejemplo `clip_settings.sso` configura capacidad de cargador y recarga.

### `.resource` — manifiesto de dependencias

✅ Verificado

Lista de todo lo que ese objeto necesita para cargar. **Lo genera el editor solo, al guardar** — tú nunca lo escribes.

Es texto en formato YAML. Recortado, el de Titus:

```yaml
__type: res_desc_cls
cls: pc_marine_pve_story_titus_authority.cls
linksDesc:
- res://ssl/cloth/prop_cloth_sim.prop.resource
- res://ssl/math/physics/prop_phys_jiggle.prop.resource
linksTpl:
- res://tpl/cc_titus.tpl/cc_titus.tpl.resource
parents:
- res://ssl/characters/player/marine/pc_marine_story_authority.cls.resource
typemask:
- client
```

Fíjate en `parents:` — la herencia aparece también aquí.

> ⚠️ Si extrajiste mal las fuentes (ver [Montar el entorno](Montar-el-entorno)), el editor genera `.resource` **inválidos** y el juego crashea. Truco de diagnóstico: borra el `.resource` de tu mod y arranca. Si ahora arranca, tus fuentes están mal extraídas y hay que rehacer el Paso 2 desde cero.

## Herencia: por qué los CLS parecen vacíos

✅ Verificado

Un `.cls` guarda **solo lo que cambia** respecto a su padre. Todo lo demás lo hereda. Por eso un archivo de 59 KB define apenas 14 propiedades: el resto viene de arriba.

Cadena real de Titus, con las propiedades que define cada nivel:

```
pc_marine_pve_story_titus_authority     14 propiedades    59 KB
      v
pc_marine_story_authority                4 propiedades     1 KB
      v
pc_marine_pve_authority                 25 propiedades    25 KB
      v
pc_marine_base_authority               114 propiedades   150 KB   <- el gordo
      v
player_character_authority              12 propiedades     2 KB
      v
net_actor_client                         0 propiedades
      v
net_actor                                0 propiedades
      v
iactor                                   (clase del motor)
```

`pc_marine_base_authority` es donde vive casi todo lo que comparten todos los marines. Titus solo añade sus 14 diferencias.

### El ejemplo que lo explica todo

El bloque `geom` de Titus contiene **una sola línea**:

```
   geom   =   {
      nameTpl   =   "cc_titus"
   }
```

No hay ninguna línea `scale`. ¿Significa que Titus no tiene escala? No: la hereda, y vale `1`.

En cuanto cambias Scale a `2` en el editor y guardas, aparece:

```diff
  properties   =   {
     geom   =   {
        nameTpl   =   "cc_titus"
+       scale   =   2
     }
```

Esa línea nueva es, literalmente, todo tu mod.

Por eso en el editor los valores modificados **se ponen en negrita**: la negrita significa "este valor ya no lo heredo, lo defino yo". El botón de flecha al lado lo devuelve a heredado.

### Consecuencia práctica

Cuanto más arriba toques, más cosas afectas. Cambiar la escala en `pc_marine_base_authority` se la cambia a **todos** los marines del juego de golpe. Cambiarla en el CLS de Titus se la cambia solo a él.

## Nomenclatura: `authority` y `client`

✅ Verificado

Verás los mismos archivos duplicados con dos sufijos:

| Sufijo | Quién es |
|---|---|
| `_authority` | El jugador que controla ese personaje — **tú** |
| `_client` | Cómo lo ven los demás jugadores |

Para otro jugador, él es el *authority* y tú eres el *client*. En un mod de un jugador normalmente te basta con `_authority`.

> ⚠️ **Ojo con los archivos hermanos.** En la carpeta de Titus hay diez `.cls`: `_authority`, `_client`, `_assault_`, `_damaged_`, `_undamaged_`, `_deathwatch_`... Son actores distintos. Editar el que no era es la causa típica de "el juego dice MODS DETECTED pero no veo ningún cambio".

## Siguiente

Con esto claro, el siguiente paso es hacer un mod de verdad: cambiar un valor, copiarlo a `local\` y verlo en el juego.
