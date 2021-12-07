# Datos de centros educativos en la CCAA de Catalunya.

## 1.- Introducción.

A partir de los datos de centros educativos de la CCAA de Catalunya, contenidos en un archivo csv, se llevará a cabo la transformación a datos enlazados en formato RDF. Finalmente los datos enlazados seran explotados.


2.- Transformación.

En los siguientes apartados se describe de manera más detallada el proceso de transformación y generación, a partir de una fuente de datos, de datos enlazados.

2.1.- Fuente de datos .-

La fuente de datos seleccionada contiene información organizativa de centros educativos públicos, privados y concertados de la CCAA de Catalunya. Los datos han sido descargados desde el portal de datos abiertos de la Generalitat de Catalunya https://governobert.gencat.cat/ca/dades_obertes/ . He seleccionado este conjunto de datos principalmente por tres motivos :

.-  porqué me parece interesante poder facilitar el acceso de la ciudadania a la información generada por las instituciones y administraciones (igualdad ). 
.- impulsar los procesos de conocimiento y colaboración en la sociedad (empoderamiento).
.- contribuir a la ampliación de la interconnexión de datos en la red y por lo tanto de su accesibilidad.

El portal dispone de un catálogo de conjuntos de datos que son actualizados de manera regular y en función del contenido. La colección de datos seleccionada puede ser complementada con otras fuentes de datos, como por ejemplo, resultados de la pruebas PISA, alumnos matriculados, datos COVID-19, etc. 

2.2.- Estudio de los datos.

	2.2.1.- Condiciones de uso.

El data set está sujeto a unas condiciones de uso :

.- Licencia abierta de uso de información : acuerdo de licencia que permite a los usuarios compartir, modificar y utilizar libremente esta información de forma flexible sólo respetando ciertas condiciones establecidas en la sección de Condiciones de uso.


¿Qué permite esta licencia ?

La reutilización de la información.
La distribución y la comunicación pública de la información.
La transformación de la información para realizar obras derivadas, para todo el mundo y sin limitación temporal alguna, siempre que no se contradiga con la licencia o aviso que pueda tener un conjunto de datos específicamente, que es la que prevalece.


	2.2.2.- Estructura de los datos.

El data set es un directorio de centros educativos con enseñanzas autorizadas, con la información de localización y contacto del centro, con las enseñanzas autorizadas desde el curso 2015-2016 hasta el curso 2019-2020. Actualizado a 21 de Junio del 2021.

La fuente de información es el Registro de Centros Docentes, gestionado por la Dirección General de Centros Públicos. Los directorios se actualizan en septiembre y enero.

La información está estructurada en columnas y filas. Los literales de las cabeceras de las columnas nos indican el tipo de información que contiene. A continuación se describen las más relevantes y utilizadas en la transformación a datos enlazados.

<codi centre> Código que identifica de manera unívoca a cada centro educativo.
<denominación completa> Nombre del centro educativo.
<nombre naturaleza> Titularidad, p.ej : público, privado, etc.
<nombre titularidad> Titular, p.ej : Departament d’ensenyament.
<dirección> Dirección del centro educativo.
<codi postal> Código postal.
<teléfono> Número de teléfono.
<fax> Número de fax.
<nombre delegación> Delegación territorial de la que depende un centro educativo.
<nombre comarca> Comarca del centro educativo.
<nombre municipio> Municipio del centro educativo.
<coordenadas GeoX> Longitud
<coordenadas GeoY> Latitud
<email> Correo electrónico del centro educativo.
<enseñanzas autorizadas> Niveles educativos autorizados.

Teniendo en cuenta que el archivo original dispone de más de 20.000 registros, he limitado el archivo a una zona territorial ( Maresme y Vallés Oriental ) y centros educativos públicos. El motivo es la capacidad limitada de cálculo del equipo, p.ej : para realizar una reconciliación de miles de registros la cantidad de tiempo invertido hace que el estudio y análisis de los datos no sea viable.









2.3.- Estrategia de nombrado.

La clasificación de los datos por ámbitos temáticos se rige por https://www.boe.es/boe/dias/2013/03/04/pdfs/BOE-A-2013-2380.pdf . A partir de la norma se han aplicado un conjunto de recomendaciones para normalizar las URI’s :


a) Seleccionar identificadores alfanuméricos cortos únicos, que sean representativos,
intuitivos y semánticos.
b) Usar siempre minúsculas, salvo en los casos en los que se utilice el nombre de la
clase o concepto. Habitualmente, los nombres de las clases se representan con el primer
carácter de cada palabra en mayúsculas.
c) Eliminar todos los acentos, diéresis y símbolos de puntuación. Como excepción
puede usarse el guión (–).
d) Eliminar conjunciones y artículos en los casos de que el concepto a representar
contenga más de una palabra.
e) Puede usarse el guión (–) como separador entre palabras.
f) Evitar en la medida de lo posible la abreviatura de palabras, salvo que la
abreviatura sea intuitiva.
Los términos que componen los URI deberán ser legibles e interpretables por el
mayor número de personas posible, por lo que se utilizará el castellano o cualquiera de
las lenguas oficiales.

A partir de las recomendaciones recogidas, en la norma citada con anterioridad, se han aplicado los siguientes criterios :