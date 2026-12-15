# N0ctivex

**Atlas y guía de encuentros para World of Warcraft — Wrath of the Lich King 3.3.5a**

Versión 2.2 · Build 12340 · Interfaz 30300 · Lua 5.1

Pulsa **M** para localizar una entrada, añadirla a tu ruta y consultar qué hacer con tu personaje frente a cada jefe. El addon incluye un minimapa personalizable, favoritos, búsqueda en español e inglés y guías en español.

## Instalación

1. Cierra WoW y descomprime el proyecto.
2. Copia únicamente la carpeta [N0ctivex](N0ctivex/) dentro de `World of Warcraft/Interface/AddOns/`. Si actualizas, reemplaza la carpeta anterior y conserva `WTF`.
3. Comprueba que exista `Interface/AddOns/N0ctivex/N0ctivex.toc`. Si ves dos carpetas N0ctivex anidadas, mueve la interior un nivel arriba.
4. Activa **N0ctivex** en Accesorios y entra con tu personaje. Desactiva otros addons que compitan por la tecla M.

El addon funciona directamente con los archivos incluidos. Las herramientas de desarrollo son opcionales.

## Primer recorrido

Para preparar una visita a Ciudadela de la Corona de Hielo, pulsa **M**, busca **ICC** y selecciona la entrada. Usa **Ir al punto** para activar la dirección. Abre **Jefes y mecánicas**, selecciona **Libramorte Colmillosauro** y pulsa **Elegir clase y rama**. Con **Paladín → Protección → Usar este perfil** verás cuándo relevar al otro tanque y cómo evitar atraer a las bestias.

### Controles del mapa

| Acción | Control |
| --- | --- |
| Abrir o cerrar el atlas | M o la brújula del minimapa |
| Entrar en una zona o ampliar | Clic izquierdo |
| Volver al nivel anterior | Clic derecho |
| Ampliar y desplazar el terreno | Rueda y arrastre sobre el mapa |
| Mover la ventana | Arrastra el título o las rayas superiores en la vista reducida |
| Cambiar el tamaño proporcionalmente | Arrastra la esquina inferior derecha |
| Alternar entre el mapa y la interfaz completa | Pulsa **Ocultar**. La X indica que los paneles están ocultos. Pulsa la misma casilla para recuperarlos |
| Crear una parada | Mayús + clic derecho en el terreno de una zona |
| Añadir un destino a la ruta | Mayús + clic izquierdo en una fila o marcador con coordenadas |
| Ajustar visibilidad, escala, color y minimapa | Botón de engranaje |

### Guías por personaje

La calavera del minimapa abre el menú de bandas. También puedes consultar las mazmorras desde su ficha en el atlas. La selección se guarda por personaje y no cambia los talentos del juego.

- **10 clases, 30 ramas y 34 perfiles.** Combate feral distingue oso y gato. Cada rama de caballero de la Muerte permite tanque o melé según la configuración.
- **434 encuentros registrados.** Las bandas destacadas incluyen 60 fichas base y cinco variantes heroicas de TOGC, con tareas para tanque, sanador, melé y distancia.
- Los consejos combinan la estrategia del jefe con las prioridades de la rama y la mecánica predominante. Algunas combinaciones tienen instrucciones específicas. En otros encuentros se usan consejos generales por rol.

| Acceso directo | Banda |
| --- | --- |
| `/azboss NAXX` | Naxxramas |
| `/azboss OS` | El Sagrario Obsidiana |
| `/azboss EOE` | El Ojo de la Eternidad |
| `/azboss VOA` | La Cámara de Archavon |
| `/azboss ULDUAR` | Ulduar |
| `/azboss TOC` | Prueba del Cruzado |
| `/azboss TOGC` | Prueba del Gran Cruzado, cambios heroicos respecto a TOC |
| `/azboss ONY` | Guarida de Onyxia |
| `/azboss ICC` | Ciudadela de la Corona de Hielo |
| `/azboss RS` | El Sagrario Rubí |

## Comandos útiles

| Comando | Función |
| --- | --- |
| `/n0 ajustes` | Abrir los ajustes |
| `/n0 here` | Volver a tu ubicación |
| `/mapa cerca` | Ordenar destinos por distancia |
| `/mapa siguiente` | Avanzar una parada |
| `/mapa parar` | Vaciar la ruta activa y conservar las marcas |
| `/n0 icons` | Recolocar los botones del minimapa |
| `/n0 wow` | Consultar el mapa nativo |
| `/mapa original` | Devolver la tecla M a su función anterior |
| `/mapa` | Reactivar el atlas en M si el addon está cargado |
| `/mapa estado` y `/n0 debug` | Comprobar la asignación y el estado de carga |

## Desarrollo

El [manifiesto](N0ctivex/N0ctivex.toc) define el orden de carga. Los módulos comparten la tabla `NX335`. WoW guarda las preferencias por personaje en `N0ctivexDB`.

| Archivos en N0ctivex/ | Responsabilidad |
| --- | --- |
| [Core.lua](N0ctivex/Core.lua) | Eventos, tecla M, navegación, filtros y rutas |
| [Interface.lua](N0ctivex/Interface.lua) e [Icons/](N0ctivex/Icons/) | Ventana, ajustes, minimapa y texturas TGA |
| [Maps.lua](N0ctivex/Maps.lua) y [Terrain.lua](N0ctivex/Terrain.lua) | Zonas y mosaicos del atlas |
| [Routes.lua](N0ctivex/Routes.lua) y [People.lua](N0ctivex/People.lua) | Datos de rutas y personajes no jugadores |
| [Instances.lua](N0ctivex/Instances.lua) | Instancias, encuentros y botín de referencia |
| [Guia.lua](N0ctivex/Guia.lua) | Menú, selector de personaje y estrategias |
| [Bandas.lua](N0ctivex/Bandas.lua) | Bandas destacadas y tareas por rol |
| [Ramas.lua](N0ctivex/Ramas.lua) | Perfiles y recomendaciones por especialización |

### Pruebas y empaquetado

Desde la raíz del repositorio, ejecuta las pruebas con Lua 5.1 y genera el ZIP instalable con Python 3.8 o posterior. Sustituye `lua5.1` por `lua` si ese es el nombre de tu intérprete 5.1.

```sh
lua5.1 tests/smoke.lua
lua5.1 tests/smoke.lua upgrade
python tools/package.py
```

La prueba simula la API de WoW con una instalación limpia o preferencias antiguas. Al final provoca un fallo deliberado para verificar la recuperación de M. La última línea esperada es `PASS automatic fallback /mapa`. El empaquetador comprueba los módulos del manifiesto y genera un archivo en `dist/` con una única carpeta instalable.

## Alcance y compatibilidad

Las pruebas se han ejecutado en Lua 5.1.5 con interfaz simulada. Falta validar la presentación y la interacción dentro de Warmane. Para informar de un fallo, incluye la compilación, el idioma del cliente, los pasos para reproducirlo y el mensaje de error completo.

El atlas cubre exteriores. Para interiores y seguimiento de misiones usa `/n0 wow`. La dirección se calcula en línea recta y puede atravesar obstáculos. Los nombres impresos en las texturas permanecen visibles al ocultar los paneles. Las guías son de consulta y no generan alertas en combate. Las posiciones, el botín y algunas mecánicas pueden variar según el servidor.

## Fuentes y licencia

Consulta el [manual y las referencias de datos](N0ctivex/LEEME.txt) para conocer el uso de AzerothCore, Astrolabe, pfQuest, Mapster y los archivos de interfaz de WoW. Este proyecto es independiente de Blizzard Entertainment y Warmane.

El proyecto aún no tiene una licencia de distribución definida. Los materiales de terceros conservan sus condiciones de uso.
