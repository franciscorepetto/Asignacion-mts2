Cómo agregar un plano nuevo desde GitHub (sin usar el botón "Subir plano" / Supabase)
======================================================================================

1) Subí el archivo .dxf a esta carpeta (mapas/planos/), idealmente dentro de
   una subcarpeta con el código de la sucursal. Ejemplo:

     mapas/planos/MDQ/Planta_Baja.dxf

   Se puede hacer directo desde la web de GitHub: entrá a esta carpeta,
   "Add file" → "Upload files".

2) Agregá una entrada en manifest.json (en esta misma carpeta) con esta forma:

   {
     "MDQ": [
       { "id": "PB", "name": "Planta Baja", "file": "MDQ/Planta_Baja.dxf", "piso": "PB" }
     ]
   }

   - "id"   : identificador único del piso dentro de esa sucursal (sin espacios).
   - "name" : nombre que se muestra en el selector de piso.
   - "file" : ruta del archivo, relativa a esta carpeta (mapas/planos/).
   - "piso" : etiqueta corta que se usa en la ficha de actividades.

   Si la sucursal ya tiene otros pisos cargados, sumá el objeto nuevo al
   array existente en vez de reemplazarlo.

3) Hacé commit y push (o guardá el cambio directo en la web de GitHub).
   Al recargar la app, la sucursal va a aparecer disponible en el selector
   con ese plano, sin necesidad de tocar Supabase.

El código de sucursal ("MDQ" en el ejemplo) tiene que coincidir con el
código IATA usado en el resto de la plataforma (ver el array SUCURSALES
en index.html).

Nota: los .dxf sueltos en esta carpeta (sin subcarpeta) son los planos
viejos que estaban antes de migrar a Supabase; manifest.json los referencia
directamente por nombre de archivo. Algunos quedaron sin mapear en
manifest.json porque el nombre no permitía identificar con certeza a qué
sucursal correspondían (ver aviso del asistente al restaurarlos).

Planta alta dibujada en el mismo CAD que la planta baja (ej.: ROS)
==================================================================
Se generan dos .dxf alineados (mismas coordenadas y mismos $EXTMIN/$EXTMAX)
y se cargan como dos pisos en manifest.json. En el de planta alta, la planta
baja va en la capa "REFERENCIA": la app la dibuja en gris claro, solo como
guía para ubicarse. El campo "piso" del manifest ("PB", "1RO", …) es el valor
que se propone por defecto en la columna Piso de la planilla.

ROS (Rosario): sale de "ROSARIO - LAYOUT OPERATIVO - 2026_11_11", lámina
PROPUESTA 11 NOV 2026, en metros, sin textos, cotas ni mobiliario. Los dibujos
de planta alta (oficinas, entrepiso y oficina junto a Control) quedan donde
están dibujados en el CAD; la garita de Tráfico, que es igual en PB y PA, se
copió a la planta alta.

RDI (Sarandí): RDI/Layout_Oct26.dxf sale de "Layout RDI Oct 26 (3).dxf" (el
original sigue en esta carpeta). Se dejaron solo líneas y polilíneas en metros:
se sacaron textos, cotas, rellenos (HATCH), mobiliario, equipamiento, autos,
personas y el marco de la lámina; los bloques (racks, estanterías) se
desarmaron en líneas. $EXTMIN/$EXTMAX se recalcularon porque los del original
no correspondían al dibujo y el plano se veía chico y corrido.

RGL (Río Gallegos): RGL/Planta.dxf sale de "RGL (2).dxf" (el original sigue en
esta carpeta), lámina de instalación eléctrica de 2021. Se dejaron muros,
medianeras, mobiliario, pallets, balanza y proyecciones. Se sacaron los
cerámicos del piso (eran el 80 % del archivo), la instalación eléctrica,
matafuegos, cotas, textos, el rótulo y el marco de la lámina.

EES (Esteban Echeverría): EES/Layout_XD.dxf sale de "Layout XD Echeverria.dxf"
(el original y su .dwg siguen en esta carpeta). El original trae el predio
completo (~600 × 390 m). Se dejó con detalle solo el sector OCASA (nave de
arriba, del muro divisorio hacia la derecha, con los docks): equipamiento
OCASA, Inhub / Armado HU / Pallets de Mercado Libre, MeLi AIR, muros y docks.
Del resto del predio quedan solo muros, cerramientos, cerco y contorno. Se
sacaron textos, cotas, vehículos, motos, estacionamientos, instalaciones,
pluviales, defensas, veredas, sombreados y el marco de la lámina.

MDZ (Mendoza, nave nueva): MDZ/Planta.dxf sale de "Mendoza.dxf" (el original
sigue en esta carpeta). La nave entera mide ~102 × 52 m, pero OCASA ocupa solo
el sector de abajo a la izquierda (Carga y Descarga, Despacho, jaula y
oficinas): 75,0 × 26,0 m = 1.950 m², del muro izquierdo al límite de la zona
rayada y del muro inferior a la línea de Warehouse / Clasificación. Lo rayado
en rojo en la captura de Ingeniería (Warehouse, Clasificación y la franja de la
derecha) no es de OCASA.
Ese sector queda con detalle: muros, columnas, tabiques, oficinas, puertas,
jaula, peatonales y la rampa de acceso. Del resto de la nave quedan solo los
muros y las delimitaciones, en la capa "REFERENCIA" (gris claro, como guía).
Se sacaron textos, cotas, rellenos, marcas de nivel, mobiliario, vehículos y
racks. De las puertas quedan la hoja y el arco: los herrajes (decenas de líneas
y arcos de milímetros por puerta) concentraban tantos puntos en las oficinas
que el filtro de elementos sueltos de la app descartaba el resto del sector. $EXTMIN/$EXTMAX encuadran solo el sector OCASA, para que la app abra con
zoom ahí y no sobre la nave completa.
Los planos de la nave vieja ("Mendoza Planta Baja Limpio.dxf" y "Mendoza
Entrepiso Limpio.dxf") siguen en esta carpeta pero ya no están en
manifest.json: esa nave dejó de usarse.

PLO (Plaza Logística): PLO/Planta.dxf sale de "Plaza Logistica.dxf" (el
original sigue en esta carpeta), lámina "LAYOUT CON CINTA MODIFICADA", en
metros. La nave mide ~315 × 121 m (de x 249 a 565, de y 259 a 380). Queda con
detalle la nave entera con su franja de docks y balancines: muros, columnas,
divisiones, procesos, racks y largueros, Inhub / Pallets de Mercado Libre,
cinta, salidas de emergencia y demarcaciones. Del exterior (playón, calles,
cerco, garita y estacionamiento) quedan solo los contornos, en la capa
"REFERENCIA" (gris claro, como guía). Se sacaron textos, cotas, rellenos,
imágenes, camiones y camionetas (capa TRANSPORTE) y el marco de la lámina.
Los bloques se desarmaron en líneas y los arcos y círculos en polilíneas.
$EXTMIN/$EXTMAX encuadran solo la nave, para que la app abra con zoom ahí.

PLO, primer piso: PLO/Primer_Piso.dxf sale de "Plaza Primer Piso.dxf" (el
original sigue en esta carpeta). Es el piso de oficinas, en metros: vestuarios,
recepción y molinetes, oficinas, salas de reunión, pasarela, paso de conexión y
el edificio de acceso. Quedan muros, columnas, puertas, ventanas, escaleras y
sanitarios. Se sacaron textos, cotas, rellenos, niveles, la instalación de
incendio (sprinklers, cañerías e hidrantes) y el dibujo de la chapa acanalada de
la fachada. Sus coordenadas no coinciden con las de PLO/Planta.dxf.

CDN (Centro Dist. Norte): CDN/Planta.dxf sale de "CBN.dxf" (el original sigue en
esta carpeta), en metros. El original trae el predio completo; de OCASA es solo
lo que está a la derecha de la franja sombreada en azul (x 706,2 a 729,1). Se
cortó en x = 729,05: la franja azul y todo lo que está a su izquierda quedan
afuera. Queda con detalle la nave (~92 × 140 m), los docks, la rampa, las
oficinas y el anexo de vestuarios, con pallets, puestos de trabajo, cinta y
demarcaciones. La máquina DWS quedó simplificada (solo líneas de más de 1,2 m).
Las líneas de calle y cerco van en la capa "REFERENCIA". Se sacaron textos,
cotas, rellenos, vehículos, flechas y la capa "1-NO SE CONSTRUYO".

CDN, primer piso: CDN/Primer_Piso.dxf sale de "CBN I - Detalle Oficinas PA -
Modulo 7 (1).dxf" (el original sigue en esta carpeta). El original es un PDF
convertido a CAD, sin escala: se pasó a metros con las cotas del propio dibujo
(13,2633 unidades = 1 m) y se ubicó en las mismas coordenadas que
CDN/Planta.dxf (coinciden columnas, fachadas y escaleras). Quedan oficinas,
baños, sala de reuniones, hall, comedor, depósito, paso y escaleras. El sector
con la cruz punteada es vacío sobre la sala de carga de baterías: no es
superficie del piso. Los techos de chapa quedan como contorno en la capa
"REFERENCIA". Se sacaron textos, cotas, niveles, rellenos y la chapa acanalada.

Si un plano ya está en main y no aparece en la app: mirar la pestaña "Actions"
de GitHub. La página se actualiza recién cuando termina "pages build and
deployment"; si quedó en cola (queued), el sitio sigue con la versión anterior.
