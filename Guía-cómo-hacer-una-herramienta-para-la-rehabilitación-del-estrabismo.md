Esta es una guía para adaptar un proyecto de Unreal Engine a fin de que pueda ser usado para la rehabilitación de pacientes con estrabismo. 

Para este proyecto escribí una [tesina](https://drive.google.com/file/d/1-sKvPeSni3SEEvbP6thnBBoBdeHTJEmB/view?usp=sharing) donde podrás encontrar más información acerca de cómo hice el proyecto, más detalles del estrabismo así como las referencias de este documento. 

## ¿Qué es el estrabismo?
El estrabismo es un desorden visual en el que los ojos tienen una mala alineación, entre el 4 y el 6% de la población mundial sufren de este desorden[1].

El estrabismo puede causar diplopía (visión doble) y si no es tratado adecuadamente puede causar ambliopía (supresión de la visión de un ojo), tanto la diplopía como la ambliopía son revertibles[3].

## ¿Cómo se trata el estrabismo?
Hay tres maneras para tratar el estrabismo.
* Cirugía: hay casos en los que es la única opción.
* Corrección óptica: uso de lentes o parches.
* Terapia otróptica: mediante ejercicios se fortalecen los músculos extraoculares del paciente para lograr que recupere su visión.


## Uso de realidad virtual
En la terapia ortóptica se mezclan distintos ejercicios, sin embargo, por la duración del tratamiento, los niños necesitan variedad en los ejercicios que realizar para que no se aburran. Tener varias herramientas de realidad virtual mantendrá sus sesiones más entretenidas y podrán progresar más rápido. Existen varias ventajas de usar realidad virtual, entre ellas: es más económico que algunos aparatos médicos, es más cómodo para algunos pacientes,  

## ¿Cualquier paciente puede usar realidad virtual?
No, existen algunas condiciones médicas que impiden el uso del equipo Oculus. No puede ser usado por personas con antecedentes de epilepsia ni problemas de presión. Además al momento de usar el equipo no debe haber nadie presente en la sala con un marcapasos ya que el equipo de Oculus podría interferir con él. 

## ¿Cómo funcionan las aplicaciones de realidad virtual para que sean útiles en la rehabilitación del estrabismo?
Hay tres componentes básicos para que pueda usarse en terapia:
### 1. Dioptrías ajustables
Una dioptría es una unidad de desviación de la luz de un prisma medido en centímetros a la distancia de un metro del prisma. Estas unidades se utilizan en la terapia ortóptica para hacer referencia a qué tan alejado está el objeto que se visualiza en el ojo izquierdo del objeto que se visualiza el objeto en el ojo derecho[10]. 

Básicamente en el ojo derecho de muestra la imagen original y en el izquierdo se desplaza el objeto, gracias a este efecto el paciente puede ejercitar sus músculos extraoculares. Es importante tener una interfaz amigable que el optometrista pueda manejar qué tanto se separan los objetos. 

### 2. Filtros de Bangerter 
Los filtros de bangerter hacen borrosa la visión del ojo fuerte para que el ojo débil se vea forzado a trabajar más. El optometrista debe poder seleccionar qué ojo tendrá el filtro y con qué intensidad se verá. 

### 3. Controles de supresión
Los controles de supresión son un indicativo para el usuario que le dicen con qué ojo está viendo cada objeto.

## ¿Quieres hacer un juego de realidad virtual para la rehabilitación del estrabismo?

1. Acércate al Dr. Alfonso Gómez Espinosa (Edificio 2, piso 3) para comentarle tu interés y pídele que te comparta el contacto de la Dra. Danjela Ibrahimi (optometrista que usaría el juego en su terapia).
2. Platica con la Dra Danjela Ibrahimi acerca del juego que tienes en mente
3. Utiliza esta guía para conseguir los efectos deseados para que pueda usarse durante la terapia ortóptica. 
4. Si encuentras una manera de mejorar la guía házmelo saber :)


### Guia

## ¿Cómo hacer controles de supresión?
Primero necesitas crear un material que sólo sea visible al ojo izquierdo (ControlSupressionLeft) y otro que solo sea visible al ojo derecho (ControlSupressionRight). Después abrimos la cámara y adjuntamos a la cámara dos cuadros en la parte inferior, el que está más a la izquierda con el material ControlSupressionLeft y el que está más a la derecha con el material ControlSupressionRight. 



## ¿Cómo crear materiales visibles sólo a un ojo?
Con el uso del plugin "Stereo Panoramic Movie Capture" y la variable ResultView.StereoPassIndex que regresa 1 al ojo izquierdo y 0 al ojo derecho. En el material en Opacity Mask pasamos esta variable para el ojo izquierdo y la inversa que sería esta variable->x-1 al ojo derecho.

![](https://github.com/MelannieTorres-academico/VRForStrabismusRehab/blob/master/ControlSupressionRight.png)

Ejemplo de material para ojo derecho. Custom es la función de la variable ResultView.StereoPassIndex.

![](https://github.com/MelannieTorres-academico/VRForStrabismusRehab/blob/master/ControlSupressionLeft.png)

Ejemplo de material para ojo izquierdo

## ¿Cómo ajustar las dioptrías?
1. Por cada objeto en el mundo deseado se crea un pequeño objeto invisible (material creado igualando la variable opacity a 1
2. A ese pequeño objeto se agregan dos objetos idénticos (ObjectRight y  ObjectLeft) de la siguiente manera: se abre la blueprint del objeto invisible, del lado izquierdo se da click en Add Component, se elige una mesh, en caso de que la mesh deseada no se encuentre ahí se elige cualquiera temporalmente y luego se da doble click para elegir alguna mesh importada/creada. 
3. Se edita el material deseado para el objeto primero creando una copia MaterialLeft y otro MaterialRight (en caso de que el objeto tenga muchos materiales se debe hacer copia de cada uno de ellos). En ambos materiales se debe cambiar el tipo de Blend a Masked y en la opción de Opacity Mask al MaterialLeft se debe pasar como parámetro el nodo Custom del plugin Stereo Panoramic Movie Capture y al MaterialRight la función inversa del nodo Custom [26]. 
4. Al ObjectRight le agregamos el MaterialRight y al ObjectLeft el MaterialLeft
5. Se crea una nueva función dentro de la blueprint llamada CalculateLeftNewPosition, esta función se encarga de actualizar la posición del ObjectLeft con respecto al ObjectRight. Recibe como parámetros el vector de dioptrías y la conversión de dioptrías a pixeles, multiplica el vector por esta constante, lo suma a la posición del ObjectRight y regresa este nuevo vector calculado. 

![](https://github.com/MelannieTorres-academico/VRForStrabismusRehab/blob/master/CalculateNewPosition.png)

Implementación de la función CalculateNewPosition


6. Dentro de EventGraph, se agrega el EventTick, se manda llamar la función recién creada y se manda como parámetro a la posición del ObjectLeft.

![](https://github.com/MelannieTorres-academico/VRForStrabismusRehab/blob/master/UpdateLeftObject.png)

Actualización del ObjectLeft

Al aplicar estos pasos a cada objeto, se podrá modificar la distancia entre objetos tanto vertical como horizontalmente.

Es importante mencionar que cada vez que se actualicen los archivos de texto se debe volver a compilar el proyecto haciendo click en build.


## ¿Cómo agregar filtros de Bangerter?
Para lograr el efecto de blur del filtro de bangerter primero se crearon dos materiales de tipo translucent, milkyGlassRight y milkyGlassLeft. En ambos materiales se mandó llamar la función SpiralBlur, como parámetro esta función recibe en distance la cantidad de Blur que se quiere lograr, si se recibe un 0, el objeto será invisible pero si recibe un decimal aplicará ese blur a los objetos que se vean a través de él [30]. Para mandar este parámetro se hace una multiplicación entre una variable llamada BlurAmount y la función encargada de que se vea en el ojo que se desea (custom o inversa de custom).


![](https://github.com/MelannieTorres-academico/VRForStrabismusRehab/blob/master/MilkyGlassRight.png)

Material MilkyGlassRight

Posteriormente dentro la blueprint de la cámara se agregó un plano llamado Bangerter ligado a la cámara con la siguiente distancia, rotación y escala respecto a la cámara:

![](https://github.com/MelannieTorres-academico/VRForStrabismusRehab/blob/master/positionBangerter.png)

Posición Filtros de Bangerter


A este plano por default se le agrega el milkyGlassRight y se agrega un blueprint al Construction Script de la cámara para que lea el contenido de bangeterRight.txt, si este tiene un valor distinto a 0 agrega como material al plano el mikyGlassRight y le manda como parámetro blurAmount al material el contenido leído de bangerterRight.txt, en el caso de que bangerterRight.txt sea un 0, se aplica el material milkyGlassLeft mandando como parámetro blurAmount el contenido de bangerterLeft.txt. De esta manera aseguramos que sólo un ojo tenga filtro de bangerter. Todos los objetos vistos a través de la cámara estarán siendo vistos a través del plano con el efecto del filtro de bangerter.

![](https://github.com/MelannieTorres-academico/VRForStrabismusRehab/blob/master/script%20camara.png)

Construction Script de la cámara

## Interfaz gráfica para el usuario
A fin de que el optometrista tenga una manera fácil de modificar los parámetros para los filtros de bangerter y las dioptrías, cree un pequeño script en python que hace lo siguiente:
* Toma los valores 
* Sobreescribe en los archivos de texto
* Hace un Build del proyecto
* Hace un Run del proyecto

Puedes reusar mi script, únicamente necesitas cambiar los paths para que funcione en tu maquina y con tu juego, puedes agregar tu juego como una de las opciones para que dependiendo de cual seleccione el optometrista corra la aplicación deseada. 
El script se llama app.py, lo encuentras si descargas el código y lo descomprimes. 

![](https://github.com/MelannieTorres-academico/VRForStrabismusRehab/blob/master/Captura%20de%20pantalla%202019-11-26%20a%20la(s)%2018.53.38.png)

Ejemplo de la interfaz gráfica.

## ¿Por qué mi código no está en este repo y dónde puedes encontrarlo?
Por limitaciones de espacio no pude subir este proyecto aquí, sin embargo tengo el zip en drive  (donde tengo espacio ilimitado ;) ). Te lo comparto [aquí](https://drive.google.com/file/d/11-KPHZaf_sl2sWE3FwPMfN7JYyDSNAmq/view?usp=sharing) por si quieres revisarlo.


Si tienes dudas puedes contactarme:
Melannie Torres
melannie.torres.soto@gmail.com
7221604974 (sólo whatsapp por favor) 