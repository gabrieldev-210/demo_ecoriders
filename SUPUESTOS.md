# SUPUESTOS — Demo de rediseño Ecoriders

**Fecha:** 11 de diciembre de 2026
**Modo:** demo / concepto, sin backend, sin datos reales y sin indexación.

Este archivo registra las decisiones tomadas durante la construcción, los datos
que quedaron **por confirmar** y los valores de ejemplo que el equipo debe
revisar antes de presentar la demo.

---

## 1. Decisiones generales

- Se construyó **un solo `index.html`** con CSS y JavaScript embebidos, sin
  librerías externas.
- Las tipografías Montserrat e Inter se descargaron en `woff2` y se sirven
  localmente desde `assets/fonts/`.
- Todos los logos e imágenes se copiaron a `assets/` con rutas relativas.
- La página incluye `meta robots="noindex, nofollow"` y la franja fija
  “Concepto de rediseño – propuesta de demostración”.
- No hay envío real de formularios, analítica, cookies, pagos ni conexión a
  WooCommerce.
- Los enlaces de WhatsApp y teléfono son reales y abren la app o el marcador.
- Las secciones del menú son anclas internas de la misma página.

---

## 2. Datos de producto y conflictos

Los datos salen de `ecoriders/content/productos/catalogo.md`. Cuando hay
conflicto o falta información, la UI muestra **“Ficha por confirmar”** o
**“Consultar”**, nunca un valor inventado.

| Modelo | Situación | Cómo se muestra en la demo |
| --- | --- | --- |
| **Busca moro 2000** | El sitio muestra un precio de 175 pesos y una imagen que no corresponde al modelo; faltan specs. | Sin precio, sin specs, imagen placeholder y etiqueta “Ficha por confirmar”. |
| **KZ 3000** | La ficha contradice la potencia (30,000 W frente a 1,500 W) y está agotada. | Sin precio, potencia “Consultar”, etiqueta “Ficha por confirmar” y “Agotada”. |
| **Power Deli** | La potencia aparece como 1,500 W y 1,000 W; está agotada. | Sin precio, potencia “Consultar”, etiqueta “Ficha por confirmar” y “Agotada”. |
| **X-Man** | La ficha mezcla motor de 60 V con batería de 72 V. | Motor y batería “Consultar”, etiqueta “Ficha por confirmar”. |
| **Busca Moro** | La ficha dice 160 km; la FAQ menciona 125 km. | Se muestra 160 km con una nota en la ficha. No se usa la cifra en el hero ni en claims. |

### Datos que no se publicaron por falta de confirmación
- Garantía (vehículo, motor, batería).
- Financiamiento general y requisitos.
- Horarios de tienda y taller.
- Sucursales adicionales y coordenadas exactas.
- Tiempo de carga, peso, capacidad de carga, frenos y suspensión.
- Reseñas reales, fotos de clientes y cifras de ventas.
- Términos, privacidad y aviso legal definitivos.

### Categorías de uso usadas en el filtro
La fuente original mezcla tipo de vehículo y uso. Para la demo se asignó un uso
principal a cada modelo:

- **Ciudad (10):** Navi, Vesla SLA, SG03, Super CG, TK-2000, X-Man, Surfing Go,
  Dylan My Love, X4, SG05.
- **Delivery (3):** Eco Tank, ZZW, Power Deli.
- **Carretera (5):** Busca Moro, Busca moro 2000, CG Sport, KZ 3000, KZ-2000.

Esta asignación es una decisión de demo; debe validarse con el equipo comercial.

---

## 3. Calculadora de ahorro

La calculadora es una **estimación editable**, no una promesa de ahorro. Los
valores iniciales son de ejemplo y se pueden cambiar en pantalla.

| Parámetro | Valor inicial | Unidad |
| --- | --- | --- |
| Kilómetros al mes | 900 | km |
| Precio del galón | 300 | RD$ |
| Rendimiento de la moto de gasolina | 100 | km/galón |
| Consumo eléctrico | 4 | kWh/100 km |
| Costo del kWh | 12 | RD$ |

### Fórmulas
```
Gasto gasolina/mes   = (km al mes ÷ km por galón) × precio del galón
Gasto electricidad/mes = (km al mes ÷ 100) × kWh/100 km × precio del kWh
Ahorro/mes           = gasto gasolina − gasto electricidad
Ahorro/año           = ahorro/mes × 12
```

- Si el resultado es negativo, la app muestra “Sin ahorro” y explica que, con
  esos valores, la gasolina cuesta menos.
- No incluye mantenimiento, seguro, financiamiento, impuestos ni otros costos.
- Los valores iniciales **no** son tarifas oficiales ni datos validados por
  Ecoriders.

---

## 4. Placeholders visibles

| Elemento | Tratamiento |
| --- | --- |
| Reseñas | Tarjetas con la etiqueta “Ejemplo – reemplazar con reseñas reales” y la nota “Reseña simulada”. |
| Horario | “Por confirmar con Ecoriders”. |
| Mapa | Ilustración de referencia con la nota “Mapa de ejemplo; coordenadas por confirmar”. |
| Términos, privacidad y aviso legal | Modales con “Texto de ejemplo – pendiente de aprobación legal”. No se inventaron cláusulas. |
| Blog | Tres artículos de ejemplo; al abrirlos se indica que el contenido final se redactará con datos validados. |
| Imagen de Busca moro 2000 | Placeholder de marca con “Imagen por confirmar”. |
| Datos de producto conflictivos | “Ficha por confirmar” / “Consultar”. |

---

## 5. Imágenes

- Logo verde, logo blanco y favicon: archivos oficiales del sitio.
- Imágenes de producto: las disponibles hoy en el sitio. Algunas incluyen texto
  promocional incrustado (por ejemplo, KZ-2000, Busca Moro y TK-2000).
- Imágenes de campaña: `hero-wall2`, `hero-wall3` y `power-deli-3`.
- **Recomendación:** hacer una sesión fotográfica consistente con los 18 modelos
  antes de presentar la versión final.

---

## 6. Decisiones de interacción

- **Comparador:** máximo 3 modelos. Se abre en un modal y muestra una tabla con
  precio, autonomía, velocidad, motor, batería, uso, stock y estado de la ficha.
- **Ficha de producto:** modal con datos, nota de confirmación, CTA de WhatsApp y
  Test Ride.
- **Test Ride:** formulario con validación inline, fecha mínima de hoy y
  apertura de WhatsApp con el mensaje prellenado. No hay backend: el usuario
  revisa el mensaje y pulsa Enviar en WhatsApp. Al elegir un modelo desde una
  ficha, se precarga en el formulario.
- **Newsletter:** validación de correo y consentimiento; confirmación simulada.
- **Menú móvil:** panel a pantalla completa con foco atrapado, cierre con Esc y
  retorno de foco.
- **Modales:** cierre con Esc, clic en el fondo o botón de cierre; foco atrapado.
- **Animaciones:** aparición al hacer scroll y hover sutil; se desactivan con
  `prefers-reduced-motion`.

---

## 7. Verificación ejecutada

| Prueba | Resultado |
| --- | --- |
| Cadenas prohibidas (`RD$ 175.00`, `Benenifios`, `Lorem`, `TODO`, `href="#"`) | 0 coincidencias. |
| Capturas a 360, 390 y 1280 px | Revisadas; sin desbordes horizontales. |
| Filtros | 18 / 10 / 3 / 5 modelos correctos. |
| Orden por precio | Menor: SG03; mayor: Busca Moro. |
| Comparador | Abre con 2 modelos, muestra tabla y limita a 3. |
| Ficha de producto | Abre y cierra correctamente. |
| Test Ride | 4 errores al enviar vacío; con datos válidos abre WhatsApp con nombre, teléfono, modelo, fecha y sucursal. |
| Calculadora | Rangos validados, estado neutro con campos vacíos o inválidos y formato `RD$` consistente. |
| Selector de modelo | Opción inicial “Selecciona un modelo”; selección manual y precarga desde ficha reflejadas en la confirmación. |
| Flotantes / Test Ride | En móvil se ocultan al entrar en la sección para no tapar el formulario. |
| Transición Cómo funciona → Nosotros | Padding reducido, pasos uniformes y ancla con 16 px de separación bajo el header. |
| Contacto → footer | Mapa estirado a la altura del bloque de contacto; sin hueco entre `main` y footer. |
| WhatsApp del comparador | Mensaje con “Ecoriders” y estado de disponibilidad de cada modelo. |
| Newsletter | Error con correo inválido; confirmación simulada con datos válidos. |
| Menú móvil | Abre, actualiza `aria-expanded`, cierra con Esc. |
| Teclado | Primer Tab enfoca “Saltar al contenido” con foco visible. |
| Foco en modales | El foco queda atrapado; Esc cierra y devuelve el foco al botón que abrió. |
| Privacidad en formularios | Abre el modal sin marcar la casilla de consentimiento. |
| Movimiento reducido | Los 47 elementos con animación quedan visibles y el pin del mapa no se anima. |
| Dependencias | 0 librerías externas; fuentes locales; 0 peticiones externas al cargar. |
| Consola | Sin errores. |
| Axe (WCAG 2.0/2.1 A y AA) | 0 violaciones a 360, 390 y 1280 px. |
| Lighthouse | No ejecutado; no se disponía de una corrida fiable en el entorno. |

### 7.1 Estado de la revisión visual

| # | Fix | Cambio aplicado | Estado |
| --- | --- | --- | --- |
| 1 | Calculadora de ahorro | Rangos `min`/`max`/`step`, validación de positivos, debounce de 200 ms, estado neutro (“—”) y `Intl.NumberFormat('es-DO')`. | **Completado** |
| 2 | Selector de modelo | Opción inicial “Selecciona un modelo”, selección persistente y flotantes ocultos en la sección de Test Ride en móvil. | **Completado** |
| 3 | Cómo funciona → Nosotros | `padding-bottom` de 64 px, `padding-top` de 72 px en desktop; pasos de 200 px y transición móvil de 40 + 48 px. | **Completado** |
| 4 | Contacto → footer | `padding-bottom` de 51.2 px en desktop y 32 px en móvil; mapa con altura igual al bloque de contacto; gap `main` → footer de 0. | **Completado** |
| 5 | WhatsApp del comparador | Mensaje con “Ecoriders” y resumen de estado: disponible, agotada, ficha por confirmar y precio por confirmar. | **Completado** |

**Evidencia de la última corrida:**
- Calculadora por defecto: `RD$ 27,216.00` al año y `RD$ 2,268.00` al mes.
- Rendimiento inválido (1 km/galón): resultado “—” y campo marcado; campo vacío: “—” sin marcar error.
- Valores extremos válidos (300 km/galón, 0.5 kWh/100 km, RD$ 0.10/kWh): `RD$ 10,794.60`, sin cifras infinitas.
- Comparador (KZ-2000, KZ 3000, X-Man): mensaje con “Ecoriders” y estados de cada modelo.
- Ancla `#nosotros`: 16 px de separación bajo el header.
- Sin desbordes horizontales ni errores de consola a 360, 390 y 1280 px.
- Axe: 0 violaciones WCAG 2.0/2.1 A y AA.

### 7.2 Envío de Test Ride a WhatsApp

| Aspecto | Implementación | Estado |
| --- | --- | --- |
| Validación | Se mantienen las validaciones de nombre, teléfono, fecha y consentimiento antes de abrir WhatsApp. | **Completado** |
| Mensaje | Se abre `wa.me/18097926650` con nombre, teléfono, modelo, fecha y sucursal, codificado con `encodeURIComponent`. | **Completado** |
| Confirmación | Se muestra “Solicitud lista para WhatsApp” y un botón para reabrir el mensaje si el navegador bloquea la ventana. | **Completado** |
| Alcance | No hay backend ni envío automático: el usuario revisa y pulsa Enviar dentro de WhatsApp. | **Documentado** |

**Verificación:** envío vacío → 4 errores y 0 aperturas; envío válido → URL de WhatsApp con los datos de la solicitud; botón de respaldo → segunda apertura; reset → formulario limpio y modelo vacío.

---

## 8. Pendientes antes de presentar

1. Validar precios, autonomía, potencia, batería y stock con Ecoriders.
2. Confirmar las fichas de Busca moro 2000, KZ 3000, Power Deli y X-Man.
3. Reemplazar la imagen de Busca moro 2000 y hacer fotos consistentes.
4. Confirmar horarios, mapa, sucursales y correos.
5. Reemplazar reseñas de ejemplo por reseñas reales autorizadas.
6. Definir textos legales aprobados.
7. Ajustar los valores iniciales de la calculadora o etiquetarlos como ejemplo.
8. Confirmar condiciones de financiamiento antes de mencionarlas.
9. Validar la asignación de uso (Ciudad / Delivery / Carretera).
10. Revisar la demo con el equipo comercial y medir comentarios.

---

## 9. Cómo actualizar los datos

Los productos viven en un solo array `PRODUCTOS`, al inicio del `<script>` de
`index.html`. Cada objeto tiene:

```js
{
  id, nombre, tipo, uso, precio, autonomia, autonomiaMax,
  velocidad, motor, bateria, stock, imagen, porConfirmar,
  descripcion, nota
}
```

- `precio: null` → “Consultar precio”.
- `autonomia`, `velocidad`, `motor` o `bateria: null` → “Consultar”.
- `porConfirmar: true` → badge “Ficha por confirmar”.
- `stock: "agotado"` → badge “Agotada”.
- `imagen: null` → placeholder de marca.

Al cambiar un dato, actualizar también `ecoriders/content/productos/catalogo.md`
para que la documentación siga siendo la fuente de verdad.
