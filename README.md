[Read this page in English](README.en.md)

# Rutina Libre

Busca ejercicios, mira cómo se hacen y arma tu rutina en el navegador, sin crear una cuenta.

**[Abrir Rutina Libre](https://svn11x.github.io/rutina_libre/)**

![La página de Rutina Libre con botones para crear una rutina o identificar un ejercicio.](docs/images/capture-home.es.svg)

## La idea en un minuto

En el gimnasio ves un ejercicio y no sabes cómo se llama. Además, en casa solo tienes un par de mancuernas.

Con Rutina Libre lo resuelves así:

1. **🔎 Identifica.** Descríbelo con palabras, o haz un dibujo simple de la postura.
2. **🎥 Mira.** La ficha muestra sus pasos, sus fuentes y, en algunos, un video.
3. **🗓️ Arma.** Indica tu equipo y tu tiempo máximo para crear una rutina.
4. **⬇️ Llévala.** Guárdala y descárgala en PDF.

El catálogo no está completamente revisado ni traducido. Hay fichas sin pasos en español y sin video. La app no evalúa tu técnica y no reemplaza a un profesional.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| Ficha | La página de un ejercicio. |
| Rutina | La lista de ejercicios de cada día. |
| Dosis | Cuántas series y repeticiones hacer, o durante cuánto tiempo. |
| GIF | Una imagen que se mueve. |

## Inicio rápido

Para usarlo basta con [abrir la página](https://svn11x.github.io/rutina_libre/). Para probarlo en tu equipo necesitas [Git](https://git-scm.com/downloads) y [Node.js](https://nodejs.org/) 22 o superior, el programa que ejecuta el proyecto. Escribe esto en una terminal, la ventana donde se dan órdenes con texto:

```bash
git clone https://github.com/SVN11X/rutina_libre
cd rutina_libre
npm run serve
```

Cuando aparezca el mensaje, abre `http://localhost:4173/` en el navegador.

## Un paso más: qué pasa por dentro

![Buscas un ejercicio, lo sumas a tu rutina y la descargas en un PDF.](docs/images/how-it-works.es.svg)

El catálogo viene como archivos de la web. La búsqueda, el dibujo, la rutina y el PDF se ejecutan en tu navegador, así que tu texto y tus trazos no salen de él. Los videos o enlaces externos sí consultan a su proveedor. Después de la primera carga completa, varias funciones siguen disponibles sin conexión.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Ver los comandos, la publicación y el funcionamiento sin conexión | [Referencia](docs/reference.md) |
| Saber qué se entregó y qué falta | [Informe final](INFORME_FINAL.md) |
| Saber de dónde salen los datos y videos | [Fuentes de terceros](THIRD_PARTY.md) |

## Contribuir

No hay una guía de contribución. Antes de proponer un cambio, ejecuta las pruebas de la [referencia](docs/reference.md).

## Licencia

El código y los esquemas propios usan la licencia [MIT](LICENSE). Los datos de ejercicios, fotos, animaciones y videos conservan las licencias de sus fuentes. Cada ficha indica su fuente y el detalle está en [fuentes de terceros](THIRD_PARTY.md).
