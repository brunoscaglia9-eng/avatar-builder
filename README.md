# Creador de avatares por capas

**Demo en vivo:** https://brunoscaglia9-eng.github.io/avatar-builder/

Experiencia web interactiva para crear y personalizar un personaje superponiendo capas gráficas, con vista previa en tiempo real y descarga de la imagen final.

## Funcionalidades

- **Composición por capas:** fondo, pelo trasero, cuerpo, ropa, cara, pelo y accesorios se dibujan en orden sobre un `<canvas>`. Todas las capas comparten el mismo lienzo, así que quedan alineadas.
- **Personalización:** tipo de cuerpo, tono de piel, expresión, peinado y color, ropa y color, accesorios y fondo.
- **Miniaturas en vivo:** cada opción muestra tu personaje actual con esa opción aplicada.
- **Reglas de combinación:** las opciones incompatibles se bloquean y se corrigen solas (por ejemplo, gorra con rodete).
- **Exportación:** descarga en PNG de 1024 × 1024.
- **Integración:** con `?embed=1` se puede meter en un iframe (por ejemplo, dentro de un cuestionario). Al confirmar, la página le manda a la contenedora la selección y la imagen:

```js
window.addEventListener("message", (e) => {
  if (e.data?.tipo === "avatar:completo") {
    console.log(e.data.seleccion); // { tipo, piel, pelo, colorPelo, ... }
    console.log(e.data.imagen);    // PNG en base64
  }
});
```

Con `?origen=https://tu-sitio.com` el resultado solo se manda a ese dominio.

- **Responsive:** funciona en celular y computadora.

## Usar ilustraciones propias

Los gráficos de la demo son vectoriales de ejemplo. Para usar ilustraciones reales alcanza con cambiar el `src` de cada capa en `CAPAS` para que devuelva la URL del PNG correspondiente:

```js
{ id: "pelo", src: (s) => `assets/pelo/${s.pelo}-${s.colorPelo}.png` }
```

## Tecnologías

HTML5 Canvas · JavaScript (sin dependencias) · CSS responsive
