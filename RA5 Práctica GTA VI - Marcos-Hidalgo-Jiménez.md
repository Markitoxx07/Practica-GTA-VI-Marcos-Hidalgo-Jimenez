**Marcos Hidalgo Jiménez**
# **GTA VI**

# **1.Enlace de GitHub**
https://github.com/Markitoxx07/Practica-GTA-VI-Marcos-Hidalgo-Jimenez

# **2.Resumen de la práctica**
La práctica consiste en el desarrollo de una aplicación web ambientada en GTA VI llamada "Los Santos Online". Se trata de una interfaz desde la cual el jugador puede gestionar y asignar misiones dentro del juego.

El usuario rellena un formulario eligiendo su nombre, el protagonista (Michael, Franklin, Trevor o Lucia) y la dificultad de la misión (Fácil, Media o Difícil). Al enviarlo, la aplicación procesa los datos y te lleva a una pantalla de resultados donde muestra en tarjetas las misiones que coinciden con esa dificultad, incluyendo su descripción, el nivel de peligro (con estrellas) y la recompensa.

Para terminar, la web hace un resumen económico calculando el total de dinero (en GTA$) que vas a ganar y destacando cuál es la "misión más lucrativa" de todas.

# **3. Elementos no hechos**
Ninguno, he realizado todo lo que se pedía.

# **4. Problemas encontrados y solución**
El único problema que he tenido a sido en el docker compose up. El problema fue que tenía otros contenedores de prácticas anteriores abiertos ya que nos los cerré. Lo que hice fue detenerlos, eliminarlos y ya después ejecuté docker compose up y ya si me iba.

# **5. Mejoras realizadas**

**1. Función para generar estrellas:** He creado la función generarEstrellas($dificultad) en funciones.php. Recibe la dificultad de la misión y devuelve una cadena con los emojis de estrellas correspondientes. En resultados.php la llamo dentro del bucle para que cada misión muestre sus estrellas de forma dinámica.

**2. Nuevo personaje (Lucia):** He añadido a Lucia ('lucia' => 'Lucia (GTA VI)') al array asociativo $personajes en datos.php.

**3. Función para la misión más cara:** He desarrollado la función obtenerMisionMasCara($misiones) que recorre el array comparando las recompensas y devuelve la que tiene el valor más alto. En resultados.php, llamo a esta función y muestro el resultado al final en una tarjeta especial con borde dorado.

**4. Campo de comentario:** He añadido una etiqueta textarea en el formulario (index.php). En procesar.php lo recojo por POST y lo envío por la URL. En resultados.php lo recojo usando $_GET y lo escapo con htmlspecialchars().

**5. Ordenar misiones por recompensa:** En resultados.php, justo antes de mostrar las tarjetas, he utilizado la función usort(). Le paso el array de misiones filtradas y una función que compara las recompensas ($b['recompensa'] - $a['recompensa']) para que se ordenen de mayor a menor.

# **6. Elementos destacables del desarrollo**

**1.** Entorno aislado con Docker y configuración de Xdebug en Visual Studio Code, lo que facilita muchísimo la depuración paso a paso del código.

**2.** Organización del código en diferentes archivos mediante includes (header, footer, config, datos) para evitar la repetición y mantener todo más limpio.

**3.** Uso de htmlspecialchars() al mostrar los datos del formulario, lo que protege la aplicación contra inyecciones de código (XSS).

**4.** Separación del flujo de trabajo en tres pasos clave: formulario en index.php, validación y redirección en procesar.php, y presentación de resultados en resultados.php.

**5.** Uso de arrays asociativos y funciones propias para gestionar las misiones, permitiendo filtrar, calcular totales y ordenar los datos sin ensuciar el HTML.

# **7. Conclusiones personales**

Esta práctica me ha servido para entender la importancia de organizar bien el código en PHP. Separar todo en archivos (config, datos, funciones, header) hace que sea mucho más fácil de leer y mantener.

Luego, al trabajar con formularios me he dado cuenta de lo importante que es validar y escapar los datos para evitar problemas de seguridad. En general, manejar arrays y funciones para la lógica de las misiones me ha dado una idea mucho más clara de cómo funcionan las aplicaciones web por dentro.

Por último, la práctica al estar basada en GTA VI se ha hecho un poco más entretenida y amena.