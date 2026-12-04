# Auditoría — Desinflamá tu Panza · landing Impultienda · 2026-12-04

- **Modo:** 1 (antes de publicar).
- **Pieza:** `H:\CEREBRO EBOOKS\PRODUCTOS\desinflama-tu-panza\landing\landing-impultienda.html`, con su vista previa en `landing/preview.html`.
- **Objetivo:** vender el recetario a $14.999 (tachado $29.999), con tráfico frío de Meta, en Argentina.
- **Comparación:** la landing de la Biblia de la Limpieza sacó 5,5 (fricción sin verificar). Ese producto tuvo 46 inicios de pago y 0 ventas al 3/12, así que el cuello de botella estuvo en el checkout y no en la página.

## Rúbrica 6 — Embudo / landing

| Criterio | Peso | Nota | Por qué | Arreglo |
|---|---|---|---|---|
| ⛔ Coherencia con el anuncio | 2 | 7 | Todavía no hay anuncios (paso 6). Igual, la promesa del hero ("comé rico, casero y liviano, 150 recetas sin TACC y sin azúcar") es la que van a usar los ángulos del brief. | Cuando estén los anuncios, cada ángulo tiene que caer en un hero que repita su palabra clave. Si gana el ángulo "cena en 20 min", hacer una variante del H1 que lo diga. |
| Titular + promesa | 2 | 7 | Es específico y creíble (150 recetas, sin TACC, más de 90 en 20 min). Le falta un resultado que se sienta, y no tiene plazo. | H1 alternativo para test A/B: «Comida casera que no te deja pesado: 150 recetas sin TACC y sin azúcar añadido, más de 90 en 20 minutos». |
| Oferta | 2 | 8 | El stack es claro: el recetario, el plan de 7 días, 4 bonos con valor de referencia, garantía de 7 días y el "por qué ahora" del bono de Fiestas en diciembre. Los bumps van en el checkout. | Del 26/12 en adelante sacar el bono de Fiestas o cambiarlo por otro de temporada, para no dejar una urgencia vencida. |
| Prueba | 1 | 4 | Todavía no hay reseñas, y está bien que no se inventen. La muestra de 3 recetas completas demuestra el producto, pero no hay prueba social. | Sumar un video corto scrolleando el PDF por dentro (está en las hipótesis de PATRONES). Pedir reseña el día 8 del post-compra y sumar solo las reales, con permiso. |
| ⛔ Fricción | 2 | 6 | En 375 px anda: no hay scroll horizontal, no hay errores de consola, el botón fijo aparece después del mockup y los precios salen de los tokens o del respaldo. Lo que falta: las imágenes todavía no están alojadas (`CONFIG.assets` es local), el checkout no está probado y en la Biblia justamente se cayó ahí. | Antes de pautar: subir `deploy-assets/`, poner la URL absoluta y hacer una compra de prueba completa desde el celular. Revisar que el checkout muestre la tapa y el precio, y apagar la prueba social falsa y los contadores del template. |
| Seguimiento | 1 | 3 | Todavía no hay pixel, ni bumps cargados, ni secuencia post-compra (es el paso 8). | Cargar el pixel con los eventos ViewContent e InitiateCheckout, configurar los 4 bumps a $4.999 y conectar la secuencia del paso 8. |

**Total: 6,3**, sin veto: ningún criterio ⛔ quedó en 4 o menos.

## Alertas de políticas (/revisor-politicas-meta)

| Frase o elemento | Riesgo | Por qué | Qué se hizo |
|---|---|---|---|
| Nombre «Desinflamá tu Panza» | Medio | El nombre insinúa un resultado de salud (trampa 2). En la landing va como nombre del producto, sin promesa. | Se deja (es decisión de Mariano). En los anuncios **no** se usa como titular ni como promesa. |
| «Botón de arrepentimiento al pie» con el link vacío | Medio | La página anunciaba algo que no estaba (trampa 7), y además es obligatorio por ley en Argentina. | Ahora el texto se oculta solo mientras `arrepentimiento_url` esté vacío. Hay que cargarlo antes de publicar. |
| Valores tachados de los bonos | Bajo | Son valores de referencia, no precios que se cobraron alguna vez. | Se aclara "valor de referencia" en el subtítulo. Los bonos NO se cargan con precio en Impultienda, porque en la Biblia la suma del checkout no coincidía con la landing. |
| Dolores («Comer algo rico y quedar pesado…») | Bajo | Están en infinitivo y en general, sin decir "vos tenés". | Sin cambios. |
| Pie legal (no cura, no previene, no reemplaza al médico) | — | Está bien. | — |

Veredicto de políticas: **publicar con los cambios** (ya aplicados), cargando antes el link de arrepentimiento.

## Para cerrar
Con 3 días de pauta, traer visitas a la landing, inicios de pago, compras y la toma de cada bump. Con eso se completa la fila del registro.
