El diagrama de clases del sistema representa la estructura fundamental del proyecto y define cómo se relacionan los diferentes módulos del diagrama de arquitectura que intervienen en el funcionamiento del árbol genealógico y del grafo geográfico. Cada clase cumple un rol dentro del modelo, la lógica o la visualización, lo que permite mantener una arquitectura coherente con los principios del diseño orientado a objetos.


<img width="721" height="761" alt="Diagrama clases drawio (1)" src="https://github.com/user-attachments/assets/321ccd71-8963-4e9d-86f6-04731ca1b0ed" />


# Descripción detallada de las clases

## ArbolGenealogicoService

El controlador principal para la manipulación del árbol genealógico, es una clase estática cuyos métodos operan directamente sobre objetos MiembroFamilia. Su función es garantizar la coherencia del grafo familiar.

Su método principal, AgregarNodo gestiona la creación y vinculación de nuevos miembros según el tipo de relación seleccionado. Tras asignar la relación, ejecuta LigarTodo, proceso que sincroniza y actualiza las conexiones del árbol para asegurar relaciones bidireccionales y evitar inconsistencias.

La clase también incluye funciones que apoyan la representación visual del árbol. Entre ellas destaca GenerarMatriz, que construye una matriz de relaciones codificada numéricamente para identificar vínculos familiares, lo que facilita posteriores análisis automáticos y el cálculo del layout gráfico.

## MiembroFamilia

MiembroFamilia es la clase central del modelo de datos y representa cada nodo del árbol genealógico. Encapsula toda la información personal relevante —nombre, cédula, fecha de nacimiento, edad, estado de vida, fotografía y coordenadas de residencia, además de las relaciones familiares directas: padre, madre, pareja, hijos y hermanos.

La clase mantiene la estructura del grafo familiar mediante listas de adyacencia y referencias bidireccionales, garantizando que cada relación se almacene de forma coherente. Para ello, implementa métodos especializados como AsignarPadre, AsignarMadre, AsignarPareja, AsignarHijoComoPadre, AsignarHijoComoMadre y AsignarHermano, los cuales establecen vínculos validados y consistentes.

Asimismo, dispone de métodos de sincronización como LigarHermanos, LigarHermanosConPadres, LigarPareja y LigarHijosAPareja, responsables de mantener la integridad del árbol al propagar relaciones derivadas y evitar duplicidades o contradicciones. De esta forma, MiembroFamilia funciona simultáneamente como modelo de datos y como unidad estructural del grafo genealógico.

## AristaGeografica 

Representa una conexión directa dentro del grafo geográfico entre dos miembros del árbol genealógico. Esta clase encapsula las dos personas involucradas y la distancia real que los separa. Cada instancia funciona como una arista del grafo y permite modelar matemáticamente la estructura espacial de la familia. Su responsabilidad es almacenar relaciones que no dependen del parentesco, sino de la ubicación geográfica, lo que facilita cálculos posteriores como distancias mínimas, máximas o promedios. Además, la clase garantiza la validez del análisis estadístico y visualización. De este modo, AristaGeografica sirve como la base de los cálculos espaciales utilizados en el mapa.


## GrafoGeografico

Es la clase encargada de construir y administrar la estructura espacial de la familia a partir de las coordenadas de cada miembro. A partir de la lista de objetos MiembroFamilia, genera automáticamente todas las combinaciones posibles de pares y calcula la distancia real entre ellos, formando un grafo completo compuesto por instancias de AristaGeografica. Esta representación permite analizar la dispersión geográfica de la familia desde una perspectiva cuantitativa.

Entre sus funciones principales se encuentra la identificación del par de familiares más cercanos, el par más lejano y el cálculo de la distancia promedio entre todos los miembros. Estas operaciones sirven como base para la vista de estadísticas y para la superposición de fotografías en el mapa mundial. En esencia, GrafoGeografico amplía la información del árbol genealógico hacia un plano espacial, proporcionando herramientas analíticas que enriquecen la interpretación del conjunto familiar.

## GridCoord


Es una clase diseñada para representar la posición lógica de cada miembro dentro del árbol genealógico, una vez que se ha calculado el layout final. Cada objeto GridCoord contiene una fila y una columna que indican el nivel generacional y la ubicación horizontal relativa del miembro dentro del grafo visual.

Estas coordenadas son generadas por los algoritmos de ArbolGenealogicoService y constituyen la base para dibujar de manera ordenada el árbol en la interfaz gráfica. Con esta clase el sistema mantiene una disposición clara donde las generaciones están alineadas, las parejas se agrupan y los hermanos se distribuyen correctamente, evitando solapamientos y garantizando una presentación visual legible. Su propósito es permitir que los datos internos se traduzcan sin ambigüedades en una representación gráfica estable.