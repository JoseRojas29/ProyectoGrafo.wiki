La arquitectura del proyecto se organiza en cuatro módulos principales, los cuales representan la división lógica entre los datos, lógica, interfaz y pruebas. Esta separación permite mantener un sistema escalable y alineado con los principios de diseño orientado a objetos.


<img width="441" height="481" alt="Diagrama de arquitectura drawio (3)" src="https://github.com/user-attachments/assets/bc1c41a0-d6b3-43c5-b4fa-8eaefe900a49" />

## Flujo de trabajo

El flujo principal de la aplicación inicia con la carga de la clase App, la cual es responsable de inicializar el entorno gráfico y ejecutar la ventana principal del sistema. Una vez abierta MainWindow, el usuario ingresa los datos correspondientes a un nuevo familiar y selecciona la relación que este tendrá con un miembro previamente registrado. Con esta información, la ventana principal crea una instancia de la clase MiembroFamilia y la envía al módulo de lógica para su procesamiento. ArbolGenealogicoService interviene y se encarga de establecer automáticamente todas las relaciones familiares correspondientes, asegurando que la información del árbol genealógico se mantenga coherente y consistente. Después de actualizar las relaciones, el servicio genera la estructura del árbol mediante la matriz relacional y ejecuta el método CalcularLayoutCompleto, responsable de asignar posiciones lógicas a cada familiar según su nivel generacional.

Una vez calculadas estas posiciones, MainWindow utiliza dicha información para redibujar visualmente el árbol sobre el lienzo, generando los nodos y trazando las líneas que representan las relaciones familiares. De esta manera, cada interacción del usuario provoca un ciclo completo de ingreso, procesamiento, validación y actualización gráfica del árbol genealógico, garantizando que la información se mantenga actualizada y correctamente representada en tiempo real.

# Descripción detallada de los Módulos

## Módulo de datos

Contiene todas las clases encargadas de representar internamente la información del árbol genealógico y del grafo geográfico. Aquí residen los modelos fundamentales del sistema, cuya función es almacenar, validar y estructurar los datos del proyecto. Entre sus componentes principales se encuentra MiembroFamilia, clase encargada de conservar la información personal del usuario y todas sus relaciones familiares. Además, este módulo incluye la clase GrafoGeografico, responsable de calcular las distancias entre los familiares a partir de sus coordenadas de residencia, permitiendo obtener datos como el más cercano, el más lejano y la distancia promedio entre todos los miembros. Dentro de este grafo se utiliza la clase AristaGeografica, la cual representa una conexión geográfica entre dos familiares y la distancia que los separa.

También forma parte del módulo la clase GridCoord, que almacena las posiciones lógicas asignadas a cada miembro durante la construcción visual del árbol genealógico. Este módulo tiene como principales responsabilidades mantener la integridad de los datos familiares, almacenar la información geográfica y servir como base para que la lógica y la interfaz construyan el árbol y la generación de estadísticas.

## Módulo de Lógica

Su función es coordinar y ejecutar todas las acciones necesarias para manipular los datos del árbol genealógico y del grafo geográfico, utilizando como base las clases del módulo de datos. Entre sus funciones principales destaca la inserción de nuevos miembros al árbol, la vinculación automática de padres, madres, hijos, pareja y hermanos, así como el mantenimiento de la consistencia entre todas las relaciones familiares.

Dentro de este módulo se encuentra ArbolGenealogicoService, la clase central encargada de ligar de manera automática todas las relaciones necesarias para que el árbol genealógico se mantenga coherente. Esta clase también se encarga de generar la matriz relacional del árbol y de ejecutar el algoritmo CalcularLayoutCompleto, responsable de asignar posiciones a cada familiar según su generación, pareja o grupo de hermanos, garantizando así una representación visual ordenada. Además, este módulo participa indirectamente en el cálculo de estadísticas y en la coordinación con el grafo geográfico, asegurando que los datos utilizados por la interfaz sean siempre válidos y estén correctamente procesados. En este módulo se concentra la lógica del sistema y las reglas que garantizan la coherencia interna del árbol familiar

## Módulo de Interfaz Gráfica

Contiene todas las ventanas y elementos visuales con los que interactúa el usuario final. Desarrollado en WPF mediante C#, este módulo permite una experiencia clara y fluida al momento de construir el árbol genealógico. Incluye la ventana principal MainWindow, donde el usuario puede ingresar nuevos miembros, seleccionar relaciones familiares y visualizar el árbol completo. Además, el módulo cuenta con la ventana MapaWindow, la cual muestra un mapa mundial en el que se posicionan las fotografías de los familiares según sus coordenadas reales, permitiendo identificar fácilmente su ubicación geográfica. También integra EstadisticasWindow, encargada de mostrar información relevante como el par de familiares más cercanos, el más lejano y la distancia media entre todos ellos, utilizando los datos generados por el grafo geográfico.

La interfaz incluye ventanas auxiliares como ErroresWindow, usada para mostrar mensajes informativos o de validación, y ConfirmacionWindow, empleada para acciones críticas que requieren aprobación del usuario. En conjunto, este módulo traduce las acciones del usuario en solicitudes hacia la lógica del sistema y presenta los resultados de forma visual.

## Módulo de Pruebas Unitarias

Se encarga de verificar el correcto funcionamiento de los elementos más importantes del sistema. Aquí se implementan pruebas destinadas a asegurar que la lógica del proyecto opere de manera estable y sin errores. Estas pruebas comprueban la creación correcta de miembros, el cálculo adecuado de edades, la inserción coherente dentro del árbol genealógico, la validación precisa de relaciones familiares, el funcionamiento apropiado del grafo y la exactitud de las distancias calculadas entre nodos. También se validan las estadísticas generadas por el sistema. La presencia de este módulo permite detectar errores antes de cualquier integración, garantizando la calidad del software y la confiabilidad de los resultados que se presentan al usuario.



