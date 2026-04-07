# Resumen de contenidos

En esta segunda parte del temario profundizamos en los principios y valores de scrum, comprendiendo que las prácticas estándar son solo el punto de partida. El éxito de nuestro proyecto no recae en seguir mecánicamente unos procesos fijos, sino en aprovechar el conocimiento tácito del equipo y apoyarnos en la cultura de la organización.

Para que el modelo funcione de verdad, debemos interiorizar los **principios** ágiles que sostienen las prácticas: buscar siempre la entrega temprana y continua de valor al cliente, apostar por un desarrollo iterativo e incremental, aplicar la mejora continua y mantener un ritmo de trabajo sostenible. A su vez, estos principios deben basarse en **valores** empresariales sólidos como la confianza, la asertividad, la valoración del talento y un propósito común en una estructura desjerarquizada. Solo bajo este enfoque cobran sentido real roles como el del Propietario del Producto y nuestros eventos diarios.

Por último, exploramos una serie de prácticas complementarias para flexibilizar la gestión. Para el control del avance del proyecto, aprendimos a utilizar gráficos *burn down* (para visualizar el esfuerzo pendiente día a día) y tableros Kanban (para gestionar el flujo de forma visual). En cuanto a las estimaciones, vimos el uso de unidades relativas mediante el póquer de planificación o la estimación en la pared, e incluso la alternativa #NoEstimates. Finalmente, repasamos métodos enfocados en la calidad y la mejora, destacando el diagrama de espina de pez para nuestras retrospectivas, las técnicas a prueba de fallos (poka-yoke) y el trabajo en pareja.


# Glosario de términos

* **Andon:** Sistemas de control visual en el entorno de trabajo, habitualmente con luces de colores, que alertan inmediatamente de fallos en el proceso.
* **Diagrama de espina de pez:** Gráfico de causa-efecto que utilizamos en las retrospectivas para analizar visualmente la raíz de un problema.
* **Estimación de póquer:** Dinámica de planificación donde el equipo utiliza cartas para estimar el esfuerzo de las tareas, evitando discusiones largas y logrando consenso.
* **Gráfico de avance (Burn down chart):** Gráfico actualizado diariamente por los desarrolladores que muestra el esfuerzo o puntos pendientes de terminar frente a los días que restan de sprint.
* **Gráfico de producto (Burn up chart):** Herramienta del propietario del producto que proyecta el esfuerzo total estimado para las historias del proyecto a lo largo de los sprints futuros.
* **Kanban:** Tablero visual que gestiona un flujo de trabajo continuo, dividiendo las tareas en estados (ej. pendiente, en curso, terminado) sin usar sprints fijo.
* **NoEstimates:** Decisión de algunos equipos maduros de dejar de hacer estimaciones de puntos para evitar que el trabajo se expanda innecesariamente y mantener un flujo continuo.
* **Poka-yoke:** Técnica a prueba de fallos que diseña un proceso para hacer físicamente imposible cometer un error humano, o para que este resalte al instante.
* **Trabajo en pareja (Pair programming):** Práctica donde dos desarrolladores hacen juntos la misma tarea a la vez, alternando los roles de ejecución y supervisión.
* **WIP (Work In Process):** Límite que indica el número máximo de unidades de trabajo que el equipo tiene permitido tener activas a la vez en una misma columna de un tablero Kanban.


# Diagrama conceptual

<img width="590" height="343" alt="DIAGRAMA CONCEPTUAL" src="https://github.com/user-attachments/assets/37e05fcd-2257-4825-978e-7a1f9808e579" />

<img width="2816" height="1536" alt="DIAGRAMA CONCEPTUAL II" src="https://github.com/user-attachments/assets/2841b5d9-241f-4817-afc0-840a3ab0a18a" />




# Preguntas de comprensión

**1. ¿Por qué se dice que el marco de Scrum no funciona si solo seguimos los procesos como un robot?**

Porque Scrum no es un manual de procesos garantizados, sino que se asienta sobre el talento, la inteligencia colectiva y los valores de las personas. Si aplicamos las mecánicas de scrum en un equipo desmotivado o en una cultura empresarial jerárquica, los resultados seguirán siendo mediocres.

**2. ¿Qué diferencia principal existe entre medir con un gráfico "Burn down" frente a un gráfico "Burn up"?**

El gráfico "Burn down" lo utilizamos los desarrolladores para ver cuánto esfuerzo o trabajo queda pendiente por terminar dentro de un sprint específico. En cambio, el "Burn up" lo utiliza el Propietario del Producto para ver la evolución general de las historias de todo el proyecto a través de múltiples sprints.

**3. ¿Cuál es el propósito de limitar el "WIP" en nuestro tablero Kanban?**

El WIP sirve para limitar cuántas tareas podemos estar haciendo al mismo tiempo en una fase concreta (por ejemplo, máximo 3 historias "En curso"). Esto nos permite identificar rápidamente si se están creando cuellos de botella y nos fuerza a terminar lo que empezamos antes de coger tareas nuevas.

**4. ¿Por qué usamos la serie de Fibonacci para estimar con cartas en lugar de usar números normales del 1 al 10?**

Porque a medida que una tarea es más compleja, nuestro margen de error al estimarla crece. Al tener que saltar entre números que cada vez se separan más (como de 8 a 13 o 21), nos obligamos a debatir si la tarea es realmente inmensa o si debemos ser más conservadores en nuestra puntuación.


# Enlaces de interés

He seleccionado algunos enlaces porque cubren las herramientas de gestión visual y estimación que hemos visto en este capítulo, permitiendo ampliar la visión teórica con ejemplos prácticos de la comunidad Scrum Manager. 

**Agilevel**: Es el sitio recomendado para profundizar en la cultura, los principios y los valores ágiles más allá del marco estándar.

https://agilevel.com/

**Blog de Scrum Manager. Estimaciones ágiles y #NoEstimates**: Un artículo fundamental de Juan Palacio para entender las críticas a las métricas tradicionales y el movimiento #NoEstimates.

https://www.scrummanager.com/blog/2019/12/estimaciones-agiles-metricas-de-productividad-noestimates-y-otros-animales/
