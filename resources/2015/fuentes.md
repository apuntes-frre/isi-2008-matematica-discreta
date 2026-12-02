# Fuentes 2015

## Origen e inventario

Carpeta canónica en OneDrive: `Facultad/Materias ISI/Matemática Discreta`.
Inventario del 2026-12-02: 2 archivos DOCX, 2 SHA-256 distintos (sin duplicados
exactos) y sin subcarpetas. La carpeta no tiene software, comprimidos ni otros
archivos. Las copias de trabajo se verificaron por SHA-256 con
`.github/transcription/preflight.py`; los originales no se modificaron.

La pertenencia a la materia consta en los documentos: la planificación dice
«Asignatura: Matemática Discreta», Ingeniería en Sistemas de Información, Plan
2008, nivel 1ro., y la guía imprime en cada encabezado «Cátedra: Matemática
Discreta. Año: 2015». La carpeta `2015` corresponde al «Ciclo Lectivo: 2015» de
la planificación y al «Año: 2015» de la guía; la fecha del archivo en OneDrive
(2016-01-25) no es una fecha impresa.

| Original | SHA-256 | Extensión | Destino |
| -- | -- | -- | -- |
| `Planificación.docx` | `8cd24591adab87968f63a632ebc69f58d3974e0da5b06e23b66dae39722b3a69` | 64752 bytes, 18 páginas según Word | [planificación de la cátedra](../../notes/2015/teoria/planificacion-de-la-catedra.md) |
| `TPMD2015.docx` | `f78b4cfec97b8ac53369e135cd0348f9560196d5c84b0eb78de70ec183ffc1a7` | 1145022 bytes, 20 páginas según Word | [guía de trabajos prácticos](../../notes/2015/practica/guia-de-trabajos-practicos.md) |

Autoría: ninguno de los dos documentos imprime un autor. La planificación nombra
al equipo docente de la cátedra (profesoras adjuntas y auxiliares) y la guía
lista a los mismos cuatro docentes en su portada; esos nombres se publican como
constan. Los metadatos de los DOCX traen nombres de usuario de Windows y fechas
de creación (2015-03-09 y 2015-03-25); no se publican los nombres. El encabezado
repetido de cada página (emblema de la UTN y membrete) tampoco se reproduce; su
texto consta en las notas.

## Planificación de la cátedra

### Herramientas

- Base: Pandoc 3.14 a GFM (`--wrap none`), con LibreOffice (LibreOfficeDev
  26.8.0.0.alpha0, perfil temporal aislado) para renderizar el DOCX a PDF y
  comparar página por página.
- Reparación manual: los tres cronogramas de clases y las dos nóminas, que
  Pandoc entrega como tablas HTML con celdas de varios párrafos, se pasaron a
  tablas GFM (los saltos de párrafo de una celda pasan a `<br>`); la casilla «X»
  de «Anual» (un cuadro de texto que Pandoc separa del texto) se transcribió
  como «☒»; el subrayado `<u>`, que GitHub elimina, se descartó.

### Comprobaciones

- Revisadas las 18 páginas renderizadas.
- Comparación palabra por palabra, en orden, de la nota con el texto del
  `document.xml` (4337 palabras del original frente a 4376 de la nota): las
  únicas diferencias son los dos puntos de los rótulos, las etiquetas de lista
  («a)», «1.») y los títulos que agregó la nota; no falta ni sobra texto del
  original. Se revisó el XML: sin cambios con control de cambios, texto oculto,
  comentarios, notas al pie ni hipervínculos; el único cuadro de texto con
  contenido es la «X».
- Las etiquetas «a)» y «b)» de la bibliografía y los números continuos 1 a 8
  salen de `numbering.xml` (el nivel usa letras minúsculas con paréntesis y la
  lista siguiente, decimales con punto).
- Sin fórmulas ni figuras.

## Guía de trabajos prácticos

### Herramientas

- Texto y estructura: Pandoc 3.14 a GFM, comparado con el texto del
  `document.xml` y con el PDF que LibreOffice genera del DOCX. LibreOffice
  pagina la guía en 22 páginas y Word en 20, y reemplaza las fuentes ausentes
  (la portada parte «MATEMÁTICA DISCRETA» en dos líneas): el PDF se usó para
  leer y comparar el contenido, no para fijar la paginación.
- Ecuaciones: las 105 son objetos OLE `Equation.3` (MathType, formato MTEF 3, un
  `Equation Native` por objeto) con una vista previa WMF. Pandoc las deja como
  imágenes WMF. Cada ecuación se transcribió a LaTeX leyendo tres fuentes que se
  contrastaron entre sí: (1) los datos MTEF del objeto, con un script propio
  (Python y `olefile` 0.47) que recupera los caracteres (tipo de letra y código
  Unicode) y las plantillas (paréntesis, corchetes, llaves, barra superior e
  inferior, subíndices, fracciones, flechas); (2) la vista previa WMF
  reexportada con LibreOffice; (3) el texto que LibreOffice extrae del PDF. Las
  expresiones se compilaron con KaTeX 0.19.0 sin errores y se renderizaron
  (Chrome sin interfaz) para compararlas con las vistas previas.
- Dibujos: los 10 PNG incrustados se conservan con sus bytes; los 10 dibujos de
  Visio (objetos `Visio.Drawing.5` con vista previa EMF; el DOCX los duplica en
  la alternativa `mc:Fallback`) se reexportaron a PNG con LibreOffice (hasta
  12240 px de ancho), se recortaron al contenido y se redujeron a 1000 px como
  máximo. No se reemplazó ninguna fórmula por una captura.
- Tablas de valores escaneadas del ejercicio N° 6 del trabajo práctico 2 (dos
  imágenes PNG, `image41.png` e `image42.png`, de un original escaneado): se
  transcribieron como tablas y no se publican las imágenes.

### Imágenes publicadas

| Archivo publicado | Original en el DOCX | Origen | SHA-256 (inicio) |
| -- | -- | -- | -- |
| `logica-circuito-ejercicio-5-1.png` | `word/media/image18.png` | PNG incrustado, bytes idénticos | `093833632f87110d…` |
| `logica-circuito-ejercicio-5-2.png` | `word/media/image19.png` | PNG incrustado, bytes idénticos | `9f8d22e896e9c570…` |
| `algebra-de-boole-compuertas-ejercicio-1.png` | `word/media/image32.png` | PNG incrustado, bytes idénticos | `767a88e7081c6279…` |
| `algebra-de-boole-circuito-ejercicio-3-1.png` | `word/media/image38.png` | PNG incrustado, bytes idénticos | `10d416434e529e43…` |
| `algebra-de-boole-circuito-ejercicio-3-2.png` | `word/media/image39.png` | PNG incrustado, bytes idénticos | `69b62d748c48ce94…` |
| `grafos-ejercicio-2.png` | `word/media/image73.emf` | dibujo de Visio, vista previa EMF reexportada | `dc6c835090b4e8a8…` |
| `grafos-red-informatica.png` | `word/media/image79.png` | PNG incrustado, bytes idénticos | `326006b0fdd4cbd8…` |
| `grafos-ejercicio-5.png` | `word/media/image80.emf` | dibujo de Visio, vista previa EMF reexportada | `0025e5a1b0b38963…` |
| `grafos-red-de-carreteras.png` | `word/media/image86.png` | PNG incrustado, bytes idénticos | `67b9d32e4a9c30c9…` |
| `grafos-ejercicio-7-dibujo-izquierdo.png` | `word/media/image91.emf` | dibujo de Visio, vista previa EMF reexportada | `3eb9c3a91ada17e0…` |
| `grafos-ejercicio-7-dibujo-derecho.png` | `word/media/image87.emf` | dibujo de Visio, vista previa EMF reexportada | `caaef8e3d07f7983…` |
| `arboles-ejercicio-8-a.png` | `word/media/image98.emf` | dibujo de Visio, vista previa EMF reexportada | `a816619799e8e84a…` |
| `arboles-ejercicio-8-b.png` | `word/media/image97.emf` | dibujo de Visio, vista previa EMF reexportada | `a139284311838081…` |
| `arboles-ejercicio-8-c.png` | `word/media/image96.emf` | dibujo de Visio, vista previa EMF reexportada | `0ec0b89412bbf517…` |
| `arboles-ejercicio-8-d.png` | `word/media/image101.emf` | dibujo de Visio, vista previa EMF reexportada | `040c847b5ef37be7…` |
| `arboles-ejercicio-8-e.png` | `word/media/image100.emf` | dibujo de Visio, vista previa EMF reexportada | `405bf7aeae80247f…` |
| `arboles-ejercicio-8-f.png` | `word/media/image99.emf` | dibujo de Visio, vista previa EMF reexportada | `beb151380a60812e…` |
| `arboles-ejercicio-9.png` | `word/media/image102.png` | PNG incrustado, bytes idénticos | `9ba9854daaab68fe…` |
| `grafos-ejercicio-10.png` | `word/media/image103.png` | PNG incrustado, bytes idénticos | `0c6e6644d6ec579b…` |
| `arboles-ejercicio-12.png` | `word/media/image108.png` | PNG incrustado, bytes idénticos | `1db00a8e13f2b1d4…` |

Las imágenes del DOCX tienen entre 194 y 679 px de ancho (baja resolución); se
publican tal como están. Los rótulos se comprobaron en la imagen: «Vilelas»,
«Villa Ängela» (así, con diéresis), «Barranqueras», «Saenz Peña», «Castelli»,
«Fontana» y «Charata» en las dos redes; los vértices 1 a 4 de los grafos de los
ejercicios 5 y 7 del trabajo práctico 4; los vértices 1 a 11 del árbol del
ejercicio 9; y los vértices a a h del grafo del ejercicio 10. El texto
alternativo describe cada figura sin resolver el ejercicio.

### Comprobaciones

- Revisadas las 22 páginas renderizadas, cada ecuación en su vista previa y cada
  figura ampliada.
- Cantidades: 105 objetos de ecuación (uno, la segunda imagen del ítem 4 del
  ejercicio N° 3 del trabajo práctico 1, está vacío); 139 expresiones LaTeX en
  la nota (109 en línea y 30 en bloque; las ecuaciones que agrupan varias
  líneas, como F₁ a F₅ o las operaciones de cada base, se separaron en una
  expresión por línea); 20 imágenes publicadas; 20 tablas (las 2 tablas de
  valores de 8 filas, los 4 mapas de Karnaugh, las 4 de la parte A del ejercicio
  N° 4 del trabajo práctico 3, la de ϕ y las 2 matrices del trabajo práctico 4,
  la de reglas de inferencia, las 5 de estructuras algebraicas y la de
  división).
- Comparación palabra por palabra, en orden, del texto de la nota (sin
  expresiones ni imágenes) con el texto del `document.xml`: no falta ni sobra
  texto del original. Las diferencias son las etiquetas de lista («a)», «1.»),
  los rótulos que agrega la nota y el orden de las celdas de las tablas de la
  parte A del ejercicio N° 4 del trabajo práctico 3, que el original dispone en
  dos columnas de tablas.
- Sin cambios con control de cambios, texto oculto, comentarios ni notas al pie;
  el único hipervínculo es la dirección de ALGRAF, que se conserva. Los únicos
  cuadros de texto con contenido son el título de la portada.
- Los números con base se transcribieron sin los espacios entre cifras y con la
  base `_{(4` (sin el paréntesis de cierre que tampoco tiene el original); las
  letras de los números hexadecimales y de base 12 y 13 van en `\mathrm`.

### Criterios de transcripción

- Negación: el original usa el signo «−» (guion) y se transcribió con `-`, no
  con `\lnot`; el complemento booleano es una barra superior (`\overline`). La
  disyunción «v» de los ítems 4 y 5 del ejercicio N° 3 del trabajo práctico 1 se
  conserva como letra (`\mathrm{v}`).
- Las etiquetas «1)», «a)» y «i.» de las listas de Word se conservan como texto
  cuando no son listas numeradas de Markdown; los números de lista se escriben
  como `1.` (GitHub los numera) y los de lista rota (`a)`, `a)`, `b)`) se
  transcriben como en el original.
- Los argumentos de los ejercicios 10 y 11 del trabajo práctico 1 se
  transcribieron como `array` con `\hline` para la raya bajo las premisas; el
  original dibuja esa raya con la plantilla de subrayado de MathType.
- Los cuatro mapas de Karnaugh no tienen encabezado en el original; la primera
  fila de cada tabla cumple esa función en GFM. Las celdas vacías se escriben
  `<!-- vacío -->`.
- Los títulos en mayúsculas se pasaron a tipo oración, con las tildes que
  faltaban («DIGRAFOS» → «Dígrafos»); se conservan «NRO.», «Nº» y «N°».

### Pérdidas y pendientes

- El rótulo «F» de la primera tabla de valores del ejercicio N° 6 del trabajo
  práctico 2 está recortado en el borde de la imagen (se ve «F» y un trazo
  vertical, quizá un subíndice 1): se marcó `[ilegible]` en la nota.
- El ejercicio N° 7 del trabajo práctico 4 tiene tres rótulos (G₁, G₂, G₃) y
  solo dos dibujos; el archivo no permite asignar cada dibujo a un rótulo (en el
  original los dibujos están en cuadros de texto flotantes, a la izquierda y a
  la derecha de la fila). Las imágenes se nombran por su posición.
- La lectura de los dibujos y de las vistas previas la hizo un modelo con
  visión, sin revisión humana; las ecuaciones se contrastaron además con los
  datos MTEF.
- El grafo del ejercicio N° 10 del trabajo práctico 4 (`image103.png`) es una
  captura de una página impresa: conserva el color de fondo del papel y trozos
  de texto ilegible de un libro. Se publicó tal como consta en el original;
  queda anotado como decisión pendiente.
