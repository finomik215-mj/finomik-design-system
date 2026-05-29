# 06 — Aplicaciones

Especificaciones de cómo aplicar la identidad de Finomik en cada canal.

---

## Posts de LinkedIn

Finomik usa 6 formatos fijos de contenido. Cada formato tiene sus propias especificaciones visuales.

### Especificaciones generales para todos los formatos

| Parámetro | Valor |
|---|---|
| Dimensiones imagen | 1200 x 627px (landscape) o 1080 x 1080px (cuadrado) |
| Fondo principal | `#0B3064` o `#FFFFFF` |
| Fuente | Montserrat |
| Logo | Siempre presente, esquina inferior derecha, versión según fondo |
| Onda | Presente como elemento decorativo inferior |

### Los 6 formatos

| Archivo | Formato | Fondo | Texto principal |
|---|---|---|---|
| `noticia_financiera.md` | Noticia Financiera | `#0B3064` | Blanco, Montserrat ExtraBold |
| `frase_iconica.md` | Frase Icónica | `#0B3064` o `#FFFFFF` | Comillas grandes, Black 900 |
| `dato_impactante.md` | Dato Impactante | `#0B3064` | Número grande en Black 900, blanco |
| `error_financiero.md` | Error Financiero | `#FFFFFF` | `#0B3064`, con icono de alerta |
| `concepto_mes.md` | Concepto del Mes | `#0B3064` | Blanco, con etiqueta de categoría |
| `nueva_funcionalidad.md` | Nueva Funcionalidad | `#3E5374` | Blanco, con screenshot o ilustración |

---

## Firma de email

### Estructura

```
[Logo horizontal Finomik — 160px de ancho, fondo blanco]

Nombre Apellido
Cargo — Finomik
---
email@finomik.com | +34 XXX XXX XXX
finomik.com
```

### Especificaciones técnicas

| Parámetro | Valor |
|---|---|
| Fuente | Arial o Helvetica (Montserrat no funciona en todos los clientes) |
| Nombre y cargo | Bold, 14px, color `#0B3064` |
| Datos de contacto | Regular, 12px, color `#3C4C67` |
| Separador | Línea horizontal, 1px, color `#C8D0DD` |
| Ancho total | Máximo 500px |

---

## Presentaciones

### Portada

- Fondo: `#0B3064`
- Logo: horizontal, versión fondo oscuro, centrado o esquina superior izquierda
- Título: Montserrat Black 900, 44-54pt, blanco
- Subtítulo: Montserrat ExtraBold 800, 24pt, `#C8D0DD`
- Onda: en la parte inferior de la portada, color `#3E5374`

### Diapositiva de contenido

- Fondo: `#FFFFFF`
- Título de sección: Montserrat ExtraBold 800, 28-32pt, `#0B3064`
- Cuerpo / bullets: Montserrat Regular 400, 18-20pt, `#3C4C67`
- Cabecera: banda de 60px en `#0B3064` con logo pequeño en blanco (esquina derecha)
- Pie de página: `#C8D0DD`, 30px, texto de soporte en 10pt

### Diapositiva de cierre

- Fondo: `#0B3064`
- Logo: grande, centrado, versión fondo oscuro
- Texto: "finomik.com" en Montserrat Regular, blanco
- Onda: decorativa en la parte inferior, color `#3E5374`

---

## Documentos (propuestas, contratos)

### Cabecera

| Parámetro | Valor |
|---|---|
| Banda superior | `#0B3064`, 20mm de alto |
| Logo | Horizontal fondo oscuro, 40mm de ancho, centrado verticalmente en la banda |
| Título del documento | Montserrat ExtraBold, 18pt, `#0B3064`, debajo de la banda |

### Pie de página

| Parámetro | Valor |
|---|---|
| Línea separadora | 0.5pt, `#C8D0DD` |
| Texto | finomik.com | Nombre del documento | Página X de Y |
| Fuente | Montserrat Regular, 9pt, `#8F9EB7` |

---

## Plataforma (UI)

### Botones

| Tipo | Fondo | Texto | Border radius | Fuente |
|---|---|---|---|---|
| Primario | `#0B3064` | `#FFFFFF` | 8px | Montserrat ExtraBold 800, 14px |
| Secundario | `#FFFFFF` | `#0B3064` | 8px | Montserrat ExtraBold 800, 14px, borde `#0B3064` 1.5px |
| Hover primario | `#114076` | `#FFFFFF` | 8px | igual |
| Deshabilitado | `#C8D0DD` | `#8F9EB7` | 8px | igual |

### Fondos de sección

| Contexto | Color |
|---|---|
| Fondo general de la app | `#FFFFFF` |
| Cabecera / navbar | `#0B3064` |
| Sección destacada | `#0B3064` |
| Tarjeta / card | `#FFFFFF` con borde `#C8D0DD` 1px |
| Fondo alternativo claro | `#C8D0DD` al 30% de opacidad |

### Onda en la interfaz

- Usar como separador entre el hero (`#0B3064`) y el contenido (`#FFFFFF`)
- Altura recomendada en web: 100-140px
- Siempre `preserveAspectRatio="none"` para adaptarse al ancho de pantalla
