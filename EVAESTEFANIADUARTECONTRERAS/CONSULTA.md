# Cuestionario: Frameworks de CSS y Metodología BEM

*A continuación, responde cada una de las siguientes preguntas. Recuerda hacer un commit por cada pregunta principal que completes.*

### Pregunta 1: Fundamentos de los Frameworks de CSS

* **1.1.** ¿Qué es un **Framework de CSS**? Explícalo con una analogía del mundo real que no sea de programación (por ejemplo, un kit de bloques de construcción, una plantilla para dibujar, etc.) para facilitar su comprensión.
* **1.2.** ¿Qué problemas principales vienen a solucionar los frameworks de CSS en el desarrollo web? Menciona y explica al menos dos ventajas clave de utilizarlos.

**[ESPACIO PARA TU RESPUESTA 1]**

**1.1.** Un Framework de CSS es como una caja de herramientas ya preparada para construir una casa. En lugar de fabricar cada herramienta desde cero, ya tienes martillos, destornilladores y llaves listas para usar. De la misma forma, un framework te da estilos y diseños ya hechos que puedes usar directamente en tu página web.

**1.2.** Los frameworks de CSS solucionan principalmente:

- **Ahorro de tiempo:** No necesitas escribir todo el código CSS desde cero. Ya tienes botones, menús y diseños listos para usar, lo que hace que tu página web se construya más rápido.

- **Diseño consistente:** Todos los elementos se ven organizados y profesionales automáticamente. El framework asegura que los colores, tamaños y espacios se vean bien juntos, sin que tengas que preocuparte por cada detalle.

---

### Pregunta 2: Bootstrap CSS - El Ecosistema Basado en Componentes

* **2.1.** Describe la filosofía principal de **Bootstrap**, centrada en **componentes pre-diseñados** (component-based).
* **2.2.** Investiga en la documentación de Bootstrap y crea una lista con **10 clases** fundamentales. Incluye el nombre de la clase y una breve definición de lo que hace. (Ej: `.container` - Centra y ajusta el ancho del contenido). Procura que la lista incluya clases de layout (grid), componentes y utilidades.
* **2.3.** Basado en tu investigación, menciona dos **ventajas** y dos **desventajas** claras de usar Bootstrap en un proyecto.

**[ESPACIO PARA TU RESPUESTA 2]**

**2.1.** Bootstrap se basa en ofrecer componentes pre-diseñados que funcionan como piezas listas para armar. Su filosofía es darte elementos completos como botones, tarjetas, menús de navegación y formularios que ya están diseñados y funcionando. Solo necesitas agregar las clases correspondientes a tu HTML y el componente aparece con todo su estilo y funcionalidad incluida.

**2.2.** 10 clases fundamentales de Bootstrap:

1. `.container` - Centra y ajusta el ancho del contenido con márgenes automáticos
2. `.row` - Crea una fila para organizar columnas en el sistema de grid
3. `.col` - Define una columna que se ajusta automáticamente dentro de una fila
4. `.btn` - Convierte un elemento en un botón con el estilo base de Bootstrap
5. `.btn-primary` - Aplica el color primario (azul) a un botón
6. `.navbar` - Crea una barra de navegación responsive
7. `.card` - Genera un contenedor con bordes y espaciado para mostrar contenido
8. `.d-flex` - Aplica display flex para organizar elementos horizontalmente
9. `.text-center` - Centra el texto horizontalmente
10. `.mt-3` - Agrega un margen superior de tamaño medio

**2.3.** Ventajas y desventajas de Bootstrap:

**Ventajas:**
- Es muy rápido para crear páginas web que se vean profesionales sin mucho esfuerzo
- Funciona bien en diferentes tamaños de pantalla (celulares, tablets, computadoras) sin configuración extra

**Desventajas:**
- Muchas páginas web se ven similares porque usan los mismos componentes de Bootstrap
- Los archivos pueden ser pesados porque incluyen muchos estilos que quizás no necesitas usar

---

### Pregunta 3: Tailwind CSS - El Enfoque "Utility-First"

* **3.1.** Describe la filosofía **"Utility-First"** (clases de utilidad) de **Tailwind CSS** y en qué se diferencia fundamentalmente del enfoque de Bootstrap.
* **3.2.** Investiga en la documentación de Tailwind y crea una lista con **10 clases** de utilidad. Incluye el nombre de la clase y el estilo CSS que aplica. (Ej: `.text-center` - Aplica `text-align: center;`). Procura que la lista incluya clases para manejo de colores, espaciado, tipografía y flexbox.
* **3.3.** Basado en tu investigación, menciona dos **ventajas** y dos **desventajas** claras de usar Tailwind CSS en un proyecto.

**[ESPACIO PARA TU RESPUESTA 3]**

**3.1.** Tailwind CSS usa un enfoque "Utility-First" que significa que trabaja con clases pequeñas y específicas, cada una hace una sola cosa. En lugar de tener un componente completo como Bootstrap, tú combinas varias clases pequeñas para crear tu propio diseño. La diferencia principal con Bootstrap es que Bootstrap te da componentes completos ya armados, mientras que Tailwind te da las piezas pequeñas para que tú armes lo que quieras.

**3.2.** 10 clases de utilidad de Tailwind:

1. `.text-center` - Aplica `text-align: center;`
2. `.bg-blue-500` - Aplica `background-color: #3b82f6;` (azul medio)
3. `.text-white` - Aplica `color: #ffffff;`
4. `.p-4` - Aplica `padding: 1rem;` (espaciado interno en todos los lados)
5. `.mt-8` - Aplica `margin-top: 2rem;` (margen superior)
6. `.flex` - Aplica `display: flex;`
7. `.justify-between` - Aplica `justify-content: space-between;`
8. `.text-xl` - Aplica `font-size: 1.25rem;` (texto extra grande)
9. `.rounded-lg` - Aplica `border-radius: 0.5rem;` (bordes redondeados grandes)
10. `.shadow-md` - Aplica una sombra mediana al elemento

**3.3.** Ventajas y desventajas de Tailwind CSS:

**Ventajas:**
- Tienes control total sobre el diseño y puedes crear algo único sin limitarte a componentes predefinidos
- El archivo final es más ligero porque solo incluye las clases que realmente usaste en tu proyecto

**Desventajas:**
- El HTML se llena de muchas clases y puede verse desordenado o difícil de leer
- Al principio toma más tiempo porque necesitas aprender y escribir más clases para lograr lo que Bootstrap hace con una sola

---

### Pregunta 4: BEM - Organizando CSS Puro

* **4.1.** ¿Qué es la metodología **BEM** (Block, Element, Modifier)? Explica con tus propias palabras qué representa cada una de sus partes (Bloque, Elemento y Modificador).
* **4.2.** ¿Qué problema clave viene a solucionar BEM en el desarrollo con CSS puro? ¿Cómo ayuda a prevenir colisiones de estilos y a hacer el código más mantenible?
* **4.3.** Muestra un ejemplo de código HTML y CSS para un componente de "tarjeta de producto" (`product-card`) utilizando la sintaxis BEM. El bloque debe tener elementos como un título, una imagen y un botón, y el botón debe tener un modificador para un estado primario (ej. `product-card__button--primary`).

**[ESPACIO PARA TU RESPUESTA 4]**

**4.1.** BEM es una forma de nombrar las clases en CSS para mantener todo organizado. Cada parte tiene un significado:

- **Bloque:** Es el componente principal, la pieza independiente. Por ejemplo, un menú, una tarjeta o un botón.
- **Elemento:** Es una parte que vive dentro del bloque y depende de él. Por ejemplo, el título dentro de una tarjeta o un ícono dentro de un botón.
- **Modificador:** Es una variación del bloque o elemento que cambia su apariencia o comportamiento. Por ejemplo, un botón grande, un botón deshabilitado o una tarjeta destacada.

**4.2.** BEM soluciona el problema de que los estilos se mezclen o sobrescriban entre sí sin querer. Al usar nombres específicos y claros, cada componente tiene sus propias clases únicas, entonces no hay confusión sobre qué estilo se aplica a qué elemento. Esto hace que el código sea más fácil de entender y modificar porque sabes exactamente dónde está cada cosa.

**4.3.** Ejemplo de tarjeta de producto con BEM:

HTML:
```html
<div class="product-card">
  <img src="producto.jpg" alt="Producto" class="product-card__image">
  <h3 class="product-card__title">Nombre del Producto</h3>
  <button class="product-card__button product-card__button--primary">Comprar</button>
</div>
```

CSS:
```css
.product-card {
  border: 1px solid #ddd;
  padding: 20px;
  border-radius: 8px;
}

.product-card__image {
  width: 100%;
  height: auto;
}

.product-card__title {
  font-size: 18px;
  margin: 10px 0;
}

.product-card__button {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.product-card__button--primary {
  background-color: #007bff;
  color: white;
}
```

---

### Pregunta 5: Frameworks y CSS Puro - Conflictos y Convivencia

* **5.1.** ¿Es posible usar hojas de estilos personalizadas (CSS puro) junto a un framework? Explica las implicaciones y el orden en que deberían cargarse los archivos CSS en el HTML.
* **5.2.** Investiga sobre la **especificidad de CSS**. ¿Qué es y cómo puede generar conflictos al intentar sobreescribir un estilo de un framework? ¿Qué regla de estilo es más específica: la de una clase del framework (ej. `.btn-primary`) o una regla que tú escribas en tu CSS (ej. `#mi-boton-especial`)?
* **5.3.** ¿Es técnicamente posible y/o recomendable usar Bootstrap, Tailwind CSS y una hoja de estilos propia en un mismo proyecto? Argumenta sobre los posibles conflictos (ej. reseteo de estilos, colisión de nombres de clases) y problemas de rendimiento que esto podría causar.

**[ESPACIO PARA TU RESPUESTA 5]**

**5.1.** Sí es posible usar CSS puro junto a un framework. Lo importante es el orden: primero se carga el framework y después tu hoja de estilos personalizada. Así tu CSS puede sobrescribir los estilos del framework si es necesario. Por ejemplo:

```html
<link rel="stylesheet" href="bootstrap.css">
<link rel="stylesheet" href="mi-estilo.css">
```

**5.2.** La especificidad de CSS es como un sistema de puntos que decide qué estilo se aplica cuando hay conflicto. Los IDs tienen más peso que las clases, y las clases tienen más peso que las etiquetas simples. Por ejemplo, `#mi-boton-especial` (un ID) es más específico que `.btn-primary` (una clase), entonces el ID gana y su estilo se aplica primero. Esto puede causar conflictos porque si usas un ID en tu CSS, será difícil que el framework lo sobrescriba.

**5.3.** Técnicamente es posible usar Bootstrap, Tailwind y CSS propio juntos, pero NO es recomendable. Los problemas son:

- Ambos frameworks pueden resetear estilos de forma diferente, creando inconsistencias
- Bootstrap y Tailwind podrían tener clases con el mismo nombre que hagan cosas diferentes
- La página se vuelve muy pesada porque estás cargando dos frameworks completos cuando solo necesitas uno
- Es difícil mantener el código porque tres sistemas diferentes pueden confundir a quien trabaje después

---

### Pregunta 6: Comparación y Veredicto Final

* **6.1.** Crea una comparativa simple que resuma las diferencias clave entre Bootstrap, Tailwind CSS y una metodología como BEM para CSS puro. Considera al menos los siguientes criterios: **Curva de Aprendizaje**, **Nivel de Personalización**, **"Limpieza" del HTML** y **Velocidad de prototipado**.
* **6.2.** ¿En qué tipo de proyecto recomendarías usar **Bootstrap**? ¿En cuál **Tailwind CSS**? ¿Y en cuál optarías por **CSS Puro + BEM**? Justifica tu respuesta basándote en las fortalezas y debilidades de cada enfoque.

**[ESPACIO PARA TU RESPUESTA 6]**

**6.1.** Comparativa entre Bootstrap, Tailwind CSS y CSS Puro + BEM:

| Criterio | Bootstrap | Tailwind CSS | CSS Puro + BEM |
|----------|-----------|--------------|----------------|
| **Curva de Aprendizaje** | Fácil - Solo necesitas conocer las clases de componentes | Media - Requiere aprender muchas clases de utilidad | Difícil - Necesitas dominar CSS completo |
| **Nivel de Personalización** | Bajo - Limitado a los componentes predefinidos | Alto - Construyes lo que quieras con las utilidades | Total - Control absoluto sobre cada detalle |
| **Limpieza del HTML** | Limpio - Pocas clases por elemento | Desordenado - Muchas clases por elemento | Muy limpio - Una o dos clases por elemento |
| **Velocidad de prototipado** | Muy rápida - Componentes listos para usar | Rápida - Una vez que conoces las clases | Lenta - Escribes todo desde cero |

**6.2.** Recomendaciones según tipo de proyecto:

**Bootstrap:** Lo usaría en proyectos que necesitan hacerse rápido y donde el diseño no tiene que ser muy único, como un panel administrativo, un sitio web corporativo simple o un prototipo. Bootstrap es perfecto cuando necesitas algo funcional y presentable sin invertir mucho tiempo en diseño.

**Tailwind CSS:** Lo recomendaría para proyectos donde el diseño personalizado es importante y tienes tiempo para trabajar en los detalles, como una landing page comercial, una aplicación web moderna o un portafolio creativo. Tailwind te da libertad creativa sin empezar desde cero.

**CSS Puro + BEM:** Lo elegiría para proyectos grandes y complejos donde el rendimiento es crítico o necesitas control total, como una aplicación empresarial, un sistema que debe ser muy ligero, o cuando trabajas en un equipo grande que necesita código muy organizado y mantenible a largo plazo.