# 05 — Iconografía y Elementos Gráficos

## Estilo de iconos

- **Tipo:** línea (stroke), no relleno sólido
- **Grosor de trazo:** 1.5px a 2px
- **Esquinas:** ligeramente redondeadas (stroke-linecap: round)
- **Tamaño base:** 24x24px (escalar en múltiplos: 16, 20, 24, 32, 48px)
- **Color:** siempre de la paleta oficial de Finomik

### Fuentes recomendadas

| Librería | URL | Por qué |
|---|---|---|
| Lucide Icons | https://lucide.dev | Línea limpia, bien mantenida, MIT license |
| Phosphor Icons | https://phosphoricons.com | Mayor variedad, mismo estilo |

### Qué evitar en iconos

- Iconos rellenos (filled) mezclados con iconos de línea
- Iconos con estilos mixtos (unos redondeados, otros angulares)
- Iconos de otras librerías que rompan la coherencia visual
- Emojis como sustitutos de iconos en la interfaz

---

## Onda de marca

La onda es el **elemento gráfico más característico de Finomik**. Aparece en la landing, presentaciones, documentos y plataforma para separar secciones y crear profundidad visual.

### Path SVG oficial

**Este path no se modifica nunca.** Solo cambia el color del atributo `fill`.

```svg
<svg viewBox="0 0 1440 160" preserveAspectRatio="none" xmlns="http://www.w3.org/2000/svg">
  <path
    d="M0,105 C200,185 750,-35 1440,90 L1440,160 L0,160 Z"
    fill="COLOR_INFERIOR"
  />
</svg>
```

### Combinaciones de color aprobadas

| Color superior (fondo) | Color inferior (onda) | Contexto |
|---|---|---|
| `#0B3064` | `#3E5374` | Uso principal, secciones hero |
| `#0B3064` | `#FFFFFF` | Transición a sección blanca |
| `#FFFFFF` | `#C8D0DD` | Separación suave entre secciones claras |
| Cualquier color de la paleta | Cualquier color de la paleta | Válido si hay suficiente contraste |

### Reglas de uso

1. La onda siempre va de izquierda a derecha: valle a la izquierda, cresta hacia el centro-derecha
2. **Nunca voltear horizontalmente**
3. **Nunca rotar ni distorsionar** el path
4. Usar `preserveAspectRatio="none"` para que se adapte al ancho del contenedor
5. La altura del SVG puede ajustarse según el espacio disponible (100px-200px es el rango habitual)

### Implementación CSS

```css
.wave-divider {
  width: 100%;
  overflow: hidden;
  line-height: 0;
}

.wave-divider svg {
  display: block;
  width: 100%;
  height: 120px; /* ajustar según contexto */
}
```

---

## Ilustraciones

Las ilustraciones de Finomik no existen todavía como activos definidos. Cuando se creen, deben seguir estas directrices:

- **Estilo:** flat, sin perspectiva isométrica
- **Paleta:** exclusivamente los azules de la paleta oficial
- **Sombras:** no usar. Si se necesita profundidad, usar variaciones de la paleta
- **Degradados:** suaves y dentro de la paleta, nunca fuera de ella
- **Qué evitar:** clipart genérico, ilustraciones de stock que no respeten la paleta, estilos cartoon infantiles
