# Informes de Predicación — Congregación El Rio

## Archivos (15 páginas + 8 scripts)

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Menú de inicio: fecha, filas de grupos y conductores, accesos a toda la congregación |
| `index-grupo1.html` a `index-grupo6.html` | Formulario que llena cada publicador |
| `conductor-grupo1.html` a `conductor-grupo6.html` | Panel del conductor (quién entregó, horas, gráfica, PDF). Ya no pide contraseña |
| `dashboard-unificado.html` | Resumen de los 6 grupos, metas de precursores y asistencia |
| `informe-unificado.html` | Junta los 6 grupos y actualiza la hoja "GRUPOS- PARA INFORMES 2026" |
| `Code-Grupo1.gs` a `Code-Grupo6.gs` | Backend de cada grupo (pegar en Apps Script de la hoja de ese grupo) |
| `Code-Unificado.gs`, `Code-Asistencia.gs` | Backends de la hoja unificada y de asistencia |

Las URLs de Apps Script ya están dentro de cada archivo; no hay que pegar nada.

## Publicar un cambio

1. Subir los HTML modificados a GitHub (misma carpeta, mismo nombre).
2. Si cambió un `Code-GrupoN.gs`: en Apps Script pegar el código, guardar y **Implementar > Administrar implementaciones > Editar > Nueva versión**.
3. Los teléfonos pueden tardar un rato en mostrar la versión nueva; cerrar y abrir la página la actualiza.

## Agregar o quitar un publicador

Se cambia en tres lugares del grupo:

1. **`index-grupoN.html`**: la lista `<select id="nombre">`, en orden alfabético, con el formato `Apellido, Nombre`.
2. **`index-grupoN.html`**: si es mujer, agregarla en la lista `nombresFemeninos` (decide "hermano" o "hermana" en el agradecimiento).
3. **`Code-GrupoN.gs`**: ajustar `TOTAL_PUBLICADORES` (G1=17, G2=14, G3=13, G4=14, G5=16, G6=17 al día de hoy).

Además, en la hoja del grupo, agregar el nombre en la columna A. El conductor y el resumen leen de las hojas.

Para la hoja unificada: la fila debe tener en la columna A el número del grupo y en la B el nombre como `Apellido, Nombre` (con coma), dentro del bloque de ese grupo. El informe unificado solo actualiza filas que ya existen; no las crea.

## Uso mensual

- El publicador entra a su formulario, elige su nombre, marca participación, cursos, tipo de precursor y horas, y toca **Enviar informe**. Se puede volver a enviar: el último envío reemplaza al anterior.
- Los informes se reportan con un mes de desfase: en noviembre se llena el informe de octubre.
- El conductor abre su panel y ve quién falta y quién ya entregó.
- Cada informe se envía también a la hoja unificada en el momento.

## Tema claro y oscuro

Cada página sigue el modo del teléfono. El botón de la luna o el sol, arriba a la derecha, lo cambia y lo recuerda.
