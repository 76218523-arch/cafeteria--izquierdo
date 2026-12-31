# Informe de entrega — Café Alto Mayo

**Fecha de actualización:** 31 de diciembre de 2026  
**Autor de la página:** Anirson Inga Izquierdo  
**Proyecto:** Café Alto Mayo

## Correcciones solicitadas

1. **Cambio de precio:** el capuchino cambió de **S/ 8.00** a **S/ 8.50**. El precio anterior aparece tachado en rojo y el precio nuevo aparece en verde.
2. **Validación incorrecta:** al escribir `8,50` (con coma), el campo muestra una **X roja** e indica que se debe usar punto decimal.
3. **Validación correcta:** al escribir `8.50` (con punto), el campo muestra un **visto verde** y confirma que el precio está escrito correctamente.
4. **Historial:** se agregó el cambio de precio con fecha **31/12/2026**, mostrando el importe anterior en rojo y el nuevo en verde. El mismo cambio está documentado en `HISTORIAL_CAMBIOS.md`.
5. **Precio diferente de la plantilla:** el capuchino queda publicado a **S/ 8.50**, en lugar del precio anterior de **S/ 8.00**.
6. **Copia ZIP fechada:** se preparó una copia del proyecto con fecha **2026-12-31**.

## Archivos principales modificados

- `src/data/carta.yaml`: precio del capuchino actualizado a `8.50`.
- `src/components/Producto.astro`: presentación de los dos precios y validación de coma/punto.
- `src/pages/index.astro`: historial visible de cambios.
- `src/data/cafe.yaml`: nombre del autor actualizado.
- `HISTORIAL_CAMBIOS.md`: registro de la actualización.

## Comprobación pendiente

La versión de Node disponible durante la preparación fue `v22.16.0`, mientras que el proyecto declara como requisito `Node >=22.23.4`. Por eso no se declara aquí una compilación local verificada. Después de subir los archivos, se debe revisar la pestaña **Actions** de GitHub y confirmar que el flujo termine con el visto verde; luego abrir la página publicada y probar los dos ejemplos (`8,50` y `8.50`).
