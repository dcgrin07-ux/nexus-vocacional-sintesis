# Nexus Vocacional Síntesis

Aplicación web instalable para uso profesional. Importa archivos JSON de integración (`schemaVersion: 1`) generados por Nexus Vocacional, Holland, Estudio, SOVI y Realidad Ocupacional.

## Uso

- Abrir `index.html` en un navegador o alojar la carpeta en un hosting estático con HTTPS para instalarla como PWA.
- Importar una carpeta con informes o seleccionar varios JSON.
- Revisar persona, edad y orientador/a; si la carpeta contiene más de una persona, indicar cuál se integrará.
- Generar y editar la devolución en el área de informe.
- **Guardar** almacena una copia en el historial local de este dispositivo y descarga un JSON `nexus-vocacional-sintesis` que incluye informe, metadatos y los informes fuente íntegros.
- **Imprimir / PDF** abre el diálogo de impresión del navegador.
- **Enviar** abre la hoja de compartir del dispositivo, adjuntando el JSON integrado cuando el navegador lo permite; si no, abre un borrador de correo con el texto.

## Interpretación

El motor de esta versión es local, determinista y basado en reglas de integración: no usa una IA remota, no transmite datos y no se presenta como un diagnóstico. Mantiene separados intereses, autopercepción de aptitudes, autoeficacia IAMI, preferencias de aprendizaje, hábitos y preferencias ocupacionales. Las opciones de carreras son hipótesis para explorar, no predicciones de empleo. El profesional puede editar todo el texto antes de guardar, imprimir o compartir.

Marcos de referencia: Holland/RIASEC y O*NET Interest Profiler; Social Cognitive Career Theory; orientación y diseño de vida narrativo/contextual. Ver enlaces de fuentes dentro de la app.

## Formato de integración

El JSON final contiene `schemaVersion`, `appId: nexus-vocacional-sintesis`, persona evaluada, orientador/a, fuentes completas (`sources`), catálogo de archivos fuente y la devolución editable (`reportHtml` y `reportText`). Así una app integradora futura puede recuperar cada resultado original sin limitarse a un resumen.

No requiere servidor de aplicación, API key ni dependencias externas. El historial se guarda en el almacenamiento local del navegador; exportar el JSON conserva una copia portable.
