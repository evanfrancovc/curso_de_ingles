# Curso de Inglés: guía para agentes

Las reglas completas están en el `CLAUDE.md` del repositorio de la página principal (`<usuario>.github.io`, del mismo dueño que este). **Léelo antes de cambiar algo.** La hoja de ruta (`HOJA_DE_RUTA.md`) y el traspaso (`docs/TRASPASO.md`) están en ese mismo repositorio.

## Lo propio de este curso

- El juego está en `index.html`. `frases.js` tiene las frases por tema y el camino sugerido de cada curso. `supabase.js` es una copia de la librería: no la edites.
- El avance actual vive en `public.progress`, con `course = "ingles"`, y se copia en `localStorage` con el prefijo `aventura-en:`. No cambies su forma sin leer también los avances antiguos.
- `lecciones.js` tiene una lección por tema (misma clave que el `id` del tema) y 11 de gramática (`g2-`, `g3-`). La lección se ve antes de practicar. Si agregas un tema, agrega su lección y su nombre en `REGLA`. Las lecciones están abiertas en todos los niveles.
- Los enlaces van en `ENLACES`: solo gratuitos, aptos para menores y abiertos uno por uno antes de publicar.
- En `frases.js`, cada frase debe tener **un solo orden correcto** de palabras. No cambies el `id` de un tema: su mejor resultado se guarda en `best["tema:<id>"]`.
- "Acertada" (`learned`) no es "aprendida" (caja 3 o más en `box`). No borres `learned`: guarda el avance antiguo.
- Un tema sin `plan` no viene del plan de Bolivia; en la página dice "extra". Las fuentes están en `README.md`.
- El curso del alumno se lee de `cuentas`. `curso` en el avance solo se llena si la persona elige otro.
- `mergeSaves` junta dos avances. Si agregas un dato al avance, agrégalo también ahí y en `fresh()`.
- Las fechas usan la hora local (`toLocaleDateString("en-CA")`), no `toISOString()`.
- Las preguntas de este archivo son públicas: sirven para practicar, no para certificados.
- `manual.html` es el manual para quien usa el curso (alumnos y papás); su estilo está en `comun/v1/manual.css` de la página principal. Si cambias un botón, una pantalla o una regla del curso, corrige también el manual. Cabe en dos hojas.

## Lo mínimo, si no puedes abrir las reglas completas

- Habla en español sencillo. "👨" marca lo que decide el papá.
- Este repositorio es público: sin claves secretas, contraseñas, nombres, correos ni datos de usuarios.
- Pregunta antes de cambiar la base de datos, borrar, instalar o publicar. Publica solo lo probado.
- Si aparece una herramienta nueva e importante, propone un material corto para `aprende/` en la página principal (máximo uno por fase).
