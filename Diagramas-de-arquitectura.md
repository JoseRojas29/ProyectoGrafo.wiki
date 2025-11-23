La arquitectura del proyecto se organiza en cuatro módulos principales, los cuales representan la división lógica entre los datos, lógica, interfaz y pruebas. Esta separación permite mantener un sistema escalable y alineado con los principios de diseño orientado a objetos.

<img width="669" height="246" alt="Diagrama de arquitectura drawio (2)" src="https://github.com/user-attachments/assets/0a613a97-85d6-4ba1-b26c-018d6dca002b" />

# Descripción Detallada de los Módulos

## Módulo de Datos

El Módulo de Datos contiene todas las clases encargadas de representar internamente la información del árbol genealógico y del grafo geográfico. Aquí residen los modelos fundamentales del sistema, cuya función es almacenar, validar y estructurar los datos esenciales del proyecto. Entre sus componentes principales se encuentra MiembroFamilia, clase encargada de conservar la información personal del usuario. Además, se incluye el modelo ArbolGenealogico, encargado de gestionar la organización jerárquica del linaje familiar, y las clases NodoGrafo y GrafoUbicaciones, responsables de representar la red de ubicaciones, sus conexiones y las distancias entre miembros. Este módulo tiene como principales responsabilidades mantener relaciones familiares coherentes, representar correctamente posiciones geográficas, conservar la integridad estructural del grafo y funcionar como fuente confiable de información para los demás módulos.

## Módulo de Lógica

Su función es coordinar y ejecutar todas las acciones necesarias para manipular los datos del árbol genealógico y del grafo, utilizando como base las clases del módulo de datos. Entre sus funciones principales destaca la inserción de nuevos miembros al árbol, la vinculación automática de padres, madres e hijos, la construcción del grafo con referencias geográficas, el cálculo de distancias y la obtención de estadísticas relevantes, como familiares más cercanos o distancias promedio. También gestiona búsquedas, validaciones y todo el procesamiento requerido para garantizar que la interfaz gráfica pueda mostrar resultados en tiempo real. En este módulo se concentra la inteligencia del sistema y las reglas de negocio que garantizan la coherencia del árbol familiar.

## Módulo de Interfaz Gráfica

Contiene todas las ventanas y elementos visuales con los que interactúa el usuario final. Desarrollado utilizando WPF en C#, este módulo facilita la navegación y permite que la experiencia agradable para el usuario. Incluye el formulario para ingresar nuevos miembros, la visualización completa del árbol genealógico, un mapa mundial interactivo en el que se posicionan las fotografías de los familiares según su ubicación real, y la ventana de estadísticas que muestra información relevante como los familiares más cercanos, los más lejanos y la distancia media entre todos ellos. Además, la interfaz permite ejecutar acciones mediante eventos de clic, como mostrar distancias específicas o seleccionar nodos en el mapa. La usabilidad y claridad visual de este módulo son aspectos fundamentales, ya que influyen directamente en los criterios de evaluación del proyecto.

## Módulo de Pruebas Unitarias
Se encarga de verificar el correcto funcionamiento de los elementos más importantes del sistema. Aquí se implementan pruebas destinadas a asegurar que la lógica del proyecto opere de manera estable y sin errores. Estas pruebas comprueban la creación correcta de miembros, el cálculo adecuado de edades, la inserción coherente dentro del árbol genealógico, la validación precisa de relaciones familiares, el funcionamiento apropiado del grafo y la exactitud de las distancias calculadas entre nodos. También se validan las estadísticas generadas por el sistema. La presencia de este módulo permite detectar errores antes de cualquier integración, garantizando la calidad del software y la confiabilidad de los resultados que se presentan al usuario.



