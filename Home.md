# Proyecto Bimestral Base de Datos
**Tutor:** Juan Carlos Morocho<br>
**Autores:** Kelvin Arrobo, Paul Ramon 
## Introducción:
<p>La gestión y almacenamiento de datos son un tema de vital importancia para las empresas , quienes buscan el mejor desempeño al momento de manejar y almacenar la información de manera óptima y accesible. Actualmente en el mercado existen varias alternativas para dichos propósitos. 
Es cuestión de análisis el implementar un tipo de base de datos que mejor se adecúe al contexto de la empresa y se debe pensar a futuro sobre qué prestaciones y dificultades podrían presentarse.</p>
<p>El presente trabajo documenta la realización del proyecto Bimestral de la materia de Fundamentos de base de datos, en él desarrollamos diferentes tipos de Bases de datos (SQL, NoSql, BDOG) para almacenar datos referentes a Femicidios en México en los periodos de Marzo-Abril del año 2018.</p>
<p>Haremos un análisis de los tipos de Bases de datos utilizados, asi mismo recalcaremos sus principales características, ventajas y desventajas a la hora de ordenar y almacenar información.


### Base de Datos Relacionales (Sql):
<p>
Para representar nuestro modelo de base de datos utilizamos el motor de Bases de Datos MYSQL. Escogimos dicho motor por la familiaridad que tenemos con su sintaxis y su fácil instalación. 
</p>

<p>
Siguiendo las fases de diseño de base de datos, en primera instancia realizamos un diagrama E-R el cúal nos sirvió de apoyo para el diseño lógico presentado acontinuación. 
</p>
<p>En él se detallan las Entidades Fuertes tales como: <br> Victima, Agresor, Ubicación, Noticia, Caso, Keywords (catálogo),Relacion_con_V(catálogo), Categoria(catálogo).</p>
<p>Así mismo las Entidades Débiles tales como: <br> Femicidio, Femicidios_Noticia(intermedia), Noticia_Keyword(intermedia), Agresor_caso(intermedia)
</p>
<p> Todas ellas forman se encuentran relacionadas entre sí y forman parte de nuestro diseño lógico de base de datos: </p>

![](https://scontent.fuio5-1.fna.fbcdn.net/v/t1.15752-9/51249911_358821034718719_5575146787506749440_n.png?_nc_cat=107&_nc_ht=scontent.fuio5-1.fna&oh=3c4bf0d6ebbf2c4d54bc1f1e679bef01&oe=5CB6D961)

<p>Eso en lo que respecta el diseño, luego para la inserción de datos se presentaron ciertas dificultades al manejar 106 registros de femicidios en lo que respecta al periodo Marzo-Abril 2018, Tomamos en cuenta la estructura de nuestra tabla principal "Femicidio" la cual se relaciona con prácticamente todas las tablas. Primeramente tuvimos que crear los catálogos basándonos en las ubicaciones seguidamente por las categorías de las noticias, keywords asi mismo en el tipo de relación que tenia el agresor con la victima y a la par ir insertando tanto victimas como agresores.</p>

![](https://scontent.fuio5-1.fna.fbcdn.net/v/t1.15752-9/51352780_383132835571582_3666918527568183296_n.png?_nc_cat=110&_nc_ht=scontent.fuio5-1.fna&oh=d33d92ef631852550dcda90ec4f7a5df&oe=5CB603FE)

<p>Nos ayudamos de herramientas como Excel con la función "CONCATENAR" para poder crear múltiples sentencias en serie y trabajar de manera más óptima.</p>

![](https://scontent.fuio5-1.fna.fbcdn.net/v/t1.15752-9/51229428_292212468154288_7270651102595383296_n.png?_nc_cat=103&_nc_ht=scontent.fuio5-1.fna&oh=9e63071fcfe559b3f2557fcbf5a8740e&oe=5CED919B)

<p>Las ventajas que encontramos al usar dicha base de datos son la capacidad que estas tienen para organizar en diferentes tablas la información, lo cual nos sirve de ayuda para poder estructurar de mejor manera los datos evitando inconsistencias y redundancias.</p>
<p>La principal desventaja que evidenciamos fue la complejidad de poder insertar registros en una base de datos relacional, ademas los tipos de datos que insertamos tuvieron que ser primeramente formateados y validados segun el tipo de atributo especificado en el esquema de cada tabla. Y posteriormente crear las relaciones que dieron forma a la base de datos.</p>

### Bases de Datos no relacionales (NoSql):
<p>A diferencia de las bases de datos relacionales, este tipo de base de datos no requiere de un esquema predefinido por lo que tendremos libertad de esquema y de tipos de dato.</p>
<p>Utilizamos el motor de Base de Datos NoSql MongoDB</p>
<p> En un principio tuvimos que familiarizarnos con la consola de mongoDB y sus comandos para poder inicializar el servicio, crear la base y un usuario administrador con sus respectivos roles.</p>

![](https://scontent.fuio5-1.fna.fbcdn.net/v/t1.15752-9/52326924_423757201727304_3588009129253273600_n.png?_nc_cat=100&_nc_ht=scontent.fuio5-1.fna&oh=a514d1e1505085e1083f96a4ff2abd5e&oe=5CEFED72)

![](https://scontent.fuio5-1.fna.fbcdn.net/v/t1.15752-9/51261440_2334035773325735_4052517036385894400_n.png?_nc_cat=103&_nc_ht=scontent.fuio5-1.fna&oh=3c2e3989c01bdfdcc6aaf155e589d703&oe=5CF27AF1)

<p> Para crear cada documento primeramente se intento hacerlo desde consola, dicho intento resulto fallido debido a que la consola arrojaba errores de sintaxis debido a los espacios en blanco. La solución fue usar la interfaz gráfica Compass desarrollada por la misma empresa MongoDB la cual resulto ser un entorno más amigable para usuarios principiantes.</p>

![](https://scontent.fuio5-1.fna.fbcdn.net/v/t1.15752-9/51685750_306431150015121_4993969293528924160_n.png?_nc_cat=103&_nc_ht=scontent.fuio5-1.fna&oh=08c7111b1465edc2aef2e30cfb119f16&oe=5CFA9C3F)

<p> Este tipo de base de datos almacena información en lo que se conoce como documentos.</p>
<p> Un documento consiste en un objeto JSON (JavaScript Object Notation) el cual podrá tener diferentes atributos según como planteemos la estructura del mismo.</p>
<p>En nuestros documentos definimos una misma estructura en todos ellos al tener el caso de que los femicidios compartían en su mayoría los mismos atributos.</p>

![](https://scontent.fuio5-1.fna.fbcdn.net/v/t1.15752-9/51551195_2230720160581850_9098588728506449920_n.png?_nc_cat=103&_nc_ht=scontent.fuio5-1.fna&oh=7b1e45f1dcc25527b953ee4e32a65289&oe=5CE84790)


<p>Una de las ventajas de los documentos JSON en general es que podemos anidar dentro de ellos otros objetos JSON , asi mismo se pueden anidar arreglos tanto de datos primitivos como de objetos. facilitando el almacenamiento estructurado de multiples objetos y datos pertenecientes a un mismo documento.</p>
<p>Aprovechando dicha caracteristica logramos tener una estructura completa y adaptable según sea el caso.</p>

![](https://scontent.fuio5-1.fna.fbcdn.net/v/t1.15752-9/51547940_394921217941507_2898672594846744576_n.png?_nc_cat=107&_nc_ht=scontent.fuio5-1.fna&oh=97a50102451e601e59fd1f0440f87838&oe=5CBA9633)


### Bases de Datos Orientada a Grafos (BDOG):
<p>Las bases de datos orientadas a grafos (BDOG) ayudan a encontrar relaciones y dar sentido a un contexto completo. Una de las más conocidas es Neo4j, un servicio implementado en Java el cual usamos para la presente representación.</p>
<p>Neo4j usa grafos para representar datos y las relaciones entre ellos. </p>
<p> Nos permite hacer relaciones mas simples, ya que los datos no están estructurados, y prácticamente podemos darle cualquier diseño acorde a nuestras necesidades, este tipo de base es usado en empresas como: Walmart, eBay, CISCO, etc</p>
<p> Si hacemos una breve comparación con las bases de datos relacionales tendríamos: </p>
<ul>
  <li>Entidad -> Nodo</li>
  <li>Arista -> Relación</li>
</ul>    

Neo4j utiliza Cypher (Lenguaje de Consulta gráfico), para poder crear tanto nodos como aristas utilizamos las siguientes sentencias:

En esta ocasión para ayudarnos con la sintaxis hicimos uso de un editor de texto VsCode, en primera instancia creamos los nodos con sus atributos.

![](https://scontent.fuio5-1.fna.fbcdn.net/v/t1.15752-9/51391245_1871268379662961_2448986499593535488_n.png?_nc_cat=106&_nc_ht=scontent.fuio5-1.fna&oh=dae7320415e2b5a659ecdacf8855f362&oe=5CF826D1)

Seguidamente relacionamos los nodos ya insertados previamente, basandonos en relaciones comunes , tratando de dar un sentido al contexto de femicidios. 

![](https://scontent.fuio5-1.fna.fbcdn.net/v/t1.15752-9/51609170_231198241161751_4841724140383633408_n.png?_nc_cat=107&_nc_ht=scontent.fuio5-1.fna&oh=643344f18de21fb3a061141a85d24708&oe=5CEB5DDC)

Este conjunto de nodos y aristas relacionadas entre si, dieron forma a una estructura relacional mas compleja en forma de grafo:

![](https://scontent.fuio5-1.fna.fbcdn.net/v/t1.15752-9/51648869_300219477358275_7890185755492876288_n.png?_nc_cat=110&_nc_ht=scontent.fuio5-1.fna&oh=ad40b39d3d7066e5699b18dbb37bed4a&oe=5CF1DD95)

## Conclusiones:

Con la realización del presente proyecto podemos concluir que independientemente del motor de base de datos y el tipo que usemos ,se requiere de un análisis previo para representar un contexto mediante un diseño de base de datos ,de manera en que el diseño nos permita tener la información ordenada y accesible.

Además encontramos ciertas dificultades al momento de entender el funcionamiento de cada tipo de base de datos ya que nos enfrentamos a diferentes paradigmas en cuestiones de relación y distribución. Logramos reconocer las ventajas y desventajas que nos ofrecen los diferentes tipos de Bases de Datos.
