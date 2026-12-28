# 🗺️ Hoja de ruta: de un juego de inglés a una escuela de cursos

Investigación hecha el 28 de diciembre de 2026. Los límites y las reglas de los servicios cambian: revisa los enlaces antes de decidir.

**Cómo leerla:** "👨" significa que ese paso lo hace o lo decide tu papá. No hay que hacer todo: cada fase sirve por sí sola.

## 0. ✅ Estado al 28 de diciembre de 2026

| # | Fase | Estado |
|---|---|---|
| 0 | 👨 Cuentas y reglas | ⏳ Pendiente de confirmar (sección 10) |
| 1 | No perder avance | ✅ Hecha |
| 2 | Cambiar el apodo | ✅ Hecha |
| 3 | Repaso con 5 cajas | ✅ Hecha |
| 4 | Página principal | ✅ Hecha |
| 5 | Caligrafía v1 | ✅ Hecha |
| 6 | Tabla por curso | ✅ Hecha (con copia de respaldo antes del cambio) |
| 7 | Código común | ⬜ Pendiente |
| 8 | Matemáticas v1 | ✅ Hecha: enteros, 4 operaciones, fracciones y decimales, regla de tres y % |
| 9 | Lenguaje v1 | ⬜ Pendiente (falta crear el repositorio) |
| 10 | Escribir y dictado | ✅ Hecha |
| 11 | Dos dispositivos | 🟡 Una parte: ya se juntan los avances hechos sin internet. Falta el caso de jugar en dos a la vez |
| 12 | Recuperar contraseña | ⬜ Pendiente (👨 necesita SMTP) |

**Niveles para todos los cursos:** desde 5.º de primaria hasta 2.º de secundaria. Los usuarios principales están en 6.º de primaria y 1.º de secundaria.

**Pendiente por niveles**

- Matemáticas: geometría, álgebra y ecuaciones.
- Lenguaje: preparar contenido para los cuatro niveles.
- Caligrafía e Inglés: revisar su contenido pensando en esos cuatro niveles.
- Comparar los temas con lo que pida el colegio.

**Por revisar**

- Las fases 6 y 10 se probaron con un Supabase simulado y pruebas en la base de datos. Falta probarlas jugando.
- 👨 Borrar la copia de respaldo de las tablas cuando todo funcione bien unos días.
- Las secciones 2 y 4 describen cómo estaba el proyecto **antes** de estos cambios. El cambio de tabla de la sección 4 ya se aplicó: no hay que ejecutarlo otra vez.

## 1. El plan en un minuto

1. 👨 Resolver primero las cuentas y la edad (sección 7).
2. Arreglar un caso en que el juego de inglés puede perder avance.
3. Agregar repaso espaciado al inglés. Es la mejora que más ayuda a aprender.
4. Crear la página principal, muy simple, solo con enlaces.
5. Crear Caligrafía. Es el curso nuevo más fácil: imprime hojas y no necesita cuentas.
6. Preparar las cuentas y las tablas para varios cursos.
7. Crear Matemáticas y después Lenguaje.

### Palabras que vas a necesitar

| Palabra | Qué es |
|---|---|
| **Repositorio** | La carpeta de un proyecto en GitHub, con su historia de cambios. |
| **GitHub Pages** | El servicio de GitHub que convierte un repositorio en una página web. |
| **Supabase** | El servicio que guarda las cuentas y el progreso en internet. |
| **Tabla / fila** | Una tabla es como una hoja de cálculo; una fila es una línea de ella. |
| **RLS** | Reglas de la base de datos: "cada usuario solo ve y cambia sus propias filas". |
| **localStorage** | Una cajita de datos dentro del navegador, en ese dispositivo. |
| **Origen** | El comienzo de una dirección web, por ejemplo `https://<usuario>.github.io`. |
| **SMTP** | El sistema que usa una aplicación para enviar correos. |

## 2. Cómo está hoy el curso de inglés

**Lo que ya funciona bien**

- 74 palabras en tres niveles, más las 400 más usadas. Hay 25 frases y 90 preguntas de gramática con explicación.
- Muestra la respuesta correcta al momento, y las palabras falladas salen primero.
- Tiene audio, exámenes, metas, modo sin cuenta y copia del avance con un código.
- Las reglas RLS están activas: cada usuario solo puede ver, crear y cambiar sus filas.

**Lo que conviene mejorar**

| Qué pasa | Por qué importa | Prioridad |
|---|---|---|
| Si se corta internet y cierras la página, el avance nuevo queda en el dispositivo. Al volver a entrar, el juego carga la copia de la nube, aunque sea más vieja. | Se puede perder avance. | 🔴 Alta |
| Una palabra queda "aprendida" para siempre con un solo acierto. Si la fallaste, sale de la lista de falladas al primer acierto. | Acertar una vez entre 4 opciones puede ser suerte. | 🔴 Alta |
| No se guarda *cuándo* viste cada palabra. | Sin fechas no hay repaso espaciado. | 🔴 Alta |
| Casi todo es elegir entre opciones. Solo escribes palabras en la prueba final. | Recordar sin pistas exige más. | 🟡 Media |
| Hay 10, 8 y 7 frases por nivel. | Se repiten muy pronto. | 🟡 Media |
| No se puede cambiar el apodo con cuenta. | Es fácil: las reglas actuales ya lo permiten. | 🟢 Fácil |
| No se puede recuperar la contraseña. | Quien la olvida pierde el acceso. | 🟡 Necesita a 👨 |
| Con dos dispositivos gana el último que guardó. | El otro avance se borra. | 🟡 Media |

## 3. Mejoras para el inglés, según la ciencia

1. **Repaso espaciado: volver a ver algo días después.** Una revisión de 48 experimentos encontró un efecto de mediano a grande al aprender otro idioma. Separar más los repasos ayudó más a largo plazo. Que los intervalos fueran iguales o crecientes dio lo mismo ([Kim y Webb, 2022](https://eld.bl.uk/catalog/100152978253_0x000001)).
2. **Recuperación activa: sacar la respuesta de tu memoria.** Al comparar diez técnicas de estudio, solo dos recibieron la nota más alta: hacerse pruebas y repartir el estudio en el tiempo. Subrayar y releer quedaron abajo ([Dunlosky y otros, 2013](https://www.pubmed.gov/26173288/)).
3. **Mezclar temas.** La misma revisión le da utilidad moderada. Sirve para mezclar palabras, frases y gramática.

### Cómo funcionaría: el juego de las 5 cajas

Cada palabra vive en una caja. Si aciertas, sube; si fallas, vuelve a la caja 1.

| Caja | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Vuelve a salir en | 1 día | 3 días | 7 días | 14 días | 30 días |

Estos números son una propuesta para empezar, no una regla científica. Por cada palabra se guarda algo así:

```js
save.words["dog"] = { caja: 2, toca: "2027-01-15" };
```

Tres cuidados:

- **La fecha:** `toISOString()` usa la hora universal, que va 4 horas adelante de Bolivia. A las 8 de la noche ya marca "mañana". Usa la fecha local: `new Date().toLocaleDateString("en-CA")` da `2027-01-15`.
- **Las palabras ya aprendidas:** repártelas en varios días, para que no toquen todas juntas.
- **El tamaño:** la tabla acepta menos de 200.000 bytes de progreso por fila. Guarda datos cortos.

### Otras mejoras, en orden

- Botón **"Repaso de hoy"** arriba del menú, con un máximo de 20 palabras.
- **Escribir** la palabra en los juegos normales, no solo en la prueba final.
- **Dictado:** escuchar y escribir. El audio ya existe.
- Contar una palabra como aprendida solo desde la caja 3.
- Más frases, usando palabras que ya conoces. Pide a un adulto que sepa inglés que las revise.

## 4. La página principal

### Dos tipos de sitio en GitHub Pages

- **Sitio de usuario:** hay uno por cuenta. Su repositorio debe llamarse `<usuario>.github.io` y se abre en `https://<usuario>.github.io/`.
- **Sitio de proyecto:** puede haber uno por repositorio y se abre en `https://<usuario>.github.io/<repositorio>/`. El curso de inglés es de este tipo.

Fuente: [GitHub: qué es GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages).

**Recomendación:** la página principal va en el sitio de usuario. El curso de inglés conserva su dirección.

```text
https://<usuario>.github.io/                    ← página principal
https://<usuario>.github.io/curso_de_ingles/    ← ya existe
https://<usuario>.github.io/curso_de_caligrafia/
https://<usuario>.github.io/curso_de_matematicas/
https://<usuario>.github.io/curso_de_lenguaje/
```

La primera versión solo necesita título, cuatro tarjetas (las de cursos sin terminar dicen "Próximamente") y enlaces. Después puede mostrar el progreso de cada curso.

### Entrar una sola vez para todos los cursos

Dos páginas tienen el mismo origen si coinciden protocolo, dominio y puerto; la carpeta no cuenta ([MDN](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy?lang=en)). `localStorage` se separa por origen ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage?tp=1)). Por eso todos los cursos de esa cuenta comparten la misma cajita.

La copia de `supabase.js` del curso guarda la sesión ahí, con un nombre que depende del proyecto de Supabase. Entonces, si todos los cursos usan **el mismo origen y el mismo proyecto de Supabase**, entras una vez y sirve para todos. Salir en uno también cierra los demás.

⚠️ Compartir también tiene un riesgo: cualquier página publicada en esa cuenta puede leer esa cajita. No publiques ahí código que no entiendas o que sea de otra persona. Y usa nombres distintos para lo que guarda cada curso, como `mate:progreso`.

### Cambiar la tabla de progreso

Hoy `progress` permite **una sola fila por usuario**. Si Matemáticas guardara ahí, pisaría el avance de Inglés. La solución es una fila por usuario **y por curso**:

| user_id | course | data |
|---|---|---|
| usuario A | ingles | su avance de inglés |
| usuario A | matematicas | su avance de matemáticas |

Propuesta de cambio (👨 revisarlo juntos antes de ejecutarlo):

```sql
begin;
alter table public.progress
  add column course text not null default 'ingles'
  check (course in ('ingles','matematicas','lenguaje','caligrafia'));
alter table public.progress drop constraint progress_pkey;
alter table public.progress add primary key (user_id, course);
commit;
```

`profiles` no cambia: hay un solo apodo para todos los cursos. Las reglas RLS de `progress` tampoco, porque ya revisan `user_id`.

**El orden importa:**

1. 👨 Guardar una copia de las tablas. El plan gratuito no incluye copias automáticas.
2. Ejecutar el cambio. El juego actual sigue funcionando, porque las filas quedan como `ingles`.
3. Actualizar el curso de inglés para que lea con `.eq("course","ingles")` y guarde con `course:"ingles"` y `onConflict:"user_id,course"`.
4. Probarlo con una cuenta de prueba.
5. Solo entonces, dejar que otro curso guarde datos. Antes no: el código actual espera una sola fila y fallaría al encontrar dos.

Si más adelante creas una **tabla nueva**, actívale RLS y dale permiso con `grant`. Desde el 30 de octubre de 2026 las tablas nuevas ya no se abren solas a las aplicaciones ([aviso de Supabase](https://supabase.com/changelog/45329-breaking-change-tables-not-exposed-to-data-and-graphql-api-automatically.md)).

### Dos dispositivos sin borrarse

Agrega a cada fila un número de versión. Al guardar, el curso dice: "cambia esto solo si sigue en la versión 7". Si otro dispositivo ya guardó la 8, vuelve a leer, **junta** los dos avances y guarda otra vez. Para juntar: la caja más reciente de cada palabra, el récord más alto y todos los exámenes aprobados.

## 5. ¿Un repositorio o varios?

| | Uno por curso | Uno solo con carpetas |
|---|---|---|
| Orden | Cada curso tiene su historia y su espacio | Todo junto |
| Si algo se rompe | Suele afectar a un curso | Puede afectar a todos |
| Código común | Hay que organizarlo | Muy fácil |
| Dirección del inglés | No cambia | Habría que moverla o redirigirla |

**Recomendación: uno por curso**, como pediste. Mantiene la dirección actual y permite avanzar curso por curso. Si algún día mantenerlos separados cansa, se pueden juntar.

**Para no copiar el mismo código cuatro veces**, el repositorio principal guarda lo común:

```text
<usuario>.github.io/
├── index.html
└── comun/v1/
    ├── estilos.css
    ├── supabase.js
    └── cuenta.js      ← entrar, salir, cargar y guardar
```

Cada curso lo usa así: `<script src="/comun/v1/cuenta.js"></script>`.

- Un cambio que pueda romper algo va en una carpeta nueva, `v2`. Así los cursos se cambian de uno en uno.
- Esas direcciones no funcionan al abrir el archivo con doble clic. Para probar hace falta un servidor local, un programa que imita a una página web en tu computadora.
- Empieza sin `comun`. Créala cuando el segundo curso necesite cuentas.

## 6. Los cursos nuevos

### Sobre el currículo de Bolivia

Los temas cubren 6.º de primaria y 1.º de secundaria. Los temas de abajo se apoyan en dos textos del Ministerio de Educación: [6.º de primaria, 2025](https://lapaz.bo/wp-content/uploads/2026/01/6to-ano-de-escolaridad-2025.pdf) y [1.º de secundaria, 2022, segundo y tercer trimestre](https://edumedia-depot.gei.de/bitstreams/406b8d16-3338-43b6-ad42-80124a3aa53d/download). Están copiados en otros sitios; no los comprobé en la web del Ministerio.

⚠️ El Ministerio anunció [un currículo nuevo desde 2027](https://eldeber.com.bo/pais/ministra-educacion-este-2026-tenemos-ordenar-sistema-2027-empezar-nueva-curricula_1768947537). No encontré el documento final. Compara los temas con lo que pida tu colegio.

### ✍️ Caligrafía: `curso_de_caligrafia`

El 6.º de primaria no la muestra como tema en su índice, así que los niveles son una propuesta propia. En una revisión de estudios escolares, enseñar a escribir a mano mejoró la claridad y la rapidez; practicar solo movimientos no bastó ([resumen de Santangelo y Graham](https://www.readingrockets.org/research-by-topic/comprehensive-meta-analysis-handwriting-instruction)). Por eso conviene pasar pronto a palabras y frases.

- **Nivel 1:** letras sueltas por familias (a, c, d, g, o...), con ñ y tildes.
- **Nivel 2:** unir letras y escribir palabras.
- **Nivel 3:** frases, números y signos.
- **Nivel 4:** textos cortos, primero claros y luego más rápidos.

**Primera versión:** eliges una letra o escribes un texto, eliges el tamaño y presionas "Imprimir". Sin cuentas ni progreso.

**La letra:** usa la familia **Playwrite**, hecha para aprender a escribir.

- Tiene una versión "Guides" con las líneas ya dibujadas; el guion bajo `_` imprime solo las líneas.
- Hay modelos de [España](https://fontsource.org/fonts/playwrite-es-guides/about) y [Perú](https://fontsource.org/fonts/playwrite-pe-guides/about), entre otros. No encontré uno de Bolivia: imprime dos o tres y elige el más parecido a tu cuaderno.
- Su licencia es SIL Open Font 1.1, que permite usarla y publicarla gratis. Guarda el archivo de la letra y el de su licencia dentro del repositorio.

**Cada hoja lleva:** un modelo oscuro, una línea en gris claro para repasar y varias líneas vacías.

### 🔢 Matemáticas: `curso_de_matematicas`

- **Nivel 1, repaso:** las cuatro operaciones, fracciones y decimales. Es una base que propongo yo.
- **Nivel 2, 6.º de primaria:** números enteros, operaciones combinadas, proporciones, regla de tres, porcentajes, ángulos, áreas y volumen.
- **Nivel 3, 1.º de secundaria:** regla de tres compuesta, plano cartesiano, teorema de Pitágoras, polígonos y círculo.

**Primera versión:** suma y resta de números enteros. 10 ejercicios en pantalla, con explicación al fallar, y una hoja de 20 para imprimir.

**Mezcla los temas.** En un estudio con 63 estudiantes de séptimo grado, quienes practicaron mezclado sacaron 65 en promedio, contra 29 del otro grupo, en problemas de pendiente evaluados 30 días después ([What Works Clearinghouse](https://ies.ed.gov/ncee/wwc/Study/89950)).

**Las hojas:** el programa inventa los números y calcula las respuestas, que van en una página aparte. Muestra un "número de hoja" para volver a imprimir la misma.

### 📖 Lenguaje: `curso_de_lenguaje`

- **Nivel 1:** tildes, uso de b/v, c/s/z y h, puntos y comas. Es una base que propongo yo.
- **Nivel 2, 6.º de primaria:** comprensión de lectura, modos del verbo, paréntesis, onomatopeyas, autobiografía y planificar un texto.
- **Nivel 3, 1.º de secundaria:** tipos de descripción, metáfora y símil, lectura literal, inferencial y crítica, y clases de palabras.

**Primera versión:** un juego de tildes con 40 palabras, usando las mismas 5 cajas del inglés, y una hoja con una lectura corta y 5 preguntas.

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

## 7. 👨 Cuentas, edad y privacidad

Esto no es asesoría legal.

### Edades mínimas

| Servicio | Qué dice | Qué hacer |
|---|---|---|
| GitHub | [No permite usuarios menores de 13 años](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service), y una cuenta no se comparte entre personas. | 👨 Un adulto que cumpla la edad es el dueño y publica. |
| Supabase | Su [política de privacidad](https://supabase.com/privacy) dice que sus servicios no son para menores de 13. | 👨 La cuenta de administración es del papá. |
| Claude, si lo usan | [Pide 18 años](https://support.claude.com/en/articles/13117299-minimum-age-requirement-access-restriction). | 👨 El papá maneja la cuenta. |

Además, los [términos de Supabase](https://supabase.com/terms) describen un uso profesional, no de consumidor, y piden tener los permisos necesarios sobre los datos guardados. 👨 Hay que leerlos y decidir si este proyecto encaja.

### Datos de otros niños

- **Bolivia:** según la [prensa de septiembre de 2026](https://www.opinion.com.bo/tendencias/quien-queda-tus-datos-bolivia-todavia-tiene-ley-que-obligue-responder/20260916111314996213.html), no había una ley general de datos personales. El [Código Niña, Niño y Adolescente](https://www.lexivox.org/norms/BO-L-N548.xhtml) sí protege la privacidad y la imagen de los menores (artículos 143 y 144).
- **Estados Unidos:** la norma COPPA protege a menores de 13 años y habla de sitios [con fines comerciales](https://www.law.cornell.edu/cfr/text/16/312.2). Un proyecto familiar gratis y sin anuncios podría quedar fuera, pero no lo pude confirmar. Si hubiera anuncios, ventas o usuarios de otros países, conviene consultar a un especialista.

### Recomendación: el camino más seguro

1. Solo la familia usa cuentas, con correos de adultos. Los demás juegan **sin cuenta**, así su progreso no sale de su dispositivo.
2. 👨 Cuando la familia tenga sus cuentas, desactivar el registro de usuarios nuevos en Supabase. El juego ya tiene un mensaje para ese caso.
3. Pedir lo mínimo: nada de nombre completo, colegio, fecha de nacimiento, foto o ubicación. El apodo no debe ser el nombre real.
4. Publicar una página corta de privacidad: qué se guarda, para qué, dónde y cómo pedir que se borre.
5. 👨 Para borrar a alguien, se elimina su cuenta en Supabase. Su perfil y su progreso se borran junto con ella.
6. Nunca poner en el código la clave secreta de Supabase (`secret` o `service_role`). La "publicable" que ya está sí puede verse.

GitHub también dice que Pages [no debe usarse para enviar contraseñas](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits). En este juego la contraseña va del navegador a Supabase y no pasa por GitHub, pero la página que la pide sí está en Pages. 👨 No encontré una aclaración oficial para este caso; es otra razón para tener pocas cuentas.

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

## 9. Las fases

Tamaño: **P** = pequeño, **M** = mediano, **G** = grande.

| # | Fase | Qué se logra | Qué aprendes | Tamaño | Está terminada cuando... |
|---|---|---|---|---|---|
| 0 | 👨 Cuentas y reglas | Saber quién es dueño de qué y quién puede registrarse | Privacidad | P | Las decisiones de la sección 10 están tomadas |
| 1 | No perder avance | Al entrar se comparan la copia del dispositivo y la de la nube | Fechas, comparar datos | P | Juegas sin internet, cierras, vuelves con internet y tus puntos siguen ahí |
| 2 | Cambiar el apodo | Botón para cambiarlo con cuenta | Actualizar una fila | P | Lo cambias, sales, entras y aparece el nuevo |
| 3 | Las 5 cajas | "Repaso de hoy" en inglés | Objetos y fechas | M | Una palabra acertada vuelve el día correcto y una fallada vuelve mañana |
| 4 | Página principal | Un lugar con todos los cursos. 👨 Crea el repositorio | HTML, CSS, enlaces | P | Se abre en el celular y lleva al inglés |
| 5 | Caligrafía v1 | Hojas para imprimir. 👨 Crea el repositorio | CSS de impresión, tipografías | M | Una hoja impresa mide lo correcto y muestra bien ñ y tildes |
| 6 | Tabla por curso | Cada curso guarda en su fila. 👨 Copia y cambio en Supabase | SQL, claves, pruebas | M | Inglés conserva su avance y una cuenta de prueba tiene dos cursos sin mezclarse |
| 7 | Código común | Entrar una vez para todos | Reutilizar código | M | Entras en la página principal y el inglés ya te reconoce |
| 8 | Matemáticas v1 | Enteros en pantalla y en papel. 👨 Crea el repositorio | Números al azar, funciones | M | 20 ejercicios impresos tienen todas sus respuestas correctas |
| 9 | Lenguaje v1 | Juego de tildes y una lectura. 👨 Crea el repositorio | Organizar contenido | M | Un adulto revisó las 40 palabras y la hoja |
| 10 | Escribir y dictado | Inglés con menos pistas | Comparar textos | M | Se puede escribir y acepta mayúsculas o espacios de más |
| 11 | Dos dispositivos | Los avances se juntan | Conflictos y versiones | G | Juegas en dos dispositivos a la vez y no se pierde nada |
| 12 | Recuperar contraseña | Enlace por correo. 👨 Configura SMTP | Correos y seguridad | M | Una cuenta de prueba cambia su contraseña desde el correo |

**Sobre la fase 12:** el correo incluido en Supabase no alcanza, así que hace falta un servicio SMTP. [Brevo, por ejemplo, pide un dominio propio](https://developers.brevo.com/docs/supabase-smtp-integration), y un dominio suele costar dinero cada año. Con pocas cuentas familiares, esta fase puede esperar.

**Para trabajar bien:** haz un cambio a la vez, pruébalo en computadora y celular, y publica solo cuando funcione. Antes de tocar datos, 👨 guarden una copia.

## 10. 👨 Decisiones para el papá

1. ¿Las cuentas de GitHub y Supabase están a nombre de un adulto?
2. ¿El uso encaja con los términos de Supabase?
3. ¿Se registran solo familiares, o también otras personas? Recomendado: solo la familia.
4. ¿Se aprueba crear cuatro repositorios públicos: el principal y tres cursos?
5. ¿Cuándo se hace la copia y el cambio de la tabla?
6. ¿Vale la pena pagar un dominio para recuperar contraseñas? Recomendado: todavía no.
7. ¿En qué curso escolar está el estudiante y qué temas pide su colegio?

## 11. Lo que no se pudo verificar

- El currículo boliviano definitivo para 2027 y si los textos usados siguen vigentes. Tampoco vimos el primer trimestre de Matemáticas de 1.º de secundaria.
- Un modelo oficial de letra para Bolivia.
- Si COPPA se aplica a un proyecto familiar como este: no se pudo abrir la guía oficial de preguntas frecuentes.
- La respuesta de GitHub y Supabase sobre un caso exacto como este, y la fecha de la última versión de los términos de Supabase.
- Hasta cuándo se puede recuperar un proyecto pausado. La página de Supabase dice 1 año, pero una parte de ella menciona 90 días.
- Si el nombre `<usuario>.github.io` ya está en uso en esa cuenta.
