# Skills de Claude para torno CNC y MBD (SolidWorks / SolidCAM)

Dos skills de Claude hechas por un estudiante de Ingeniería Mecatrónica para el curso de Tecnología Mecánica. Están en fase de pruebas y se buscan testers.

| Skill | Qué hace |
|---|---|
| `solidcam-torno` | Lee un plano y una pieza, planea las operaciones de torneado, programa y simula en SolidCAM 2025, calcula RPM, genera el código G (SSCNC Fanuc 0i-T), la hoja de proceso y la carta tecnológica. |
| `solidworks-mbd` | Genera el PDF 3D (MBD) de una pieza en SolidWorks: cotas, tolerancias, mínimo 3 vistas, una sola hoja y cajetín con logo. |

## Estado: beta

Esto no es una herramienta terminada. Hay cosas sin verificar y están marcadas como tal dentro de cada SKILL.md:

- Por qué una entrega de MBD salió en 2 o 3 hojas (hipótesis: la plantilla base trae Sheet 2).
- Si las brocas van en G97 según el código del curso.
- La tabla de velocidades de corte del curso, de donde sale la Vc para las RPM.

Las RPM, tolerancias y código G que genere la skill deben revisarse antes de entregarlos. No sustituyen al profesor ni a la norma.

## Requisitos

- Claude con skills habilitadas (claude.ai o Claude Code).
- Para simular de verdad: SolidWorks 2025 (Student Edition sirve), SolidCAM 2025 Turning y la app de escritorio de Claude conectada al computador (control de pantalla). Sin eso la skill solo lee el plano, planea, calcula y escribe el código, y lo dice.
- SSCNC (Nanjing Swansoft) si quieres correr el código G.

## Instalación

1. Descarga este repositorio (botón Code, Download ZIP) o clónalo.
2. Cada carpeta (`solidcam-torno`, `solidworks-mbd`) es una skill con su `SKILL.md`. Comprímela en un ZIP con el `SKILL.md` en la raíz del ZIP y súbela en Claude, Configuración, Capacidades, Skills.
3. En Claude Code: copia las carpetas a `~/.claude/skills/`.

## Cómo probarla (5 a 15 minutos)

Prueba mínima, sin software CAD:
1. Pega o adjunta un plano de una pieza torneada simple (un eje o casquillo con 2 o 3 diámetros).
2. Escribe: "Planea las operaciones de torneado y calcula las RPM. Material: acero 1045."
3. Revisa si el orden de operaciones, el encabezado del código G y las RPM tienen sentido.

Prueba completa (con SolidWorks y SolidCAM): pasa un plano y el `.SLDPRT` y pídele la simulación y el código G.

## Qué quiero que me reporten

Abre un issue y copia en él la plantilla que corresponda de la carpeta `plantillas-issues/`:
- **Error**: algo que la skill hizo mal (cálculo, código G, clic que no funciona, dato inventado).
- **Prueba exitosa**: qué pieza probaste y qué salió bien; también sirve.
- **Sugerencia**: cosas que faltan (otros materiales, otras operaciones, otros softwares).

Lo más útil: la pieza o el plano (puede ser inventado), lo que le pediste, qué esperabas y qué pasó. No subas planos con información confidencial ni tus datos personales.

## Qué no hay en este repositorio

Datos personales del autor, planos del curso ni material con derechos de autor (tablas del libro de Casillas, cartas del profesor). La skill pide al usuario esos archivos cuando los necesita.

## Licencia

MIT. Ver `LICENSE`.
