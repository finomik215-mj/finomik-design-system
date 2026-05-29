# 02 — Colores

## Colores primarios

Son los colores principales de Finomik. Deben estar presentes en todos los materiales.

| Nombre | HEX | RGB | CMYK | Uso |
|---|---|---|---|---|
| Azul Finomik | `#0B3064` | 11, 48, 100 | 89, 52, 0, 61 | Color principal: fondos, textos sobre blanco, botones primarios |
| Blanco | `#FFFFFF` | 255, 255, 255 | 0, 0, 0, 0 | Fondos limpios, texto sobre azul |

## Colores secundarios

Complementan al azul principal. Usar para capas, fondos de sección, elementos decorativos.

| Nombre | HEX | RGB | CMYK | Uso |
|---|---|---|---|---|
| Azul oscuro 2 | `#114076` | 17, 64, 118 | 86, 46, 0, 54 | Hover de botones, variante del primario |
| Azul pizarra | `#3C4C67` | 60, 76, 103 | 42, 26, 0, 60 | Textos secundarios, iconos |
| Azul medio | `#3E5374` | 62, 83, 116 | 47, 28, 0, 55 | Fondos de sección, color inferior de la onda |
| Azul suave | `#5574A7` | 85, 116, 167 | 49, 31, 0, 35 | Elementos interactivos, enlaces, etiquetas |
| Azul grisáceo | `#8F9EB7` | 143, 158, 183 | 22, 14, 0, 28 | Textos de soporte, bordes, placeholders |
| Azul claro | `#C8D0DD` | 200, 208, 221 | 10, 6, 0, 13 | Fondos suaves, separadores, fondos de tarjeta |

## Reglas de combinación

- Texto sobre fondo azul oscuro (`#0B3064`): usar blanco (`#FFFFFF`)
- Texto sobre fondo blanco: usar `#0B3064` o `#3C4C67`
- Nunca usar dos azules muy similares como fondo y texto
- La onda puede combinar cualquier par de colores de la paleta

## Accesibilidad (WCAG AA)

| Combinación | Ratio de contraste | Cumple AA |
|---|---|---|
| Blanco sobre #0B3064 | 10.2:1 | Si |
| #0B3064 sobre blanco | 10.2:1 | Si |
| #3C4C67 sobre blanco | 6.1:1 | Si |
| #8F9EB7 sobre blanco | 2.8:1 | No (solo decorativo) |

## Color de acento

El Dorado Finomik es el tercer color de marca. Se usa en todos los materiales y canales: plataforma, marketing, LinkedIn, presentaciones, documentos comerciales y UI.

| Nombre | HEX | RGB | CMYK | Uso |
|---|---|---|---|---|
| Dorado Finomik | `#F5C518` | 245, 197, 24 | 0, 20, 90, 4 | Botones CTA, badges de logro, etiquetas "Nuevo", estrellas, barras de progreso, highlights en textos, acentos decorativos, posts de LinkedIn, presentaciones, documentos comerciales, elementos de UI de la plataforma |

### Reglas de uso del acento

- Usar siempre sobre `#0B3064` o `#FFFFFF`. Nunca sobre azules secundarios.
- Texto sobre dorado: siempre `#0B3064`, nunca blanco (contraste insuficiente)
- Es un color de acento: aporta energia y llamada a la accion, pero los fondos principales siguen siendo azul y blanco

---

## Colores funcionales

Exclusivos de la plataforma. Nunca usar en marketing, LinkedIn, presentaciones ni documentos comerciales.

| Nombre | HEX | RGB | CMYK | Uso |
|---|---|---|---|---|
| Verde exito | `#166534` | 22, 101, 52 | 78, 0, 48, 60 | Respuesta correcta, logro completado, modulo superado |
| Rojo error | `#9b2335` | 155, 35, 53 | 0, 77, 66, 39 | Respuesta incorrecta, error en formulario |
| Ambar aviso | `#92400e` | 146, 64, 14 | 0, 56, 90, 43 | En progreso, aviso, elemento pendiente |

### Fondos de estado (para tarjetas y mensajes)

| Estado | Fondo | Borde | Texto |
|---|---|---|---|
| Exito | `#f0fdf4` | `#86efac` | `#166534` |
| Error | `#fff1f2` | `#fda4af` | `#9b2335` |
| Aviso | `#fffbeb` | `#fcd34d` | `#92400e` |

### Regla de uso

Estos colores comunican estados en la interfaz de la plataforma: resultados de tests, errores de formulario, logros y alertas. Fuera de ese contexto, usar siempre la paleta principal de azules.
