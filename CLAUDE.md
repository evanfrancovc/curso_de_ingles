# Curso de Inglés: guía para agentes

Las reglas completas están en el `CLAUDE.md` del repositorio de la página principal (`<usuario>.github.io`, del mismo dueño que este). **Léelo antes de cambiar algo.** La hoja de ruta está en `curso_de_ingles/HOJA_DE_RUTA.md`.

## Lo propio de este curso

- Todo el juego está en `index.html`. `supabase.js` es una copia de la librería: no la edites.
- El avance actual vive en `public.progress`, con `course = "ingles"`, y se copia en `localStorage` con el prefijo `aventura-en:`. No cambies su forma sin leer también los avances antiguos.
- `mergeSaves` junta dos avances. Si agregas un dato al avance, agrégalo también ahí y en `fresh()`.
- Las fechas usan la hora local (`toLocaleDateString("en-CA")`), no `toISOString()`.
- Las preguntas de este archivo son públicas: sirven para practicar, no para certificados.
- `HOJA_DE_RUTA.md` es la hoja de ruta de **todos** los cursos.

## Lo mínimo, si no puedes abrir las reglas completas

- Habla en español sencillo. "👨" marca lo que decide el papá.
- Este repositorio es público: sin claves secretas, contraseñas, nombres, correos ni datos de usuarios.
- Pregunta antes de cambiar la base de datos, borrar, instalar o publicar. Publica solo lo probado.
- Si aparece una herramienta nueva e importante, propone un material corto para `aprende/` en la página principal (máximo uno por fase).
