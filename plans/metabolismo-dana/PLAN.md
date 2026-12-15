# Plan de planos: "Tu metabolismo no se frena a los treinta" (92 s, 1080x1920, 30 fps)

Estado: BORRADOR. Tiempos aproximados, tomados de las pausas del audio `voice_lazaro.mp3` (92,6 s).
Antes de construir planos hay que verificar cada tiempo escuchando la narración o con una transcripción con tiempos por palabra.

Narración: voz Lázaro (ElevenLabs, eleven_v4). Texto completo en `SCRIPT_es.md`.

## 1. Beats y tiempos aproximados

| # | Tiempo (s) | Beat | Texto (resumen) | Qué se ve |
|---|---|---|---|---|
| 1 | 0,0 – 4,9 | Gancho | "Tu metabolismo no empieza a bajar a los treinta. Los datos dicen lo contrario." | Plano de apertura: Dana en la calle al amanecer, corriendo. Destello blanco de 4 fotogramas al final del gancho (como en la plantilla). |
| 2 | 4,9 – 12,9 | Escenario | "Conoce a Dana, de treinta y cuatro años, contadora, que sale a correr cada mañana y jura que su cuerpo quema menos cada año." | Dana con mochila y reloj, calle tranquila. Cámara en empuje lento. |
| 3 | 12,9 – 18,6 | Escalada | "Sus amigos le echan la culpa a la edad. Su prima, al sueño. Su médico solo se encoge de hombros." | Tres mini-planos seguidos: amigos señalando, prima en la cama, médico encogiéndose de hombros. Cada plano se corta en su palabra. |
| 4 | 19,2 – 27,2 | Pregunta y misterio | "Así que los científicos se hicieron una pregunta sencilla… La respuesta empezó con los bebés." | Laboratorio o escritorio con una gráfica; la cámara se acerca a un bebé en la cuna. |
| 5 | 27,9 – 36,3 | Explicación | "Verás, el estudio midió la energía por kilo de masa magra… Alrededor del año, un bebé quema un cincuenta por ciento más por kilo que un adulto." | Plano de cuerpo: músculo, órganos y huesos iluminados por dentro. Bebé y adulto lado a lado con etiqueta de energía (sin texto en pantalla, ver reglas). |
| 6 | 36,3 – 49,3 | Explicación | "¿Los bebés queman más que los adultos? Sí. Esa velocidad baja al nivel adulto hacia los veinte años. Luego se mantiene estable durante cuarenta años, incluso durante el embarazo." | Curva suave que baja de niño a adulto y se queda plana. Silueta de mujer embarazada en plano medio, luz cálida. |
| 7 | 49,3 – 61,4 | Analogía | "Piensa en un motor de coche que va al ralentí, siempre al mismo ritmo, durante décadas, y solo se frena cuando el coche envejece." | Motor de coche en el taller, en plano lento con humo suave; el coche envejece (óxido, neblina) sin frenarse antes. |
| 8 | 61,4 – 72,3 | Remate | "Así que la próxima vez que alguien culpe a sus treinta por su cintura, dile que el motor está bien. Ahora revisa el cajón de los snacks." | Dana en la cocina; el cajón de los snacks se abre con un giro de cámara hacia la puerta. Corte de humor. |
| 9 | 72,3 – 92,6 | Producto | "¿Quieres entender tu cuerpo en lugar de culparlo? El Plan de Conciencia Metabólica y Bienestar Físico… Para más información, escríbenos por DM a @metabolismo.dr.fan." | Dana con una taza, sentada junto a una ventana; un plano final de la tarjeta de cierre con el nombre del plan y el DM (texto solo al final, a pedido). |

Los tiempos del beat 5 al 8 son los más inciertos: las pausas no muestran cada palabra. Se ajustan al escuchar.

## 2. Personajes

- **Dana:** mujer de 34 años, contadora, en estilo 2D plano con contorno de tinta. Proporciones de la referencia: unas 3,5 alturas de cabeza, extremidades finas, manos con puntos de tinta.
- **Amigos, prima y médico:** tres personajes secundarios, fáciles de reconocer por el gesto y el objeto (zapatillas, almohada, bata).
- **Bebé y adulto:** un bebé de un año y un adulto de referencia, para el contraste de la energía por kilo.
- **Embarazada:** plano medio y de espaldas, con respeto por la escena (sin mostrarla en detalle).

## 3. Escenarios

1. Calle al amanecer con una casa y un parque (gancho y escenario).
2. Oficina o escritorio con gráfica (pregunta).
3. Laboratorio con cuna de bebé (misterio).
4. Interior del cuerpo en colores saturados (explicación de la energía).
5. Taller de coches (analogía del motor).
6. Cocina con cajón de snacks (remate).
7. Ventana y taza de café (cierre del producto).

## 4. Cámara y estilo (según los informes de referencia)

- Empujes lentos en los planos de espera.
- Cambios de plano con movimientos de cámara suaves (curva de aceleración y desaceleración), no cortes bruscos.
- Destello blanco de 4 fotogramas después del gancho.
- Desenfoque de fondo en los planos de Dana.
- Líneas de tinta negras sobre la geometría del mundo (bordes, aristas). Es el punto que más falta en el código actual.

## 5. Qué hay que cambiar de la plantilla `templates/bridge/`

| Archivo | Cambio |
|---|---|
| `story.ts` | Reemplazar `SHOTS`, `XFADE`, `FLASH_AT`, `CAMS` y `KICKS` con los nueve beats de la tabla. Quitar la física del puente (`front`, `amp`, `deckY`, etc.). |
| `cast.ts` / `toon.ts` | Ajustar proporciones a 3,5 alturas de cabeza; añadir Dana, los secundarios, el bebé y el adulto. |
| `build.ts` | Nuevos escenarios (calle, oficina, laboratorio, taller, cocina, ventana). |
| `world.ts` / `lights.ts` | Iluminación: día para gancho y escalada; luz cálida en la explicación; luz de atardecer para el remate. |
| `ink.ts` | Revisar las líneas de tinta: ahora casi no aparecen en las escenas (ver `references/reports/outlines.md`). |
| `Bridge.tsx` | Nueva composición (por ejemplo `MetabolismoShort`) con 1080x1920 y 30 fps. |

## 6. Audio

- Narración: `voice_lazaro.mp3`, 92,6 s. Mezcla con música de fondo +3 dB y efectos -6 dB, sin cambiar la voz (reglas del proyecto).
- Efectos: pasos de Dana al correr en el beat 2, un "ding" ligero en el destello, sonido de motor en el beat 7.
- Mezcla final a -14 LUFS. Revisar con `templates/scripts/short_qa.py`.

## 7. Reglas del proyecto que aplican

- Sin subtítulos ni etiquetas en el video.
- Narración en español (pedido explícito); la plantilla original es en inglés, así que el texto cambia y el resto sigue igual.
- Historia, personajes y voz propios: no copiar los guiones ni personajes de la referencia.
- Exportación final: vertical 1440x2560 (`--scale 1.3333`).

## 8. Pendiente

- [ ] Verificar tiempos de cada beat escuchando el audio (o con transcripción con tiempos por palabra).
- [ ] Revisar con el usuario el tamaño de los personajes y los escenarios antes de construirlos.
- [ ] Decidir dónde se construye el proyecto (en la máquina del usuario o aquí).
- [ ] Construir el proyecto Remotion a partir de `templates/bridge/`.
- [ ] Render de stills y revisión.
- [ ] Render final a 2K y mezcla de audio.
