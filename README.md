# Ecoriders — Demo de rediseño

**Web en vivo:** https://gabrieldev-210.github.io/demo_ecoriders/
**Repositorio:** https://github.com/gabrieldev-210/demo_ecoriders

**Estado:** revisión visual completada (5 fixes) y envío de Test Ride a WhatsApp.
El detalle y la evidencia están en `SUPUESTOS.md`, secciones 7.1 y 7.2.

Concepto funcional de rediseño para **ecoriders.com.do**. Es una demo estática,
sin backend, pensada para presentarse en celular y escritorio.

> **No es el sitio oficial.** Incluye una franja de “Concepto de rediseño” y
> `noindex, nofollow`. No usa backend ni almacena datos; el Test Ride abre
> WhatsApp con un mensaje prellenado para que el usuario lo revise y lo envíe.

---

## 1. Cómo abrirla localmente

### Opción rápida
Abre `index.html` directamente en el navegador.

### Opción recomendada (servidor local)
Desde la raíz del repositorio:

```bash
python -m http.server 8000
```

Luego abre:

```
http://localhost:8000
```

También funciona con cualquier servidor estático (Live Server, `npx serve`, etc.).
No hay build, instalación de dependencias ni variables de entorno.

---

## 2. Estructura

```
.
├── index.html        ← HTML + CSS + JS embebidos
├── assets/
│   ├── fonts/        ← Montserrat e Inter en woff2
│   ├── img/          ← imágenes de producto y campaña
│   └── logos/        ← logo blanco, logo verde y favicon
├── SUPUESTOS.md      ← decisiones, valores y datos por confirmar
├── .nojekyll         ← evita el procesamiento de Jekyll en GitHub Pages
└── README.md         ← este archivo
```

---

## 3. Qué incluye

- Header fijo con navegación reducida, teléfono y WhatsApp.
- Menú móvil accesible con foco atrapado y cierre con Esc.
- Hero con un solo CTA primario amarillo (“Solicita tu Test Ride”).
- Catálogo de 18 modelos con filtros por uso, orden por precio/autonomía,
  estados de stock y fichas por confirmar.
- Comparador de hasta 3 modelos en modal.
- Ficha de producto en modal con CTA de WhatsApp y Test Ride.
- Calculadora de ahorro editable con resultado mensual y anual.
- Formulario de Test Ride con validación inline y envío a WhatsApp con mensaje prellenado.
- Servicios, cómo funciona, nosotros, prueba social de ejemplo, blog y contacto.
- Mapa ilustrativo con enlace a Google Maps.
- Footer con newsletter y consentimiento.
- Botón flotante de WhatsApp y “volver arriba”.
- Animaciones sutiles que respetan `prefers-reduced-motion`.

---

## 4. Qué personalizar

### Productos
Edita el array `PRODUCTOS` al inicio del `<script>` en `index.html`.

- `precio: null` muestra “Consultar precio”.
- `autonomia`, `velocidad`, `motor` o `bateria: null` muestran “Consultar”.
- `porConfirmar: true` muestra “Ficha por confirmar”.
- `stock: "agotado"` muestra “Agotada”.
- `imagen: null` muestra un placeholder de marca.

### Calculadora
Los valores iniciales están en `calcDefaults` dentro del script. Son valores de
ejemplo, documentados en `SUPUESTOS.md`.

### Contacto y redes
Los enlaces están en el header, footer, sección de contacto y botón flotante.
Usan el teléfono y WhatsApp publicados por Ecoriders.

### Logo y tipografías
Reemplaza los archivos de `assets/logos/` manteniendo los mismos nombres, o
actualiza las rutas. Las fuentes están en `assets/fonts/` y se declaran con
`@font-face` al inicio del CSS.

### Textos legales y reseñas
Los textos legales y las reseñas son placeholders visibles. No los presentes
como definitivos. Reemplázalos solo con documentos y testimonios aprobados.

---

## 5. Publicación

GitHub Pages está activado desde la rama `main`, carpeta raíz (`/`). Cada push a
`main` publica automáticamente la demo en:

```
https://gabrieldev-210.github.io/demo_ecoriders/
```

No hay build ni GitHub Actions. El archivo `.nojekyll` evita que Jekyll procese
los assets.

---

## 6. Verificación

Para revisar las cadenas prohibidas:

```bash
grep -nE 'RD\$ ?175\.00|Benenifios|Lorem|TODO|href="#"' index.html
```

Debe devolver **0 coincidencias**.

Para verificar la demo:
1. Abre la página en 360 px, 390 px y 1280 px.
2. Prueba los filtros y el orden del catálogo.
3. Compara 2 y 3 modelos; intenta un cuarto y verifica el aviso.
4. Abre una ficha y solicita un Test Ride desde ella.
5. Prueba la calculadora con valores extremos y el botón de reset.
6. Envía el formulario vacío y luego con datos válidos; verifica que se abra
   WhatsApp con el mensaje prellenado.
7. Recorre la página con Tab; el foco debe ser siempre visible.
8. Revisa la consola del navegador: no debe haber errores.

Resultados de la última verificación: ver `SUPUESTOS.md` (secciones 7, 7.1 y 7.2).

---

## 7. Limitaciones conocidas

- Es una demo: no hay backend, base de datos, pagos, correo real ni analítica.
- Los datos de producto no están validados por Ecoriders.
- Las fichas marcadas “por confirmar” no muestran valores estimados.
- Las reseñas, el mapa y los textos legales son placeholders.
- Algunas imágenes de producto tienen texto promocional incrustado.
- No se ejecutó Lighthouse; sí se ejecutó una auditoría axe con 0 violaciones
  WCAG 2.0/2.1 A y AA.
- No se probó en dispositivos físicos; las capturas se hicieron con Edge
  headless a 360 px, 390 px y 1280 px.

---

## 8. Siguiente paso sugerido

Presentar la demo al equipo de Ecoriders, recoger comentarios y validar los
datos marcados como “por confirmar”. Después, definir si la implementación real
se hará sobre WordPress/WooCommerce o con un frontend desacoplado.
