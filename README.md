# Aventura en Ingles

Juego para aprender ingles. Las cuentas y el progreso se guardan en Supabase.
La libreria supabase.js es @supabase/supabase-js 2.120.1 (copia local).

## Camino por curso

Eliges tu curso (o lo toma de tu cuenta) y la página dice por dónde empezar. Los temas de frases están en `frases.js`: 35 temas con 6 frases cada uno.

| Curso | Temas del plan de Bolivia | Agregados ("extra") |
|---|---|---|
| 5.º de primaria | Esto y aquello, deportes, casa, datos personales, comprar, la hora, pasado de *to be* | |
| 6.º de primaria | Museo, posesivos, futuro con *going to*, preguntas, trabajos, verbos regulares en pasado, *was/were*, diario | |
| 1.º de secundaria | Saludos, presentarse, países, útiles y computadora, familia, ropa, describir y órdenes, barrio, rutina | Pedir ayuda en clase |
| 2.º de secundaria | Escuela y carnaval, caminos y transporte, clima, comida, tiempo libre, presente continuo, *can*, emociones y música | Contar lo que pasó, hacer planes |

**De dónde sale:**

- Plan de Bolivia (RM 1040/2022), leído en Docentes App: [Lengua Extranjera de secundaria](https://www.docentes.app/contenidos/secundaria/lengua-extranjera) y [Comunicación y Lenguajes de primaria](https://www.docentes.app/contenidos/primaria/comunicacion-y-lenguajes), que incluye inglés. No pudimos abrir el documento en la web del Ministerio.
- Los "extra" se apoyan en el [Marco Común Europeo, descriptores para 11 a 15 años](https://rm.coe.int/16808b1689) y en su [colección de descriptores](https://rm.coe.int/168045b15f), del Consejo de Europa. Pedir ayuda en clase es idea nuestra dentro de ese nivel inicial.
- Las frases, el orden de los pasos y las metas (5 aciertos de 6) son propuesta nuestra. **Falta que un adulto que sepa inglés revise las frases.**

**Lo que falta del plan:** en 1.º, el alfabeto, los números hasta 100, animales y las canciones. En 2.º, los verbos con *go*, *put* y los del clima. La pronunciación en los dos.

## Palabra "aprendida"

Una palabra está aprendida cuando llega a la caja 3 del repaso. Antes bastaba acertarla una vez; esas palabras siguen guardadas como "acertadas".

La página reparte las palabras en cuatro grupos que suman el total: aprendidas (caja 3 o más), en camino (caja 2), acertadas (el resto de las acertadas) y por acertar.

## Exámenes del juego y certificado

Los exámenes de este juego, la graduación y la prueba final no dan certificado. El certificado sale de un examen aparte, en `examen.html` de la página principal, y no exige terminar el juego.

## Lecciones

Cada uno de los 35 temas tiene su lección: explicación, cuadro, palabras con audio, ejemplos, errores comunes, pronunciación y enlaces. Hay 11 lecciones más de gramática para Intermedio y Avanzado. Los textos son propios (`lecciones.js`).

Los 51 enlaces son del British Council, gratuitos y sin registro para leer. Se abrieron uno por uno el 28 de diciembre de 2026. La pronunciación escrita con letras del español es solo una ayuda aproximada. **Falta que un adulto que sepa inglés revise las lecciones.**
