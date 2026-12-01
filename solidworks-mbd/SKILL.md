---
name: solidworks-mbd
description: Genera el PDF 3D (MBD) de una pieza en SolidWorks con cotas, tolerancias, vistas con nombre y cajetín con el logo de la universidad, todo en una sola hoja con las vistas en la barra inferior. Usar siempre que el estudiante hable de MBD, PDF 3D, plano 3D, acotar con tolerancias en SolidWorks, DimXpert, capturar vistas 3D o publicar el PDF de la pieza, aunque no diga MBD. No usar para programar el torno ni para la carta tecnológica (eso es solidcam-torno).
---

# PDF 3D (MBD) en SolidWorks (Tecnología Mecánica)

Responder en español, sin emojis. Los datos personales del estudiante (nombre completo, código estudiantil) no están en esta skill: pedirlos cuando el cajetín los necesite.

## Resultado esperado (criterio del curso)
- Todo el MBD en una sola hoja: el PDF final debe tener una sola página (Hoja 1 de 1).
- En la barra inferior de esa hoja (el carrusel de vistas) deben aparecer todas las vistas capturadas.
- Mínimo 3 vistas, y tantas como hagan falta para mostrar todas las cotas y tolerancias sin amontonarlas: típicamente isométrica, alzado, lateral y planta, más sección, detalle o vistas auxiliares según la pieza.
- Una entrega anterior salió con las vistas repartidas en 2 o 3 hojas. Causa probable (sin confirmar): la plantilla base trae Sheet 1 y Sheet 2, y la vista previa mostraba en el pie «Sheet: 1 of 2».

## 0. Arranque
- El trabajo se hace controlando SolidWorks en el computador del estudiante. Antes del primer clic: cargar la skill computer-use, pedir acceso a SolidWorks y tomar captura para ver el estado real. Si las herramientas del escritorio no están en la sesión, decirlo y guiar paso a paso con esta lista; no decir que se hizo lo que no se hizo.
- Las cotas y tolerancias salen del plano. Si el plano y otro documento (por ejemplo una especificación anterior) discrepan en una tolerancia, avisar y preguntar cuál manda. A las cotas sin tolerancia no inventarles una.
- La interfaz es lenta: esperar y tomar captura antes de repetir un clic.

## 1. Flujo, en este orden
1. Pestaña MBD. Si no se ve, desplazar la barra de pestañas o activarla con clic derecho en una pestaña, Pestañas; si falta, Herramientas, Complementos. Student Edition trae MBD Dimension y el publicador.
2. Esquema de acotación automática: pieza Torneada, tipo de tolerancia Más y Menos, dato primario la cara plana frontal, secundario el cilindro exterior.
3. Editar cada cota en DimXpert. El tipo de tolerancia (primer desplegable de Tolerancia/Precisión) en Ninguna para las cotas sin tolerancia; no tocar los desplegables de precisión, porque ponerlos en Ningún deja las cotas en enteros. Ajuste con tolerancia (H6, m6, H3) o límites para las que sí la llevan; precisión .12. Las cotas y tolerancias se terminan antes de capturar las vistas, porque cada vista guarda qué anotaciones muestra.
4. Capturar vistas 3D, mínimo 3. Darle nombre a cada una (ISOMETRICA, ALZADO, LATERAL, PLANTA...; no dejar «Vista 3D-1»). En cada vista dejar visibles solo las cotas que le corresponden, repartiendo las cotas entre vistas para que ninguna quede saturada.
5. Propiedades personalizadas de la pieza (Archivo, Propiedades, Personalizar): Material = «SW-Material» y Peso = «SW-Mass», más Part Number y las que pida la plantilla. Sin ellas, los desplegables del publicador solo ofrecen Ninguno. Asignar el material a la pieza; el material suele venir en el cajetín de abajo del plano.
6. Plantilla: si el estudiante no tiene una de su universidad, armarla en el Editor de plantillas PDF 3D (base template_approvals, con cajetín APPROVALS).
   - Una sola hoja: dejar solo Sheet 1 y eliminar Sheet 2 (pestañas Sheet 1 / Sheet 2 abajo en el editor, con una X en la pestaña). Mantener en la hoja 1 el recuadro del carrusel de vistas («Thumbnail Views Carousel for Primary View»), con espacio para todas las miniaturas.
   - Logo: cualquier imagen, la de la universidad del estudiante; pedirla si no la tiene.
   - Título, nombre y código estudiantil (pedirlos), profesor del curso y los campos automáticos.
   - Corregir el recuadro GENERAL NOTES para que no contradiga el plano: el de la base dice tolerancia general 0.2 mm y norma ASME Y14.5.
   - Guardar con otro nombre (por ejemplo Plantilla_MBD_UnaHoja) para no pisar la original.
7. Publicar en PDF 3D con esa plantilla; si no aparece en la lista de plantillas, examinar hasta la carpeta donde se guardó. En el panel, los campos de la plantilla no se llenan solos: en Campos de propiedad personalizada hay que asignar a cada campo su propiedad (Designed By = Autor, Material, Weight, etc.). La pestaña Vistas 3D de abajo muestra las miniaturas capturadas: revisar que estén todas. Mirar la vista previa antes de publicar: el pie debe decir Sheet 1 of 1.
8. Verificar en Acrobat Reader, no en el visor del navegador, que no muestra el 3D: una sola página, barra inferior con todas las vistas (mínimo 3), cotas con sus tolerancias en cada vista, y cajetín con logo, material y peso. Si Acrobat pide habilitar contenido 3D, confiar en el documento. Si salen varias páginas, volver al paso 6 (hojas de la plantilla) y revisar las opciones de publicación; desde aquí no está verificado cómo el publicador reparte las vistas por página, así que comprobarlo en la vista previa.

## 2. Cierre
Resumir en pocas líneas qué quedó hecho (número de hojas, vistas incluidas), qué campos del cajetín quedaron vacíos o con supuestos y proponer el siguiente paso.
