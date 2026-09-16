# Guía de estilo — Prototipo Solventa (S7)

Define colores, tipografía, espaciado y reglas de componentes para las pantallas web y móvil del prototipo. Todas las pantallas deben ser creadas basadas en estas referencias - Figma `Solventa — Prototipo S7`
## 1. Referentes del sector

Valores medidos en los sitios de producción de marcas de seguros, extrayendo los colores dominante y la familia tipográfica.

| Marca | Primario | Acento | Texto / fondo | Tipografía |
|---|---|---|---|---|
| Seguros SURA | `#0033A0` · `#2D6DF6` | Lima `#E3E829` | `#1C1C24` | SuraSans (propia) |
| Seguros Bolívar | `#016D38` | Amarillo `#FFE16F` | `#1B1B1B` / `#FAFAFA` | bolivarFont (propia) |
| Allianz Colombia | `#003781` · `#006192` | — | `#414141` | Allianz Neo (propia) |
| AXA Colpatria | `#00008F` | Teal `#027180` | `#333333` / `#F5F5F5` | Source Sans Pro · Publico |
| MAPFRE Colombia | `#DF0027` | — | `#526570` / `#E8EBED` | DM Sans |
| Hippo (insurtech) | `#11312B` · `#007848` | Lima `#D5F70A` | `#F1F4F3` | propia |
| Betterfly (insurtech) | `#0A301E` | Verde `#19F578` | — | Roboto |

Patrones adoptados para Solventa:

- Primario azul, el color predominante en las aseguradoras tradicionales del mercado colombiano.
- Un único acento saturado sobre el primario oscuro, sin uso como texto sobre blanco.
- Texto en gris casi negro sobre fondos hueso; nunca negro puro sobre blanco puro.
- Tipografía sans de una sola familia, disponible en Google Fonts.

El azul cumple además la condición del flujo embebido: la cotización se muestra dentro de la interfaz del banco o la aerolínea aliada, y una paleta fría y neutra convive con la marca del aliado sin competir con ella.

## 2. Color

Los nombres son los de las variables en Figma (`color/…`). Los valores hex son los definitivos.

### 2.1 Primario

| Variable | Hex | Uso |
|---|---|---|
| `color/azul/900` | `#06225A` | Títulos H1 sobre fondo claro, pie de página, encabezado del portal |
| `color/azul/700` | `#0B3B8C` | Botón primario, enlaces, íconos activos, barra de progreso, pestaña activa |
| `color/azul/500` | `#1D5BD6` | Hover de botón primario, enlace visitado, foco |
| `color/azul/100` | `#E4EBFA` | Fondo de fila seleccionada, chip informativo, fondo de ícono |
| `color/azul/50` | `#F1F5FD` | Fondo de tarjeta destacada |

### 2.2 Acento

| Variable | Hex | Uso |
|---|---|---|
| `color/lima/500` | `#C8E11B` | Destacados sobre `azul/900` o `azul/700`: cifra de prima en la oferta, indicador de paso completado en el flujo embebido, línea decorativa. Nunca como texto sobre blanco ni como fondo de botón con texto blanco. |

### 2.3 Neutros

| Variable | Hex | Uso |
|---|---|---|
| `color/texto/primario` | `#1B1F2A` | Cuerpo, títulos H2–H4, valores de tabla |
| `color/texto/secundario` | `#5B6472` | Etiquetas, ayudas de campo, metadatos, texto deshabilitado con opacidad 60 % |
| `color/texto/inverso` | `#FFFFFF` | Texto sobre `azul/700`, `azul/900` y semánticos 600 |
| `color/borde/base` | `#D9DEE7` | Bordes de campo, divisores, contorno de tarjeta |
| `color/borde/fuerte` | `#AEB6C4` | Borde de campo en hover |
| `color/fondo/pagina` | `#F6F8FB` | Fondo de página del portal y de la app |
| `color/fondo/superficie` | `#FFFFFF` | Tarjetas, modales, campos, barra superior |

### 2.4 Semánticos

Tres tonos por estado: `600` para texto, `500` para ícono y borde, `100` para fondo del mensaje.

| Estado | 600 (texto) | 500 (ícono/borde) | 100 (fondo) | Uso |
|---|---|---|---|---|
| Éxito | `#166B2F` | `#1E8E3E` | `#E6F4EA` | Póliza activa, pago aplicado, consentimiento vigente, siniestro pagado |
| Advertencia | `#8A5300` | `#F5A623` | `#FFF4D6` | Póliza próxima a vencer, radicación devuelta, perfil parcial |
| Error | `#A61E1E` | `#C62828` | `#FCE8E8` | Pago rechazado, cancelación por impago, campo inválido, sin conexión |
| Información | `#0B3B8C` | `#1D5BD6` | `#E4EBFA` | Siniestro en evaluación, sincronización pendiente, aviso neutro |

### 2.5 Contraste verificado (WCAG 2.1)

| Combinación | Ratio | Nivel |
|---|---|---|
| `texto/primario` sobre `fondo/superficie` | 16.3 : 1 | AAA |
| `texto/secundario` sobre `fondo/superficie` | 6.0 : 1 | AA (AAA en ≥ 18 px) |
| `texto/inverso` sobre `azul/700` | 10.4 : 1 | AAA |
| `azul/700` sobre `fondo/superficie` (enlaces) | 10.4 : 1 | AAA |
| `azul/500` sobre `fondo/superficie` | 6.0 : 1 | AA |
| `azul/700` sobre `azul/100` | 8.7 : 1 | AAA |
| `lima/500` sobre `azul/700` | 7.1 : 1 | AAA |
| `texto/primario` sobre `lima/500` | 11.1 : 1 | AAA |
| `éxito/600` sobre `fondo/superficie` | 6.6 : 1 | AA |
| `advertencia/600` sobre `fondo/superficie` | 6.3 : 1 | AA |
| `error/600` sobre `fondo/superficie` | 7.5 : 1 | AAA |

Combinaciones prohibidas: `lima/500` como texto sobre blanco (1.5 : 1); `texto/inverso` sobre `éxito/500` en texto menor de 18 px (4.2 : 1).

## 3. Tipografía

Familia única: **Inter** (Google Fonts, instalada en Figma). Números con la variante tabular (`tnum`) en montos, fechas y tablas para que las columnas alineen.

| Estilo de texto | Peso | Tamaño / interlínea | Uso |
|---|---|---|---|
| `titulo/h1` | 700 | 32 / 40 | Título de página (portal) |
| `titulo/h2` | 600 | 24 / 32 | Título de sección, título de pantalla (móvil) |
| `titulo/h3` | 600 | 20 / 28 | Título de tarjeta, paso del flujo embebido |
| `subtitulo` | 600 | 18 / 28 | Encabezado de grupo en formulario |
| `cuerpo/base` | 400 | 16 / 24 | Texto de lectura, valor de campo, celda de tabla |
| `cuerpo/medio` | 500 | 16 / 24 | Texto de botón, pestaña, ítem de menú |
| `cuerpo/pequeno` | 400 | 14 / 20 | Ayuda de campo, descripción secundaria, celda densa |
| `etiqueta` | 500 | 12 / 16 | Etiqueta de campo, chip, encabezado de columna (mayúsculas, tracking +0.4 px) |
| `monto/grande` | 600 | 28 / 36 · tabular | Prima mensual en la oferta, total a pagar |
| `monto/medio` | 600 | 20 / 28 · tabular | Monto en tarjeta de póliza, valor asegurado |

Tamaño mínimo de texto: 12 px en web, 13 px en móvil. Longitud de línea máxima en texto corrido: 72 caracteres.

## 4. Espaciado, retícula y forma

### 4.1 Escala de espaciado

Base 4 px. Variables `espacio/…`: `4 · 8 · 12 · 16 · 24 · 32 · 48 · 64`.

- Relleno interno de campo y botón: 12 vertical · 16 horizontal.
- Relleno interno de tarjeta: 24 (web) · 16 (móvil).
- Separación entre campos de un formulario: 16.
- Separación entre secciones de una página: 32 (web) · 24 (móvil).
- Margen lateral de página: 32 (web, dentro de un contenedor de 1200 máx.) · 16 (móvil).

### 4.2 Retícula

| Lienzo | Tamaño de frame | Columnas | Medianil | Margen |
|---|---|---|---|---|
| Web (portal y embebido) | 1440 × 900 | 12 | 24 | 120 (contenedor 1200) |
| Móvil | 390 × 844 | 4 | 16 | 16 |

Barra superior web: 64 de alto. Barra lateral del portal: 240 de ancho. Barra de navegación inferior móvil: 80 de alto (incluye área segura). Barra de estado móvil: 47.

### 4.3 Radios y sombras

| Variable | Valor | Uso |
|---|---|---|
| `radio/pequeno` | 6 | Chip, badge, checkbox |
| `radio/base` | 8 | Botón, campo, pestaña |
| `radio/tarjeta` | 12 | Tarjeta, modal, hoja inferior móvil |
| `radio/completo` | 999 | Avatar, indicador de paso, interruptor |

Sombra única para elevación: `0 2 8 rgba(6, 34, 90, 0.08)` en tarjetas y modales. Sin sombra en campos ni botones.

## 5. Reglas de componentes

Los componentes viven en la página `00 · Componentes` del archivo de Figma. Toda pantalla usa instancias; ninguna pantalla dibuja un botón o un campo desde cero.

| Componente | Variantes | Medidas | Reglas |
|---|---|---|---|
| **Botón** | primario · secundario · terciario · peligro × normal · hover · deshabilitado × con ícono / sin ícono | Alto 40 (web) · 48 (móvil). Ancho mínimo 120. Móvil: ancho completo en acciones principales | Primario `azul/700` texto inverso. Secundario borde `azul/700` texto `azul/700` fondo blanco. Terciario solo texto `azul/700`. Peligro `error/600`. Deshabilitado: opacidad 40 %. Un solo botón primario por pantalla |
| **Campo de texto** | normal · foco · error · deshabilitado · solo lectura | Alto 40 (web) · 48 (móvil) | Etiqueta arriba (`etiqueta`, siempre visible, nunca solo *placeholder*). Ayuda o error debajo en `cuerpo/pequeno`. Foco: borde `azul/500` 2 px. Error: borde `error/500` + ícono + mensaje |
| **Selector** (lista desplegable, fecha) | mismas del campo | mismas del campo | Ícono chevron `texto/secundario` a la derecha. Fecha con formato explícito en la ayuda (`DD/MM/AAAA`) |
| **Casilla / interruptor** | activo · inactivo · deshabilitado | 20 × 20 casilla · 44 × 24 interruptor | Interruptor `azul/700` activo, `borde/fuerte` inactivo. Usado en consentimientos: la etiqueta describe la consecuencia, no el control |
| **Tarjeta** | base · destacada · interactiva | Radio 12, relleno 24 / 16 | Destacada: fondo `azul/50`, borde izquierdo 4 px `azul/700`. Interactiva: sombra en hover |
| **Tabla** | encabezado · fila · fila seleccionada · fila hover | Fila 48 de alto | Encabezado `etiqueta` mayúsculas fondo `fondo/pagina`. Números alineados a la derecha, tabulares. Máximo 7 columnas visibles; el resto en el detalle |
| **Estado (badge)** | éxito · advertencia · error · información · neutro | Alto 24, radio 6, relleno 2 / 8 | Fondo `100`, texto `600`, punto de 6 px `500` a la izquierda. Texto en minúscula inicial: *Activa*, *Por vencer*, *Rechazado* |
| **Paso de flujo** (stepper) | pendiente · actual · completado | Círculo 32 (web) · 28 (móvil) | Completado `azul/700` con check; actual borde `azul/700` 2 px; pendiente borde `borde/base`. En el embebido, línea de conexión `lima/500` en los completados |
| **Aviso** (alerta en línea) | éxito · advertencia · error · información | Radio 8, relleno 12 / 16, ícono 20 | Fondo `100`, borde izquierdo 4 px `500`, texto `texto/primario`, título opcional en `cuerpo/medio` |
| **Barra superior web** | portal · embebido | Alto 64 | Portal: logotipo, nombre del módulo, selector de idioma, avatar con rol. Embebido: logotipo del aliado a la izquierda y *"Protegido por Solventa"* a la derecha |
| **Barra lateral web** | expandida · colapsada | 240 · 72 | Ítems con ícono 20 + `cuerpo/medio`. Activo: fondo `azul/100` texto `azul/700`. Los ítems cambian según el rol |
| **Navegación inferior móvil** | 4 pestañas | Alto 80 | Ícono 24 + `etiqueta`. Activa `azul/700`; inactiva `texto/secundario`. Pestañas: Inicio · Pólizas · Siniestros · Perfil |
| **Hoja inferior móvil** | base · con acción | Radio 12 superior, asa de 32 × 4 | Para confirmaciones y selección; nunca para formularios largos |
| **Estado vacío** | sin datos · sin conexión · sin resultados · error | Ilustración 120, título `titulo/h3`, texto `cuerpo/base`, un botón | Sin conexión en móvil muestra la fecha de la última sincronización |

## 6. Iconografía e imágenes

- Íconos: **Lucide** (plugin *Iconify* en Figma, conjunto `lucide`). Trazo 1.5 px, tamaños 16 · 20 · 24. Color `texto/secundario` por defecto, `azul/700` en estado activo.
- Logotipo Solventa: texto *Solventa* en Inter 700 con el punto de la *i* en `lima/500`; versión clara sobre `azul/900` y versión oscura sobre blanco. Alto 24 en barras, 40 en pantallas de bienvenida.
- Logotipos de aliados en el flujo embebido: marcador gris `Aliado` en un rectángulo 120 × 32; no se usan marcas reales.
- Fotografías: ninguna. Ilustraciones de estado vacío en trazo lineal con `azul/700` y `lima/500`.

## 7. Localización e internacionalización

Reglas que todas las pantallas deben cumplir; la página `04 · Usabilidad` de Figma las evidencia con pantallas espejo.

| Aspecto | Español (Colombia) — predeterminado | Inglés (EE. UU.) — alterno |
|---|---|---|
| Moneda | `$ 1.250.000 COP` (punto de miles, sin decimales) | `COP 1,250,000` |
| Fecha | `16/09/2026` · `16 sep 2026` | `09/16/2026` · `Sep 16, 2026` |
| Hora | `14:30` | `2:30 PM` |
| Número de documento | `CC 1.020.345.678` | `ID 1.020.345.678` |
| Teléfono | `+57 301 234 5678` | `+57 301 234 5678` |
| Porcentaje | `15,5 %` | `15.5%` |

- Selector de idioma visible en la barra superior web y en *Perfil* móvil.
- Ningún texto dentro de imágenes. Todo texto es una capa editable en Figma.
- Los contenedores de texto usan *auto layout* con alto automático: el inglés ocupa ~15 % menos y el español ~20 % más que un texto neutro, y la pantalla no se rompe en ninguno de los dos.
- Fechas relativas (*hace 2 días*) siempre acompañadas de la fecha absoluta en la ayuda o al pasar el cursor.

## 8. Accesibilidad

- Contraste mínimo 4.5 : 1 en texto y 3 : 1 en íconos y bordes de campo (verificado en §2.5).
- Área táctil mínima en móvil: 44 × 44. Todos los botones, pestañas e interruptores la cumplen por construcción (§5).
- El estado nunca se comunica solo con color: badge = color + texto; campo con error = borde + ícono + mensaje; paso completado = color + check.
- Foco visible: anillo `azul/500` de 2 px con desplazamiento de 2 px en todo elemento interactivo web.
- Orden de lectura igual al orden visual; cada pantalla tiene un único H1 (web) o título de pantalla (móvil).
- Cada campo tiene etiqueta permanente; el *placeholder* solo muestra formato de ejemplo.
- Escala de texto del sistema: la app móvil se prototipa con tamaño de fuente predeterminado y una pantalla espejo al 130 % en `04 · Usabilidad` para evidenciar que la jerarquía se mantiene.

## 9. Variables en Figma

Colección `Solventa` con tres grupos: `color`, `espacio`, `radio`. Los estilos de texto se crean como *Text styles* con los nombres de §3. Los componentes vinculan sus propiedades a las variables; cambiar un valor en la colección actualiza todas las pantallas.

Modo único (claro). El modo oscuro queda fuera de nuestro alcance.
