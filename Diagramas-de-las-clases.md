El diagrama de clases del sistema representa la estructura fundamental del proyecto y define cómo se relacionan los diferentes módulos del diagrama de arquitectura que intervienen en el funcionamiento del árbol genealógico y del grafo geográfico. Cada clase cumple un rol dentro del modelo, la lógica o la visualización, lo que permite mantener una arquitectura coherente con los principios del diseño orientado a objetos.


<img width="731" height="671" alt="Diagrama clases drawio" src="https://github.com/user-attachments/assets/6f7ee1fd-2caf-486f-8e6d-9596d2bd575f" />

# Descripción detallada de las clases

## ArbolGenealogicoService

El controlador principal para la manipulación del árbol genealógico, es una clase estática cuyos métodos operan directamente sobre objetos MiembroFamilia. Su función es garantizar la coherencia del grafo familiar.

Su método principal, AgregarNodo gestiona la creación y vinculación de nuevos miembros según el tipo de relación seleccionado. Tras asignar la relación, ejecuta LigarTodo, proceso que sincroniza y actualiza las conexiones del árbol para asegurar relaciones bidireccionales y evitar inconsistencias.

La clase también incluye funciones que apoyan la representación visual del árbol. Entre ellas destaca GenerarMatriz, que construye una matriz de relaciones codificada numéricamente para identificar vínculos familiares, lo que facilita posteriores análisis automáticos y el cálculo del layout gráfico.

## MiembroFamilia

MiembroFamilia es la clase central del modelo de datos y representa cada nodo del árbol genealógico. Encapsula toda la información personal relevante —nombre, cédula, fecha de nacimiento, edad, estado de vida, fotografía y coordenadas de residencia, además de las relaciones familiares directas: padre, madre, pareja, hijos y hermanos.

La clase mantiene la estructura del grafo familiar mediante listas de adyacencia y referencias bidireccionales, garantizando que cada relación se almacene de forma coherente. Para ello, implementa métodos especializados como AsignarPadre, AsignarMadre, AsignarPareja, AsignarHijoComoPadre, AsignarHijoComoMadre y AsignarHermano, los cuales establecen vínculos validados y consistentes.

Asimismo, dispone de métodos de sincronización como LigarHermanos, LigarHermanosConPadres, LigarPareja y LigarHijosAPareja, responsables de mantener la integridad del árbol al propagar relaciones derivadas y evitar duplicidades o contradicciones. De esta forma, MiembroFamilia funciona simultáneamente como modelo de datos y como unidad estructural del grafo genealógico.

## NodoGrafo

Está compuesto por una referencia a un objeto MiembroFamilia y una lista de nodos vecinos, lo que permite modelar conexiones espaciales entre miembros según su ubicación real. Mediante su método Conectar, la clase establece relaciones bidireccionales entre nodos, permitiendo construir grafos no dirigidos que luego pueden usarse para cálculos de distancia, rutas o análisis espacial. Su propósito es abstraer la representación geográfica del árbol genealógico.


## GrafoUbicaciones

Es la clase encargada de administrar la red de ubicaciones geográficas de los miembros de la familia. Contiene la lista completa de nodos y una matriz de distancias que almacena las separaciones entre cada par de miembros. Implementa métodos para agregar nodos, conectar ubicaciones mediante aristas, calcular distancias, identificar los familiares más cercanos o más lejanos, y obtener valores estadísticos como la distancia promedio. Su función principal es proporcionar soporte analítico y espacial para la vista del mapa del proyecto.


