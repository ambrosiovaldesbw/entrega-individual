# AV MUSIC

**Unidad 02 · Interfaces físicas** · Taller de Diseño de Interfaces, Universidad Adolfo Ibáñez.

Controlador de escritorio que convierte un deslizador y un botón en acciones de un reproductor de audio web.

[Abrir proyecto](https://ambrosiovaldesbw.github.io/entrega-individual/) · [Ficha en el portafolio](https://ambrosiovaldesbw.github.io/Miportafolio/proyectos/av-music.html)

## Concepto y objetivo

Controlar volumen y reproducción con pocos elementos táctiles e integrar la electrónica en un contenedor impreso que deje accesible el USB.

Entrega individual de Interfaces Físicas. Diseñada para escuchar una biblioteca musical propia desde un computador. El reproductor también se puede usar con los controles de pantalla.

## Cómo funciona

El deslizador ajusta volumen de manera continua. Un clic alterna reproducir y pausar, dos avanzan a la siguiente canción y tres regresan a la anterior.

El navegador recibe las órdenes por USB serie y controla el reproductor. Permite agregar archivos de audio, buscar canciones y conservar la biblioteca en el navegador mediante IndexedDB.

## Tecnologías y recursos

- Arduino Uno R3, fader lineal B103 de 10 kΩ, botón arcade normalmente abierto, shield de PCB preperforada con conexiones soldadas y cable USB-B.
- Carcasa y panel impresos en 3D, perilla del deslizador y tornillos de montaje. El tipo de filamento queda sin confirmar en la lámina.
- HTML, CSS y JavaScript. Web Serial, TextDecoder, HTMLAudioElement, File API e IndexedDB. La documentación web usa un reproductor de YouTube para el video.

## Código y lógica

- index.html contiene las vistas de reproductor y documentación. La biblioteca AVMusicDB indexa los archivos de audio locales. Se generan URLs de objeto para reproducirlos.
- processArduino interpreta VOL:n y CLICK:1, CLICK:2 o CLICK:3. setVolume ajusta el reproductor y su indicador. El lector abre el puerto a 115200 baudios y reúne líneas completas antes de procesarlas.
- El firmware exacto de este controlador individual queda sin publicar en el repositorio revisado. El diagrama electrónico procede de la lámina y usa A0 para el cursor del B103 y D2 para el contacto NO del botón.

## Flujo de funcionamiento

```mermaid
flowchart TD
  E0["B103 a A0 y botón NO a D2"]
  E1["Arduino Uno R3"]
  E2["USB serie a 115200 baudios"]
  E3["Dashboard y biblioteca de audio"]
  E0 --> E1 --> E2 --> E3
```

## Proceso de desarrollo

1. La lámina muestra diseño y despiece conceptual de carcasa, tapa, placa, botón y fader.
2. Las fotografías documentan la impresión 3D, el montaje del pulsador, la soldadura sobre PCB preperforada y el ensamble con el Arduino.
3. La entrega incluye la conexión serie, la biblioteca persistente y la página de documentación. El historial registra una corrección de publicación para servir el reproductor directamente desde GitHub Pages.

## Instalación y uso

1. Abre la versión publicada y carga tus archivos desde Agregar canciones. Elige una y usa los controles de pantalla para ensayar el reproductor.
2. Con el controlador funcional por USB, abre el sitio HTTPS en Chrome o Edge con Web Serial. Pulsa Conectar Arduino, elige el puerto y prueba el deslizador y el botón. Cierra cualquier otro programa que use ese puerto.
3. Para ejecutar la interfaz en local, sirve la carpeta completa con python -m http.server 8000 y abre http://localhost:8000/. La reconstrucción del hardware requiere el firmware original además del esquema.

## Registro y evidencias

- [Lámina de producto de AV MUSIC](https://ambrosiovaldesbw.github.io/entrega-individual/AV_MUSIC_lamina_producto%20%281%29.png) · Fotografías del montaje y la soldadura, vista explotada conceptual y esquema de conexiones.
- [Video de funcionamiento de AV MUSIC](https://youtube.com/shorts/Lt5l_47fYB8?feature=share)
- [Vista explotada de AV MUSIC · registro visual](https://ambrosiovaldesbw.github.io/Miportafolio/imagenes/proceso/av-music-vista-explotada.mp4)

Sin firmware verificable de esta versión, archivos CAD editables, especificación del filamento o pruebas formales de usuarios en las fuentes revisadas.

## Resultado y aprendizajes

La retroalimentación del dashboard permite comprobar qué acción produjo cada clic o movimiento. Usar un solo botón reduce el espacio, pero depende de distinguir bien secuencias de clics.

## Archivos y fuentes

- [Lámina original en GitHub](https://github.com/ambrosiovaldesbw/entrega-individual/blob/main/AV_MUSIC_lamina_producto%20%281%29.png)
- [Repositorio de la versión alternativa](https://github.com/ambrosiovaldesbw/ENTREGA-INDIVIDUAL-AHORA-SI)
