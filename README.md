<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/portada-oscuro.png">
  <img src="docs/readme/portada-claro.png" width="100%" alt="SARA · Sistema de Alertas de Riesgo Activo. Ilustración de una mina con puntos señalados en las galerías.">
</picture>

<h1 align="center">¿Dónde se reportó el riesgo?</h1>

<p align="center">Una propuesta del Centro de Formación Minero Ambiental para ubicar en un plano los reportes diarios de trabajadores del Bajo Cauca antioqueño.</p>

<p align="center"><a href="#del-trazo-al-código">Concepto</a> &nbsp; · &nbsp; <a href="#versión-actual">Estado</a> &nbsp; · &nbsp; <a href="#prueba-local">Prueba local</a> &nbsp; · &nbsp; <a href="#código">Código</a></p>

**Estado del proyecto** · Página informativa en desarrollo. Esta versión explica el propósito de SARA. La captura de reportes y las alertas en el plano siguen en fase de propuesta.

## Del trazo al código

Un reporte puede describir lo que ocurrió y aun así dejar una duda sobre el lugar. SARA propone relacionar cada observación con un punto del plano de la mina. El boceto ilustra el recorrido previsto.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/boceto-oscuro.png">
  <img src="docs/readme/boceto-claro.png" width="100%" alt="Flujo propuesto. Un reporte diario se vincula con una ubicación en el plano para mostrar una alerta visual.">
</picture>

El repositorio ya incluye un [plano de referencia](https://github.com/FARGOZ/AppWeb_SARA/blob/f93fe5672b4098213b4973bcd8e16a8e690969af/images/mapa-1-1700x803-01.jpg). La página actual explica la idea en la sección [«¿Qué hace Sara?»](https://github.com/FARGOZ/AppWeb_SARA/blob/f93fe5672b4098213b4973bcd8e16a8e690969af/index.html#L82-L99). La portada y el boceto son ilustraciones conceptuales.

## Versión actual

| Parte | Qué se puede comprobar |
| --- | --- |
| Inicio | La página presenta el proyecto y su contexto regional. Hay imágenes y textos provisionales. |
| Navegación | El menú enlaza a Aplicativo, Contacto y Créditos. Las tres páginas están pendientes. |
| Boletín | El formulario está maquetado. El repositorio no incluye el servicio de envío. |

<details>
<summary><strong>Ver la captura de la página actual</strong></summary>

La captura corresponde a la sección de presentación de la revisión [f93fe56](https://github.com/FARGOZ/AppWeb_SARA/tree/f93fe5672b4098213b4973bcd8e16a8e690969af). El recuadro gris es una imagen provisional del sitio.

![Página actual con la sección «¿Qué hace Sara?» y su imagen provisional](docs/readme/sitio-actual.png)

</details>

## Prueba local

Con Git y un navegador puedes consultar la página sin instalar dependencias.

```sh
git clone https://github.com/FARGOZ/AppWeb_SARA.git
cd AppWeb_SARA
```

Abre `index.html` y desplázate hasta **¿Qué hace Sara?**. Comprueba que el texto describe los reportes diarios y que el menú de navegación se adapta al reducir el ancho de la ventana.

## Código

- [HTML](https://github.com/FARGOZ/AppWeb_SARA/blob/f93fe5672b4098213b4973bcd8e16a8e690969af/index.html#L62-L99) organiza el menú y la presentación del proyecto.
- [Bootstrap 4.1.3](https://github.com/FARGOZ/AppWeb_SARA/blob/f93fe5672b4098213b4973bcd8e16a8e690969af/css/bootstrap.css#L1-L6) y [CSS](https://github.com/FARGOZ/AppWeb_SARA/blob/f93fe5672b4098213b4973bcd8e16a8e690969af/css/style.css) definen la distribución y los estilos.
- [JavaScript](https://github.com/FARGOZ/AppWeb_SARA/blob/f93fe5672b4098213b4973bcd8e16a8e690969af/js/script.js#L626-L678) configura la navegación según el tamaño de pantalla.

## Créditos

El [sitio original](https://github.com/FARGOZ/AppWeb_SARA/blob/f93fe5672b4098213b4973bcd8e16a8e690969af/index.html#L193) atribuye el diseño a los aprendices del Centro de Formación Minero Ambiental.

---

<p align="center">
  <a href="https://github.com/FARGOZ"><img src="docs/readme/fargoz.jpg" width="78" height="78" alt="Firma de FARGOZ"></a>
</p>
<p align="center">
  <strong>Farley Giovanni González Londoño</strong><br>
  Ingeniería de sistemas y diseño gráfico · Colombia<br>
  <a href="https://github.com/FARGOZ">GitHub</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/fargoz/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.behance.net/FARGOZ">Behance</a>
</p>
