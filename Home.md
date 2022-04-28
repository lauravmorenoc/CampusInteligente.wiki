## DISEÑO DE SISTEMAS ELECTRÓNICOS 2022-1 UNIVERSIDAD NACIONAL DE COLOMBIA 
## Proyecto campus inteligente
<p class="text-justify">

Campus inteligente es una propuesta de los estudiantes de ingeniería electrónica que están tomando el curso de Diseño de Sistemas Electrónicos, para mejorar algunas de las condiciones que se tienen actualmente en la universidad.

<!-- texto justificado --></p>
## Problema/Propuestas iniciales
<p class="text-justify">
El objetivo del curso de Diseño de Sistemas Electrónicos es construir un sistema que pueda ser manufacturado a escala, solucionando alguna problemática al utilizar los conocimientos que se han adquirido durante toda la carrera de Ingeniería Electrónica, es por ello que se plantearon algunas posibilidades de proyecto de parte de los estudiantes al comenzar el curso, que fueron depurándose hasta llegar a 4 posibilidades bien estructuradas, estas fueron:

* Préstamo de Bicicletas: El préstamo de bicicletas inicialmente surgió de la problemática que existe al pedir prestada una bicicleta en el sistema de Bicirrun de la universidad. Actualmente se realizan cerca de 200 préstamos diarios en el sistema, para realizar trayectos que son muy concurridos (Cra 30 a Cyt) y que normalmente generan desabastecimiento de bicicletas en algunos puntos, lo cual no es solucionado con prontitud al no tener fuentes de información inmediata. Por otro lado es muy común encontrar largas filas en las horas "pico" del día que demoran el préstamo y funcionamiento eficiente del sistema de Bicirrun.

* Bibliotecas UNAL: EL préstamo de libros en las bibliotecas de la universidad tiene problemas similares a los que presenta el sistema de Bicirrun, esto debido a que el préstamo es muy lento y tedioso; actualmente para solicitar un libro prestado en la UNAL, deben realizarse verificaciones de identidad con el carnet universitario, número de identificación, contraseña privada del correo universitario y en algunas ocasiones incluso identificación con huella dactilar, lo cual no permite un proceso amable con el usuario al solicitar un libro; algunas alternativas que la universidad ha planteado para mejorar el servicio de préstamo han sido la instalación de puestos de autopréstamo de libros, que incluyen desmagnetizadores y otras tecnologías, sin embargo la falta de mantenimiento y la pobre cantidad que existe de estos dispositivos no permiten que se solucione la problemática existente.

* Comedores UNAL: La problemática más recurrente en la UNAL se presenta en los comedores, puesto que la cantidad de estudiantes de la universidad sobrepasa por mucho la capacidad de la misma para abastecerlos a todos los estudiantes de comida, especialmente en horas del almuerzo. Por esta razón, en los comedores universitarios se forman largas filas que terminan por gastar hasta una hora del tiempo de los usuarios para acceder a este servicio fundamental. Esto ocurre debido a varias deficiencias en el sistema actual, como una mala distribución de los estudiantes en los diferentes comedores de la universidad (que produce que algunos colapsen mientras otros apenas se llenan), un sistema anticuado de adquisición del alimento (basado en filas, sin ningún medio tecnológico), entre otros, particularmente relacionados con la infraestructura de la universidad. Se sugiere, como alternativa que involucra el diseño electrónico, implementar un sistema de turnos acompañado de una plataforma en la cual puedan observarse, en tiempo real, las estadísticas relacionadas a los comedores, que ayudaran a los usuarios a distribuirse de manera más eficiente en los diferentes comedores y evitar las filas físicas.

* Ciudades inteligentes: Actualmente el auge de las IoT presenta una gran posibilidad para la realización de proyectos a gran escala, incorporando elementos de Hardware y de Software para manejar y obtener datos que posteriormente pueden ser analizados para entregar información relevante para los distintos usuarios, por lo cual esta idea de proyecto se planteó enfocada en la aplicación de los conocimientos adquiridos durante toda la carrera más que en solucionar alguna problemática en especifico.

* Control de Biosistemas: De manera similar al anterior proyecto, se planteó esta idea para involucrar las diferentes habilidades aprendidas durante las materias cursadas, implicando sistemas de IoT pero al mismo tiempo utilizando los datos recolectados para influir en el comportamiento de un biosistema específico.
<!-- texto justificado --></p>
<p class="text-justify">
Las anteriores ideas de proyecto fueron analizadas por todo el grupo y se decidió por realizar un proyecto que enfocara las esfuerzos de todo el grupo en culminarlo, así pues nació el proyecto Campus Inteligente. Se logró ver que la idea de Ciudad inteligente tenía un enfoque demasiado grande, por lo cual se intentó minimizarlo a un problema más cercano: la universidad; al hacer esto, la idea de tener integrados los sistemas dentro de la universidad confluyó con las ideas de mejoramiento de problemáticas dentro de la misma.

Finalmente se decidió por una estructura bien definida para la realización del proyecto, se rechazó la propuesta de control de biosistemas puesto que no tenía intereses en común con las demás propuestas y se decidió tomar las problemáticas de Comedores UNAL, Bibliotecas UNAL y Bicirrun, para plantear una solución tecnológica desde la ingeniería electrónica y juntando esto a través de un sistema de información transversal a todas las soluciones que logre presentar a los usuarios información útil, para que su estancia en la universidad sea mucho más satisfactoria.
<!-- texto justificado --></p>



![](https://github.com/lauravmorenoc/CampusInteligente/blob/main/Pro_dis.JPG)


## Especificaciones globales (Para todos los sub-proyectos)

_- Iniciar con Problema/Especificaciones (Qué problemas resuelve) (aproximaciones/intentos que hemos realizado para resolver el problema y porqué hemos hecho cambios )_
_- Comenzar desde lo general (diagrama general de cómo funciona) mostrar cómo interactúan los 4 módulos. Ir bajando niveles de abstracción hasta llegar a los diagramas detallados de hardware._
_## Interacción entre sistemas_

Una de las principales características de un sistema inteligente es la capacidad de conexión e intercambio de información. El sistema de campus inteligente permitirá que el usuario acceda a los diferentes servicios desde puntos de acceso, de tal manera que se puedan integrar servicios existentes actualmente en la universidad, con nuevos sistemas nuevos propuestos en el presente proyecto. Hoy en día la mayoría de los servicios cuentan con un punto de acceso a partir de tecnología móvil, y servicios web.

Ahora, teniendo esto en cuenta, lo primero que se hizo fue pensar en el aspecto funcional del proyecto, partiendo desde el punto de vista más general (sin especificaciones de hardware, tipos de datos, etc), enfocándonos en la forma en que estos sistemas deben operar para resolver los problemas. Después de discusiones y cierto ensayo y error llegamos al desarrollo las áreas que se muestra a continuación:

* _Funcionales_

Cada uno de los sistemas debe contener funcionalidades que contemplen conductas humanas, limitaciones técnicas, así como la mayor cantidad de errores probables en el ambiente para el cual el sistema debe operar, como fallos eléctricos, usuarios indelicados, condiciones de seguridad física e informática, condiciones climáticas. 

* _Físicas_

Se determinó que el diseño de la parte exterior protectora de los dispositivos se realizaría haciendo uso de software tipo CAD, pero este debe ser libre, o si es de pago debe estar licenciado. El profesor sugirió el uso de openSCAD.org. El objetivo es hacer estos diseños pensados para ser construidos con impresoras 3D y deben cumplir con estándares de calidad, dependiendo de la aplicación.

* _Eléctricas_

Cada uno de los sistemas debe tener presente que las condiciones eléctricas de operación, priorizando la eficiencia energética, la obtención del recurso y las protecciones necesarias que los elementos se protejan ante fallos, para evitar posibles daños a sistemas que circundan el sistema, o a personas que sean usuarios de estos. 

* _Legales/éticas_

Para el proyecto y su prototipado se usará solamente las herramientas de software libre, y de herramientas a las cuales se tenga acceso por licencia. De igual forma se consultarán las normas las cuales deban cumplir cada uno de los elementos, de forma individual y en su conjunto, para que el proyecto pueda ser replicado y/o escalado según sea la necesidad, cumpliendo todas las normas que las funciones requieran, para su reproducción. 

* _Económicas_

Para la elección de los elementos se tendrá en cuenta la lección de los elementos que cumplas con las condiciones de diseño, pero que sean los más económicos. De la misma forma, otro tipo de costos como los logísticos, se consideraran medios de compra más económicos sin causar traumatismo en los tiempos de diseño planteados. 

* _Certificaciones_


Se determinó que se debe buscar las certificaciones pertinentes para cada diseño específico de las PCB, dependiendo de las funcionalidades que cada una tenga. Al hacer esto se garantiza que los dispositivos no tendrían ningún problema para ser comercializados en el mercado y que serían seguros de usar para los clientes.

## Documentaciones específicas de cada proyecto

* **Comedores:** 

Documentación: https://branched-sprint-7d3.notion.site/Comedores-2a23e29e8e694e339d9db8ad76a8483a

PCB/Hardware:  https://github.com/lauravmorenoc/Comedores
* **Bibliotecas**/ Autopréstamo de libros: https://github.com/dfigueroa11/bibliotecas_autoprestamo_UNAL
* **Sistema de Información:**

Documentación https://www.notion.so/Sistema-de-Informaci-n-05a7adcab99241039692f1daf2292a73

PCB/Hardware https://github.com/dviracachas/Hardware-SI-Campus-Inteligente-UN

* **Bicicletas**


Documentación: https://github.com/felipeg86/Easyrun