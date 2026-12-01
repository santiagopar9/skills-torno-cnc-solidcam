---
name: solidcam-torno
description: Torno CNC en SolidWorks/SolidCAM para Tecnología Mecánica: lee el plano y la pieza, programa y simula el torneado, calcula las RPM, genera el código G (SSCNC Fanuc 0i-T), la hoja de proceso y la carta tecnológica. Usar siempre que el estudiante hable de torno CNC, código G o G-code, SolidCAM, simular o programar una pieza, velocidad de corte o RPM, o carta tecnológica, aunque no nombre SolidCAM; si pasa un plano y una pieza, empezar por aquí. No usar para fresadora, impresión 3D en Fusion ni circuitos en Proteus. El PDF 3D o MBD es de la skill solidworks-mbd.
---

# Torno CNC en SolidCAM (Tecnología Mecánica)

Responder en español, sin emojis, con tono técnico pero directo. Los datos personales del estudiante (nombre completo, código estudiantil, correo) no están en esta skill: pedirlos cuando un cajetín o una carta los necesite y no escribirlos en archivos que no los pidan.

## 0. Arranque y límites
- El trabajo en SolidWorks y SolidCAM se hace controlando el computador del estudiante. Antes del primer clic: cargar la skill computer-use, pedir acceso a SolidWorks (y a SSCNC si se pide correr el código ahí) y tomar captura para ver el estado real.
- Si las herramientas del escritorio (mcp__remote-devices__computer_*, device_bash, device_stage_files) no están en la sesión: decirlo y pedirle abrir el chat desde la app de escritorio con la carpeta conectada. Mientras tanto sí se puede hacer sin computador: leer el plano, proponer el plan de operaciones, calcular RPM, escribir el código G a partir de las cotas y generar la carta. No decir que se simuló lo que no se simuló.
- Software: SolidWorks 2025 Student Edition, SolidCAM 2025 Turning, post ISO_Turn_Metric. El código G final es para SSCNC (Fanuc 0i-T); solo se corre en SSCNC si el estudiante lo pide. No usar CIMCOEDIT.
- La interfaz es lenta: esperar 10 a 25 s y tomar captura antes de repetir un clic. La ventana de la app de Claude puede tapar la mitad derecha de la pantalla.
- Si el estudiante tiene notas o convenciones de código G de su curso (memoria del proyecto, apuntes), leerlas antes de programar; el encabezado recomendado ya está copiado abajo.

## 1. Entradas y lectura del plano
1. Pedir o localizar: plano, pieza, cantidad (no asumirla; preguntarla), carpeta de entrega.
2. Del plano extraer diámetros, longitudes, tolerancias (ajustes H/m, límites), número de plano y material. Si el plano y otro documento (por ejemplo la especificación del MBD) discrepan en una tolerancia, avisar y preguntar cuál manda antes de seguir.
3. Material: normalmente viene en el cajetín de la parte de abajo del plano; leerlo de ahí y preguntar solo si no aparece. En las piezas del motor Hit & Miss del profesor, las cartas de ejemplo indican bronce fosfórico 10% D, UNS C52400; en SolidWorks la pieza usa «Bronce fosfórico 10% D». Asignarlo como material en bruto en SolidCAM y en SSCNC; si no se indica, SSCNC usa acero 45.
4. Cotas sin tolerancia en el plano: no inventarles tolerancia. Preguntar si aplica ISO 2768-m u otra general.

## 2. Plan de operaciones (adaptar a la pieza)
Orden típico: refrentado, cilindrado exterior, punteado con broca de centros, taladrado previo, taladrado final si el diámetro lo exige, tronzado. Mostrar el plan al estudiante y esperar su visto bueno si la pieza es nueva o el plan es ambiguo. Piezas con roscas, escalones o interiores distintos: pedir confirmación del orden antes de programar. Esta skill cubre torneado; si la pieza lleva fresado (como la Palanca inercial de los ejemplos), avisarlo: la carta sigue el mismo formato con montaje de fresadora, pero las operaciones de SolidCAM de aquí no lo cubren.

Kit de herramientas (por tipo, no por número fijo; numerar según la pieza y no repetir números):
- Perfil 80 grados R0.4 para refrentado y cilindrado; broca de centro Ø4; brocas por diámetro (Ø3 118 grados, Ø8 si el plano lo pide); ranurado/tronzado A=2 R0.2.
- Ejemplos de entregas anteriores, solo orientativos: guiaResorte T1 perfil, T2 centro, T3 Ø3, T4 tronzado. spacerRing T1 perfil, T2 centro, T3 Ø3, T4 Ø8, T5 tronzado.

## 3. Convenciones de programación y RPM
- Encabezado recomendado (bloque de apertura): usarlo tal cual como inicio del programa, reemplaza la cabecera del post y es G96 con S120, no G97. Si el curso o el profesor del estudiante exige otro encabezado, el del curso manda:
  N010 G28 U0 W0 G54 G21 G99 G96 ;
  N020 T0101 ;
  N030 M3 S120 ;
  N040 G0 Z1 ;
- Programar en diámetros (X = diámetro) con Z0 en la cara terminada. En la geometría de SolidCAM los puntos van con X = radio; el post lo convierte a diámetro en el código.
- Giro M3 en todas las operaciones. SolidCAM deja M4 por defecto en torneado y no deja cambiarlo en la operación: después de generar el código, reemplazar M4 por M3 en el archivo (refrentado y cilindrado en particular) y buscar que no quede ninguno.
- Qué significa la S: con G96 es velocidad de corte en m/min y el control calcula las RPM; por eso el encabezado recomendado lleva S120. Las operaciones que no deben ir a velocidad de corte constante cambian a G97 con S en RPM y después se vuelve a G96 si hace falta. En los ejemplos del profesor el tronzado va en G97; para las brocas es lo habitual, pero confirmarlo con el código del profesor si hay duda. Lo que muestre la carta debe coincidir con el código entregado.
- RPM para la carta y para las operaciones en G97: n = 1000 x Vc / (pi x D), con D en mm y Vc en m/min. Tomar Vc de la tabla de velocidades de corte del curso (la del profesor) y del libro de Casillas (Máquinas: Cálculos de Taller, A. L. Casillas), según el material, la herramienta (HSS o metal duro) y la operación. Si no se encuentra la tabla o el material no aparece, pedirla; no inventar Vc. Ejemplo ilustrativo (la Vc es inventada solo para mostrar la cuenta, no es dato de tabla): Vc 60 m/min en Ø12 da 1000 x 60 / (pi x 12) = 1592 rpm. En la carta mostrar Vc y RPM. El límite de RPM con G50 solo se indica si el código del profesor lo trae (la carta de la Culata muestra «G96 Vc 260 m/min, RPM 3678 (G50 S4000)»); no añadir líneas al encabezado sin confirmarlo.
- Cómo consultar las tablas: no volcar el libro de Casillas (unos 7 MB) entero a la conversación. Pedir la página o la tabla como captura o PDF recortado; si el archivo está en una carpeta conectada o subida, buscar con pdftotext y grep la tabla de velocidades de corte.
- Comentario de referencia (no es regla): el código habitual del estudiante en el torno CNC de la universidad usa S1500 en RPM. A Ø12 eso equivale a Vc de unos 57 m/min y a Ø8 de unos 38 m/min. Sirve para comprobar que el cálculo no salga absurdo; el encabezado del curso manda.
- Avances de referencia de piezas anteriores (mm/rev): refrentado y cilindrado 0.1 desbaste / 0.05 acabado; punteado 0.08; taladrado 0.1; tronzado 0.08 / 0.06. Validarlos contra el código G final.
- Roscas con G76: P (micras) = (0.866 x paso) x 1.5 redondeado (M10x1: P1300 Q520; M8x1: P1290); para roscas menores que M8, Q = 20 % de D1. Cambiar a G97 antes del ciclo y, si se quiere, volver a G96 después.
- SSCNC puede no dibujar trayectoria si el código no sigue el estilo del curso: X negativa en refrentados, caracteres especiales en comentarios y comentarios con estilo inconsistente. Si no hay trazo, revisar eso primero.

## 4. Procedimiento en SolidCAM (clics que funcionaron)
- Clic derecho en Operaciones, Añadir operación de torneado, y elegir Refrentado, Torneado, Taladrado o Tronzado.
- Geometría por cadena en modo Punto a punto: se abre un cuadro X,Y,Z. Los puntos son X = radio, Y = 0, Z. Aplicar con el botón Entrar (la tecla Enter no lo aplica). Aceptar la cadena con el check verde de la lista de la cadena y luego con el check verde general.
- Modify offset, Desplaz. Z: el valor es absoluto respecto a la geometría original, no acumulativo. Reescribir con ctrl+a antes de teclear para que no se pierda el signo menos.
- Refrentado: línea de geometría a Z0 (offset para llevarla al Z deseado), extensión final 0.4.
- Cilindrado: desbaste con demasía X 0.6 / Z 0.2; acabado Torneado ISO, 1 pasada, con compensación.
- Punteado y taladrado: pestaña Tecnología, Inicio 0 y Final con el valor Z de profundidad; ciclo G81 en el taladrado. Usar CW.
- Tronzado: Ubicación Derecha, paso constante 1, desahogo adentro 0.2, esquina ninguno, demasía Z 0.
- Guardar y salir de la operación: icono de la esquina del diálogo. Calcular todo desde la barra superior; si pregunta si recalcular, contestar No.
- Un clic sobre una cara o arista circular no genera cadena: usar siempre Punto a punto con coordenadas.

## 5. Simulación y verificación
1. En SolidCAM: Verificación en sólido; revisar que ninguna operación dé trayectoria en blanco ni colisión. Guardar el proyecto antes de generar el código.
2. Medir en el sólido simulado cada diámetro y longitud y compararlo con el plano y su tolerancia. La simulación da valores ideales: una tabla de error de piezas reales solo se hace con las medidas del calibrador que dicte el estudiante.
3. Revisar en el código que X esté en diámetro, que no queden M4 y que el programa tenga el encabezado recomendado. Validar los cálculos (incluidas las RPM) dos o tres veces y declarar con claridad cualquier duda o supuesto.

## 6. Entregables
- Código G (.txt) con el nombre de programa que pida el curso (O5000 para SolidCAM).
- Hoja de proceso (HTML a PDF) y proyecto comprimido (.prz).
- Carta tecnológica, un PDF por pieza, horizontal A4, simple. Modelo: los tres ejemplos del estudiante (Carta Tecnológica Cojinetes Biela Cigüeñal, Palanca Inercial y Culata). Buscarlos en las subidas; si no están, buscarlos en Drive por título o pedirlos adjuntos antes de generar la carta. Leerlos con pdftotext y rasterizar una página para copiar el layout. Los ejemplos no son uniformes (la Culata usa una hoja por operación; los cojinetes ponen dos montajes en la misma hoja): si no se sabe cuál prefiere el profesor, preguntar. Estructura que comparten: encabezado con Nombre, Material, Plano N.o, Cantidad y Pieza terminada; columnas MONTAJE | FASES / TRANSICIONES | PARÁMETROS | HERRAMIENTAS; en PARÁMETROS cada transición lleva herramienta, RPM, avance en mm/rev y profundidad P (la Culata añade G96 Vc); en HERRAMIENTAS el kit del torno (llaves, calibrador, micrómetro) y cada herramienta con su plaquita o diámetro; pie con Tecnología Mecánica, la universidad, nombre del alumno (pedirlo), profesor del curso y número de hoja. Croquis del plato en MONTAJE y líneas rojas sobre la silueta para cada operación. Las tolerancias del plano van en los títulos y el encabezado. Generar con reportlab; el script no viaja con la skill. No hacerla como informe largo.
- Página 2 de control dimensional solo si el estudiante pide el error de la pieza o dicta medidas: Característica, Nominal y tolerancia, Medido, Error mm, Error %, Evaluación y breve análisis. Aclarar que el calibrador (centésimas) no verifica ajustes H6, H3 o m6; eso pide micrómetro o pasa/no pasa. Los datos desconocidos (avance no documentado, cantidad) se marcan como supuesto o referencia en una nota al pie.
- Carpeta de Drive: la que indique el estudiante, con una subcarpeta por pieza. Pedir confirmación antes de subir; los videos grandes (más de 25 MB) pueden no subir por referencia y los sube él a mano. Si Drive rechaza mover o borrar un archivo, no insistir: indicarle cuál borrar.

## 7. PDF 3D o MBD
Es otro flujo, con su propia skill: solidworks-mbd. Si esa skill no está disponible, avisarlo.

## 8. Cierre
Resumir en pocas líneas el resultado, listar qué quedó como supuesto o pendiente (tolerancias en conflicto, Vc o tabla de corte sin confirmar, cantidad) y proponer un siguiente paso concreto.
