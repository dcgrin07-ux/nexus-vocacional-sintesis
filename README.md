# Nexus Vocacional Síntesis

Aplicación web instalable para uso profesional. Importa informes PDF descargados de Nexus Vocacional, Holland, Estudio, SOVI y Realidad Ocupacional, además de JSON de integración (`schemaVersion: 1`).

## Uso

- Abrir `index.html` en un navegador o alojar la carpeta en un hosting estático con HTTPS para instalarla como PWA.
- Importar una carpeta con informes PDF/JSON o seleccionar varios archivos. En el primer PDF, se descarga el lector PDF.js desde jsDelivr; los documentos se procesan en el dispositivo y no se transmiten. Los PDF escaneados sin texto seleccionable se conservan en el archivo fuente, aunque no sea posible extraer su contenido.
- Revisar persona, edad y orientador/a; si la carpeta contiene más de una persona, indicar cuál se integrará.
- Generar y editar la devolución en el área de informe.
- **Guardar informe PDF** guarda una copia en el historial local y abre la impresión optimizada, conservando los gráficos. En Android, elegir “Guardar como PDF”.
- **Exportar integración JSON** descarga el informe editable, metadatos y fuentes completas. Los PDF originales se adjuntan en Base64 para recuperarlos desde una app futura.
- **WhatsApp** abre la hoja nativa para elegir WhatsApp o, si no está disponible, WhatsApp Web con un mensaje listo para revisar y enviar.

## Interpretación

El motor de esta versión es local, determinista y basado en reglas de integración: no usa una IA remota, no transmite datos y no se presenta como un diagnóstico. Mantiene separados intereses, autopercepción de aptitudes, autoeficacia IAMI, preferencias de aprendizaje, hábitos y preferencias ocupacionales. Las opciones de carreras son hipótesis para explorar, no predicciones de empleo. El profesional puede editar todo el texto antes de guardar, imprimir o compartir.

Marcos de referencia: Holland/RIASEC y O*NET Interest Profiler; Social Cognitive Career Theory; orientación y diseño de vida narrativo/contextual. Ver enlaces de fuentes dentro de la app.

## Formato de integración

El JSON final contiene `schemaVersion`, `appId: nexus-vocacional-sintesis`, persona evaluada, orientador/a, fuentes completas (`sources`), catálogo de archivos fuente y la devolución editable (`reportHtml` y `reportText`). Así una app integradora futura puede recuperar cada resultado original sin limitarse a un resumen.

No requiere servidor de aplicación ni API key. El lector PDF se carga bajo demanda desde jsDelivr y requiere conexión durante la primera lectura. El historial se guarda en el almacenamiento local del navegador; exportar el JSON conserva una copia portable.
