# Propósito del manual
El presente manual tiene el propósito de explicar la manera correcta de utilizar la aplicación para construir y visualizar un árbol genealógico de forma clara y funcional. Además, está pensado para cualquier persona que abra el programa por primera vez y quiera entender qué hace cada parte, cómo ingresar datos correctamente, y cómo navegar entre las distintas ventanas.

# Menú principal — Estructura General
<img width="1919" height="1078" alt="image" src="https://github.com/user-attachments/assets/ff49f5af-3187-4b12-895f-56321bddf9e3" />

Al abrir la aplicación, la ventana principal está dividida en dos partes:

Izquierda:
* Panel con todos los campos de entrada (nombre, cédula, edad, etc.).
* Botones de acción como “Agregar miembro”, “Crear pareja”, “Asignar padres”, etc.
* Una barra para desplazarse verticalmente para navegar (scroll).

Derecha:
* Un lienzo (canvas) donde se dibuja el árbol genealógico.
* Este comienza vacío y se va llenando conforme se agregan miembros y relaciones.
* Tiene scroll horizontal y vertical para moverse si el árbol crece mucho.

# Datos de entrada — Qué llenar y cómo
Para agregar un miembro, el usuario debe completar los siguientes campos:

<img width="532" height="96" alt="image" src="https://github.com/user-attachments/assets/cf641225-97cc-4ab0-9c4c-a862f29e2cc9" />

Debe ingresar su nombre completo

<img width="521" height="93" alt="image" src="https://github.com/user-attachments/assets/3f7845cc-f9d2-4b8f-a9a1-0abd0d6b08a8" />

La aplicación solo recibe cédulas nacionales, es decir, completamente numéricas, además no se generan problemas si el usuario la escribe con espacios o con guiones.

<img width="525" height="91" alt="image" src="https://github.com/user-attachments/assets/9731723a-f915-4a34-9361-16a05ae55000" />

Fecha de nacimiento con el siguiente formato: día/mes/año.

Las fechas no pueden ser fechas futuras.

<img width="529" height="99" alt="image" src="https://github.com/user-attachments/assets/d34d6962-5f94-48f4-8b48-1036eea7c91a" />

Las coordenadas de residencia son dos números enteros que deben estar dentro de los rangos siguientes:

* Latitud válida: entre 8.0 y 11.5.
* Longitud válida: entre -86.0 y -82.0.

No llevan paréntesis, se escriben únicamente los dos números separados por una coma.

<img width="523" height="99" alt="image" src="https://github.com/user-attachments/assets/bd434a3e-5c10-4703-8cbb-805205b0516e" />

El recuadro se debe seleccionar (cliqueándolo) en caso de que el miembro que se quiera agregar haya fallecido, sí el cuadro es seleccionado se habilita el campo de la derecha donde se debe escribir la edad que tenía la persona al fallecer.

En caso de que la persona esté viva no es necesario digitar la edad pues la aplicación la calcula.

<img width="521" height="298" alt="image" src="https://github.com/user-attachments/assets/ead890d8-3465-4196-8f1f-3f3c6bbd9259" />

Debe elegir la relación existente entre el miembro seleccionado en el lienzo (el miembro el cual cliqueó para agregarle un nuevo miembro con una relación de primer grado [las especificadas en las opciones disponibles]) y el nuevo. 

* Padre: Nuevo es el padre del seleccionado.
* Madre: Nuevo es la madre del seleccionado.
* Hij@ de padre: Nuevo es hij@ del seleccionado, el cual es su padre.
* Hij@ de madre: Nuevo es hij@ del seleccionado, el cual es su madre.
* Pareja: Nuevo y seleccionado son pareja.
* Herman@: Nuevo y seleccionado son herman@s.

Cada persona puede tener solo un padre, una madre y una pareja, pero puede tener muchos hij@s y herman@s.

En el caso de las relaciones entre padres e hijos no se deja que el padre tenga fecha de nacimiento menor al hijo ni viceversa.

<img width="406" height="120" alt="image" src="https://github.com/user-attachments/assets/bc7bd454-eea8-443c-b581-8063653134e2" />

Ruta de fotografía, al cliquear el botón se abrirá el explorador de archivos para que seleccione una foto del miembro.

En el cuadro de la derecha se puede ver la foto seleccionada.

Si alguno de estos campos no se llena o no cumple lo especificado anteriormente un error saltará y la aplicación no permitirá agregar al nuevo miembro.
Además, al dejar el cursor sobre estos campos el usuario podrá encontrar ayudas del formato requerido para llenar los datos.

# Botones de acción — Qué hacen y qué errores pueden dar
<img width="521" height="298" alt="image" src="https://github.com/user-attachments/assets/48501801-781b-42ee-b028-b28ba1d6d015" />

Deseleccionar: Este botón sirve para que el usuario pueda dejar de seleccionar un miembro en caso de que no se le deseleccione al hacer clic en otro lugar del lienzo. 

<img width="1436" height="492" alt="image" src="https://github.com/user-attachments/assets/41e4a3a8-4681-46ff-b027-bce0a4fd3890" />

Crear árbol: Es el botón que crea un nuevo árbol, esta es la opción que se debe marcar para ingresar el primer miembro del árbol, además, al darle clic se verá una ventana de confirmación, la cual advierte al usuario de que si decide continuar, todos los datos creados hasta el momento se perderán.

<img width="1425" height="258" alt="image" src="https://github.com/user-attachments/assets/d5925e5d-058e-45dd-8c07-cfadf171a6b8" />

Agregar respecto al seleccionado: Agrega un nuevo miembro en el árbol. Si los datos están incompletos o inválidos, aparece una ventana de error explicando en dónde está el error.

Eliminar seleccionado: Se elimina del árbol al miembro seleccionado.

Mapa y Estadísticas abren nuevas ventanas, las cuales se explicarán más adelante.

# Canvas — Cómo se forma el árbol
<img width="779" height="496" alt="image" src="https://github.com/user-attachments/assets/6724f499-7875-4c23-9e7e-36fa190f2c10" />

Cada miembro aparece como un nodo con su nombre completo.

Las relaciones se dibujan automáticamente:

* Parejas: línea horizontal entre ambos.
* Padres e hijos: línea vertical desde el centro de la pareja hasta sus hijos.
* Hermanos: líneas desde el centro del borde superior.

El canvas tiene scroll para moverse si el árbol se expande.

# Otras ventanas importantes
<img width="1429" height="735" alt="image" src="https://github.com/user-attachments/assets/63262608-2f17-48d5-b40f-1463245b2f75" />

## Ventana del mapa

Muestra un mapa de Costa Rica en donde aparecen las fotos de los miembros según las coordenadas ingresadas.

<img width="470" height="346" alt="image" src="https://github.com/user-attachments/assets/141aa88e-b338-4645-b6cd-24c490fc65b6" />

Al colocar el cursor sobre una foto, se muestra la información de esa persona.

## Ventana de estadísticas
<img width="1421" height="736" alt="image" src="https://github.com/user-attachments/assets/1e29006a-c1ae-4be6-ace5-0b94bd9e2036" />

Calcula y muestra:

* Quién vive más lejos.
* Quién vive más cerca.
* Distancia promedio entre todos los miembros.

No modifica el árbol, solo muestra datos informativos.