# 🗺️ Hoja de ruta de la escuela de cursos

Actualizada el 28 de diciembre de 2026, después de revisar el código. "👨" significa que lo hace o lo decide el papá.

**Dónde está cada cosa.** En el repositorio de la página principal están las reglas (`CLAUDE.md`) y, dentro de `docs/`, la revisión, el diseño de cuentas, las herramientas y el texto para el proyecto de Claude.

## 1. Dónde estamos

✅ **Funciona:** página principal, Inglés con cuentas y repaso, Caligrafía y Matemáticas con 4 temas.

🎯 **Lo que sigue:** una cuenta por familia con un perfil para cada hijo, avances en todos los cursos, zona de padres y certificados corregidos por el servidor.

🔴 **Lo primero:** 👨 revisar quién puede crear cuentas (fase A1), antes de guardar más datos.

**Niveles para todos los cursos:** de 5.º de primaria a 2.º de secundaria. Prioridad: 6.º de primaria y 1.º de secundaria.

### Avance de las cuentas (28 de diciembre)

| Fase | Estado |
|---|---|
| A1 | 🟡 Registro nuevo desactivado (lo hizo el papá). Falta la privacidad del correo en GitHub |
| A2 | 🟡 "Salir" ya cierra solo ese dispositivo. Falta abrir la cuenta sin internet |
| B1 | ✅ Tres tipos de cuenta (administrador, padre, alumno), probado con dos familias inventadas |
| B2 | ✅ Cada hijo entra desde la página principal, probado de verdad |
| B3 | 🟡 Los hijos ven su avance de siempre. Falta probar dos dispositivos a la vez |
| B4 | 🟡 Falta jugar Matemáticas con los dos alumnos y verlo en otro dispositivo |
| B5 | 🟡 El papá ve el avance de los dos. Falta confirmarlo en el celular |

Las copias de seguridad de la base de datos se borraron el 28 de diciembre, con aprobación del papá. Antes del próximo cambio hay que hacer copias nuevas.

**Fase C1:** 🟡 el examen de Matemáticas de 6.º de primaria ya está publicado (`examen.html`): el servidor inventa 20 preguntas, corrige y crea el certificado (aprueba con 14). Falta que un adulto revise un examen de ejemplo y que un alumno lo rinda de verdad. **Sigue:** C2, certificado para imprimir y zona de padres.

Hay una copia de `profiles`, `progress` y `cuentas` en el esquema `respaldo`, hecha antes de crear las tablas de exámenes.

## 2. 👨 Decisiones que faltan

| # | Decisión | Recomendación | Antes de |
|---|---|---|---|
| 1 | ¿GitHub, Supabase y Claude están a nombre de un adulto que cumple la edad? | Confirmarlo o corregirlo | A1 |
| 2 | ¿Quién puede registrarse? | Solo la familia | A1 |
| 3 | ¿Los términos de Supabase y GitHub Pages encajan con este uso? | Leer la sección 6 y decidir | B1 |
| 4 | ¿Una cuenta familiar con perfiles, o cuentas de cada hijo? | Cuenta del adulto con perfiles | B1 |
| 5 | ¿Cuál de las cuentas actuales será la familiar? | La que use un correo de adulto. Si no hay, crear una antes de limitar el registro | A1 |
| 6 | ¿Se aprueba el cambio en la base de datos? | Leerlo juntos y hacer una copia | B1 |
| 7 | ¿Qué temas pide el colegio? | Escribir una lista corta, sin datos del colegio | D1 |

## 3. Las fases

Se hacen en este orden y de una en una. Tamaño: **P** pequeño, **M** mediano, **G** grande.

### A. Ordenar y proteger

| Fase | Qué se hace | Tamaño | Está terminada cuando... |
|---|---|---|---|
| **A1** | 👨 Tomar las decisiones 1, 2 y 5. Limitar el registro en Supabase a la familia. Activar la privacidad del correo en GitHub | P | Un intento de registro muestra "El registro está desactivado" y las cuentas de la familia siguen entrando |
| **A2** | Arreglar Inglés: "Salir" cierra solo ese dispositivo, y la cuenta se puede abrir sin internet si hay copia guardada | P | Sales en un dispositivo y el otro sigue dentro. Abres sin internet, juegas, vuelve la conexión y el avance se guarda |
| **A3** | Jugar de verdad lo que solo se probó simulado: Escribir, Dictado y guardar. Imprimir una hoja de cada curso y medirla | P | Hay una lista de pruebas hechas en computadora y celular, y los fallos están anotados |

### B. Cuentas de la familia

| Fase | Qué se hace | Tamaño | Está terminada cuando... |
|---|---|---|---|
| **B1** | 👨 Copia, aprobación y creación de las tablas nuevas. Prueba con dos familias inventadas | M | La familia B no puede ver ni cambiar nada de la A, e Inglés sigue igual que antes |
| **B2** | Entrar desde la página principal y elegir alumno (`comun/v1/cuenta.js`) | M | Entras una vez, eliges un perfil y sigue elegido al abrir otra página |
| **B3** | Inglés usa el alumno elegido. 👨 Se copia el avance anterior | M | Los puntos son los mismos antes y después. Con dos dispositivos a la vez no se pierde nada |
| **B4** | Matemáticas guarda récords por alumno | P | Dos alumnos en la misma computadora tienen récords distintos y los ven en otro dispositivo |
| **B5** | Zona de padres, primera versión: avances de cada hijo | M | El papá ve los dos cursos de cada hijo en el celular, sin abrir los juegos |

### C. Exámenes y certificados

| Fase | Qué se hace | Tamaño | Está terminada cuando... |
|---|---|---|---|
| **C1** | Un examen de Matemáticas corregido por el servidor, para un solo nivel | G | Un adulto revisó las preguntas. Las respuestas no aparecen en el navegador ni en GitHub, y no se puede crear un certificado desde la consola |
| **C2** | Certificado para imprimir, e intentos y certificados en la zona de padres | M | El código impreso coincide con el de la zona de padres |
| **C3** | El mismo examen para los otros niveles, y después Inglés con preguntas nuevas | G | Cada nivel tiene 3 veces más preguntas que las que salen en un examen |

Caligrafía no tendrá examen automático: la letra la mira una persona. Más adelante se puede guardar "hoja practicada".

### D. Contenido para los cuatro niveles

Se puede intercalar con B y C cuando apetezca cambiar de tema.

| Fase | Qué se hace | Tamaño | Está terminada cuando... |
|---|---|---|---|
| **D1** | 👨 Comparar los temas actuales con los del colegio | P | Hay una tabla de temas por nivel: está, falta o no hace falta |
| **D2** | Matemáticas: geometría (ángulos, áreas y volumen) | M | Los cuatro niveles tienen ejercicios con respuestas comprobadas |
| **D3** | Matemáticas: potencias, álgebra y ecuaciones | M | Igual que D2, para 1.º y 2.º de secundaria |
| **D4** | Inglés: camino sugerido por nivel, más frases y "aprendida" solo desde la caja 3 | M | Cada nivel dice por dónde empezar, y un adulto que sabe inglés revisó las frases nuevas |
| **D5** | Caligrafía: camino sugerido por nivel | P | Eliges tu curso y te propone una hoja |
| **D6** | Lenguaje v1: 40 palabras con tilde y una lectura. 👨 Crear el repositorio | M | Un adulto revisó las palabras y la lectura, y hay contenido para los cuatro niveles |

### E. Más adelante

- 👨 Recuperar la contraseña por correo. Necesita SMTP y probablemente un dominio, que cuesta dinero.
- Cuentas propias para hijos que ya tengan la edad.

### Aprender mientras avanzamos

Cada fase puede dejar **un** material corto en `aprende/`, en la página principal. Allí está la lista de temas previstos.

## 4. Lo que ya está hecho

Los números son los de la hoja de ruta anterior.

| Antes | Fase | Estado comprobado |
|---|---|---|
| 1 | No perder avance | ✅ Falta abrir la cuenta sin internet (A2) |
| 2 | Cambiar el apodo | ✅ |
| 3 | Repaso con 5 cajas | ✅ |
| 4 | Página principal | ✅ |
| 5 | Caligrafía v1 | ✅ Falta medir una hoja en papel (A3) |
| 6 | Tabla por curso | ✅ Falta probarla jugando (A3) |
| 8 | Matemáticas v1 | ✅ 180.000 cálculos sin errores |
| 10 | Escribir y dictado | ✅ Falta probarlo jugando (A3) |

Lo pendiente cambió de lugar: 0 → A1, 7 → B2, 9 → D6, 11 → B3 y 12 → E.

## 5. Temas y consejos para cada curso

### Sobre el currículo de Bolivia

⚠️ Los temas de abajo cubren sobre todo 6.º de primaria y 1.º de secundaria. Los de 5.º de primaria y 2.º de secundaria son una propuesta por confirmar en la fase D1. Se apoyan en dos textos del Ministerio de Educación: [6.º de primaria, 2025](https://lapaz.bo/wp-content/uploads/2026/01/6to-ano-de-escolaridad-2025.pdf) y [1.º de secundaria, 2022, segundo y tercer trimestre](https://edumedia-depot.gei.de/bitstreams/406b8d16-3338-43b6-ad42-80124a3aa53d/download). Están copiados en otros sitios; no los comprobé en la web del Ministerio.

⚠️ El Ministerio anunció [un currículo nuevo desde 2027](https://eldeber.com.bo/pais/ministra-educacion-este-2026-tenemos-ordenar-sistema-2027-empezar-nueva-curricula_1768947537). No encontré el documento final. Compara los temas con lo que pida tu colegio.

### ✍️ Caligrafía: `curso_de_caligrafia`

El 6.º de primaria no la muestra como tema en su índice, así que los niveles son una propuesta propia. En una revisión de estudios escolares, enseñar a escribir a mano mejoró la claridad y la rapidez; practicar solo movimientos no bastó ([resumen de Santangelo y Graham](https://www.readingrockets.org/research-by-topic/comprehensive-meta-analysis-handwriting-instruction)). Por eso conviene pasar pronto a palabras y frases.

- **Nivel 1:** letras sueltas por familias (a, c, d, g, o...), con ñ y tildes.
- **Nivel 2:** unir letras y escribir palabras.
- **Nivel 3:** frases, números y signos.
- **Nivel 4:** textos cortos, primero claros y luego más rápidos.

**Ya hecho:** eliges una letra o escribes un texto, eliges el tamaño y presionas "Imprimir". Sin cuentas ni progreso.

**La letra:** usa la familia **Playwrite**, hecha para aprender a escribir.

- Tiene una versión "Guides" con las líneas ya dibujadas; el guion bajo `_` imprime solo las líneas.
- Hay modelos de [España](https://fontsource.org/fonts/playwrite-es-guides/about) y [Perú](https://fontsource.org/fonts/playwrite-pe-guides/about), entre otros. No encontré uno de Bolivia: imprime dos o tres y elige el más parecido a tu cuaderno.
- Su licencia es SIL Open Font 1.1, que permite usarla y publicarla gratis. Guarda el archivo de la letra y el de su licencia dentro del repositorio.

**Cada hoja lleva:** un modelo oscuro, una línea en gris claro para repasar y varias líneas vacías.

### 🔢 Matemáticas: `curso_de_matematicas`

- **Nivel 1, repaso:** las cuatro operaciones, fracciones y decimales. Es una base que propongo yo.
- **Nivel 2, 6.º de primaria:** números enteros, operaciones combinadas, proporciones, regla de tres, porcentajes, ángulos, áreas y volumen.
- **Nivel 3, 1.º de secundaria:** regla de tres compuesta, plano cartesiano, teorema de Pitágoras, polígonos y círculo.

- **2.º de secundaria (por confirmar):** potencias, expresiones algebraicas y ecuaciones de primer grado.

**Ya hecho:** enteros, 4 operaciones, fracciones y decimales, regla de tres y porcentajes, en los cuatro niveles. 10 ejercicios en pantalla y hojas de 20.

**Mezcla los temas.** En un estudio con 63 estudiantes de séptimo grado, quienes practicaron mezclado sacaron 65 en promedio, contra 29 del otro grupo, en problemas de pendiente evaluados 30 días después ([What Works Clearinghouse](https://ies.ed.gov/ncee/wwc/Study/89950)).

**Las hojas:** el programa inventa los números y calcula las respuestas, que van en una página aparte. Muestra un "número de hoja" para volver a imprimir la misma.

### 📖 Lenguaje: `curso_de_lenguaje`

- **Nivel 1:** tildes, uso de b/v, c/s/z y h, puntos y comas. Es una base que propongo yo.
- **Nivel 2, 6.º de primaria:** comprensión de lectura, modos del verbo, paréntesis, onomatopeyas, autobiografía y planificar un texto.
- **Nivel 3, 1.º de secundaria:** tipos de descripción, metáfora y símil, lectura literal, inferencial y crítica, y clases de palabras.

**Primera versión (fase D6):** un juego de tildes con 40 palabras, usando las mismas 5 cajas del inglés, y una hoja con una lectura corta y 5 preguntas.

**Cuidado con los textos:** escribe lecturas propias o usa obras con permiso. No copies páginas de libros escolares. Una computadora puede corregir tildes, pero una redacción necesita que la lea una persona.

### 🖨️ Cómo hacer las hojas imprimibles

**Recomendación:** una página web con estilos de impresión y un botón que llama a `window.print()`. En la ventana de impresión también se puede elegir "Guardar como PDF". No hace falta ninguna librería.

```css
@page { size: A4; margin: 15mm; }
@media print {
  .no-imprimir { display: none; }
  .hoja { break-after: page; }
  .ejercicio { break-inside: avoid; }
}
```

- `@page` funciona en los navegadores recientes desde diciembre de 2024; en los viejos puede fallar ([MDN](https://developer.mozilla.org/docs/Web/CSS/@page)).
- Mira qué papel usa tu impresora: carta o A4. Mide en milímetros, no en píxeles.
- Imprime al 100 %, sin "ajustar a la página", y comprueba una línea con una regla.
- Haz las líneas con bordes o dibujos SVG, porque el navegador puede no imprimir los colores de fondo.
- No pongas nombres reales en las hojas publicadas; deja una línea para escribirlo a mano.

## 6. 👨 Cuentas, edad y privacidad

Esto no es asesoría legal.

### Edades mínimas

| Servicio | Qué dice | Qué hacer |
|---|---|---|
| GitHub | [No permite usuarios menores de 13 años](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service), y una cuenta no se comparte entre personas. | 👨 Un adulto que cumpla la edad es el dueño y publica. |
| Supabase | Su [política de privacidad](https://supabase.com/privacy) dice que sus servicios no son para menores de 13. Los datos de los usuarios de una aplicación quedan a cargo de quien la hizo. | 👨 La cuenta de administración es del papá. |
| Claude, si lo usan | [Pide 18 años](https://support.claude.com/en/articles/13117299-minimum-age-requirement-access-restriction). | 👨 El papá maneja la cuenta. |

Además, los [términos de Supabase](https://supabase.com/terms) describen un uso profesional, no de consumidor, y piden tener los permisos necesarios sobre los datos guardados. 👨 Hay que leerlos y decidir si este proyecto encaja.

### Datos de otros niños

- **Bolivia:** según la [prensa de septiembre de 2026](https://www.opinion.com.bo/tendencias/quien-queda-tus-datos-bolivia-todavia-tiene-ley-que-obligue-responder/20260916111314996213.html), no había una ley general de datos personales. El [Código Niña, Niño y Adolescente](https://www.lexivox.org/norms/BO-L-N548.xhtml) sí protege la privacidad y la imagen de los menores (artículos 143 y 144).
- **Estados Unidos:** la norma COPPA protege a menores de 13 años y habla de sitios [con fines comerciales](https://www.law.cornell.edu/cfr/text/16/312.2). Un proyecto familiar gratis y sin anuncios podría quedar fuera, pero no lo pude confirmar. Si hubiera anuncios, ventas o usuarios de otros países, conviene consultar a un especialista.

### Recomendación: el camino más seguro

1. Solo la familia usa cuentas: una del adulto, con un perfil por hijo. Los demás juegan **sin cuenta**, así su progreso no sale de su dispositivo.
2. 👨 Desactivar el registro de usuarios nuevos en Supabase (fase A1). El juego ya tiene un mensaje para ese caso.
3. Pedir lo mínimo: nada de nombre completo, colegio, fecha de nacimiento, foto o ubicación. El apodo no debe ser el nombre real.
4. Publicar una página corta de privacidad: qué se guarda, para qué, dónde y cómo pedir que se borre.
5. 👨 Para borrar a alguien, se elimina su cuenta en Supabase. Su perfil y su progreso se borran junto con ella.
6. Nunca poner en el código la clave secreta de Supabase (`secret` o `service_role`). La "publicable" que ya está sí puede verse.

GitHub también dice que Pages [no debe usarse para enviar contraseñas](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits). En este juego la contraseña va del navegador a Supabase y no pasa por GitHub, pero la página que la pide sí está en Pages. 👨 No encontré una aclaración oficial para este caso; es otra razón para tener pocas cuentas.

## 7. Cómo ayuda el inglés a recordar

1. **Repaso espaciado: volver a ver algo días después.** Una revisión de 48 experimentos encontró un efecto de mediano a grande al aprender otro idioma. Separar más los repasos ayudó más a largo plazo. Que los intervalos fueran iguales o crecientes dio lo mismo ([Kim y Webb, 2022](https://eld.bl.uk/catalog/100152978253_0x000001)).
2. **Recuperación activa: sacar la respuesta de tu memoria.** Al comparar diez técnicas de estudio, solo dos recibieron la nota más alta: hacerse pruebas y repartir el estudio en el tiempo. Subrayar y releer quedaron abajo ([Dunlosky y otros, 2013](https://www.pubmed.gov/26173288/)).
3. **Mezclar temas.** La misma revisión le da utilidad moderada. Sirve para mezclar palabras, frases y gramática.

### El juego de las 5 cajas (ya funciona)

Cada palabra vive en una caja. Si aciertas, sube; si fallas, vuelve a la caja 1.

| Caja | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Vuelve a salir en | 1 día | 3 días | 7 días | 14 días | 30 días |

Estos números son una propuesta para empezar, no una regla científica. El repaso diario muestra hasta 20 palabras. La fecha usa la hora local, no la universal: a las 8 de la noche en Bolivia, la universal ya marca "mañana".

## 8. Límites de los planes gratuitos

| Supabase Free | Límite |
|---|---|
| Proyectos activos | 2 (usar **uno solo** para todos los cursos) |
| Base de datos | 500 MB |
| Usuarios activos al mes | 50.000 |
| Datos enviados al mes | 5 GB, más 5 GB desde caché |
| Archivos | 1 GB |
| Copias de seguridad automáticas | No incluye |
| Pausa | Tras 1 semana con poca actividad |
| Correos del servicio incluido | 2 por hora y solo a miembros del equipo del proyecto |

Fuentes: [precios](https://supabase.com/pricing.md), [pausa](https://supabase.com/docs/guides/platform/free-project-pausing) y [correo](https://supabase.com/docs/guides/auth/auth-smtp). El plan de pago empieza en 25 dólares al mes; hoy no hace falta. Si el proyecto se pausa, 👨 puede reactivarlo desde el panel.

| GitHub Pages | Límite |
|---|---|
| Tamaño del sitio publicado | 1 GB |
| Visitas (datos enviados) | 100 GB al mes, límite flexible |
| Publicaciones | 10 por hora, límite flexible |
| Uso | No es para tiendas ni negocios en línea |
| Con cuenta gratuita | El repositorio debe ser público |

Fuentes: [límites](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) y [tipos de sitio](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages).

**En la práctica:** el espacio alcanza de sobra para una familia. Lo que más puede molestar es la pausa, la falta de copias y el correo.

## 9. Cómo está armado

- **Un repositorio por curso.** Si uno se rompe, los demás siguen.
- **Todos comparten origen**, es decir, el comienzo de la dirección web. Por eso comparten la cajita `localStorage` y pueden compartir la sesión ([MDN](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy?lang=en)). También por eso no se publica ahí código ajeno.
- **Lo común irá en la página principal**, en `comun/v1/`. Un cambio que pueda romper algo va en `v2`, para pasar los cursos de uno en uno. Esas direcciones no funcionan al abrir un archivo con doble clic: hace falta un servidor de prueba.
- **Tablas nuevas:** necesitan RLS y permisos `grant`. Desde el 30 de octubre de 2026 [no se abren solas](https://supabase.com/changelog/45329-breaking-change-tables-not-exposed-to-data-and-graphql-api-automatically.md) a las aplicaciones.

| Palabra | Qué es |
|---|---|
| **Repositorio** | La carpeta de un proyecto en GitHub, con su historia de cambios |
| **Commit** | Un cambio guardado en esa historia |
| **GitHub Pages** | El servicio que convierte un repositorio en una página web |
| **Supabase** | El servicio que guarda las cuentas y el avance en internet |
| **Tabla / fila** | Una tabla es como una hoja de cálculo; una fila es una línea |
| **RLS** | Reglas de la base de datos: "cada familia solo ve lo suyo" |
| **localStorage** | Una cajita de datos del navegador, en ese dispositivo |
| **SMTP** | El sistema que usa una aplicación para enviar correos |

## 10. Lo que no se pudo verificar

- El currículo boliviano definitivo para 2027 y si los textos usados siguen vigentes. Tampoco vimos el primer trimestre de Matemáticas de 1.º de secundaria.
- Un modelo oficial de letra para Bolivia.
- Si COPPA se aplica a un proyecto familiar como este: no se pudo abrir la guía oficial de preguntas frecuentes.
- La respuesta de GitHub y Supabase sobre un caso exacto como este, y la fecha de la última versión de los términos de Supabase.
- Hasta cuándo se puede recuperar un proyecto pausado. La página de Supabase dice 1 año, pero una parte de ella menciona 90 días.
- El juego con una cuenta real, y el SQL de cuentas dentro de Supabase: solo se probó en una base de datos local.
