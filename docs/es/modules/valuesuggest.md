# Value Suggest

El [módulo «Sugerencias de valores»](https://omeka.org/s/modules/ValueSuggest){target=_blank} añade una función de autocompletado a las propiedades de las plantillas de recursos y recurre a vocabularios controlados publicados (véase al final de esta página la lista completa) para ayudar a los usuarios a rellenarlas. Los usuarios pueden, por ejemplo, rellenar el campo «Tema» de Dublin Core con términos de los encabezados temáticos de la Biblioteca del Congreso. 

Cuando un usuario edita los metadatos de un recurso (un elemento, un archivo multimedia o un conjunto de elementos) que utiliza la plantilla de recursos habilitada para Sugerencia de valores, puede elegir entre las opciones de un vocabulario. Funciona como un [tipo de datos](../content/resource-template.md#data-types), pero a modo de modificación de un campo de texto: el usuario puede empezar a escribir y seleccionar una sugerencia del menú desplegable, o ignorar dicho menú e introducir una entrada textual.

Value Suggest incluye de serie muchos vocabularios populares —[véase la lista a continuación](#vocabularios-disponibles). Algunos ejemplos: VIAF, PBCore para información editorial, RDA para multimedia, RightsStatements y licencias Creative Commons. El módulo ofrece términos en varios idiomas. 

Este módulo también permite que cualquier campo [sugiera valores ya almacenados en esa propiedad en toda la instalación de Omeka](#sugerencias-internas). Puedes optar por limitar los valores sugeridos a los de recursos con la misma clase, o a los de recursos que utilicen la misma plantilla de recurso, para reducir el número de sugerencias y hacerlas más relevantes. 

Esta función contribuye a fomentar la coherencia en la introducción de metadatos y la compatibilidad de los datos con otras bases de datos. Ten en cuenta que Value Suggest ofrece, pero no puede exigir, términos de la función de sugerencia automática. Los usuarios siempre tendrán la opción de crear su propio valor de texto en su lugar.

## Sugerir valores a través de plantillas de recursos

Los vocabularios de Value Suggest se aplican a través de las plantillas de recursos. Para obtener más información sobre las plantillas de recursos, consulta la [documentación sobre plantillas de recursos](../content/resource-template.md).

1. En la página «Plantillas de recursos» del panel de administración, añade una nueva [plantilla](../content/resource-template.md) o edita una ya existente.
1. Añade la propiedad para la que deseas ofrecer un vocabulario de «Value Suggest». 
1. Una vez añadida la propiedad a la plantilla, haz clic en el icono del lápiz/editar correspondiente a dicha propiedad.
1. En la parte inferior del panel que se abre a la derecha, abre el menú desplegable «Tipo de datos». Debajo de las opciones estándar, verás las opciones de Value Suggest. Selecciona el vocabulario que quieras utilizar en el menú desplegable. Ten en cuenta que puedes añadir etiquetas alternativas y comentarios para la propiedad en este panel.
1. Haz clic en el botón «Aplicar cambios» situado en la parte inferior del panel para asignar los valores a la propiedad. 
1. Guarda los cambios en la plantilla de recurso. 

![Edición del asunto de la propiedad; el menú desplegable está abierto para mostrar los vocabularios de «Sugerencias de valores» de la Biblioteca del Congreso](../modules/modulesfiles/ValSug-ResTemplate1.png)

Al hacer clic en el título de una plantilla de recurso para ver sus detalles, el vocabulario de «Value Suggest» aparecerá bajo el encabezado de la tabla «Tipo de datos».

![Un rectángulo rojo resalta el hecho de que el tipo de datos de «Tema» es «LC: Términos de materia»](../modules/modulesfiles/ValSug-ResTemplate2.png)

## Sugerir valores para recursos

Cuando se utiliza una plantilla de recursos de «Sugerencia de valores» para un elemento, un medio o un conjunto de elementos, las propiedades designadas sugerirán automáticamente valores del vocabulario especificado en la plantilla. 

Los usuarios deben empezar a escribir en el cuadro de texto abierto de esa propiedad específica para activar la función de sugerencia automática. Puede producirse un ligero retraso, pero aparecerá un menú desplegable con opciones extraídas directamente de la lista de autoridades o del vocabulario que hayas asociado a esa propiedad. En algunos casos, el texto que introduzcas buscará valores en segundo plano: por ejemplo, ROR mostrará nombres de organizaciones con acrónimos coincidentes; ORCID mostrará nombres de investigadores que coincidan con un identificador ORCID que hayas introducido. 

![Propiedad del elemento «Tema» con «moda» escrito en el campo. Un menú desplegable sugiere automáticamente términos, entre ellos «diseño de moda», que es el seleccionado.](../modules/modulesfiles/ValSug-ItemProperty1.png)

Pasa el cursor por encima de las opciones del menú desplegable para ver una descripción de ese vocabulario.

![Propiedad del elemento «Material» con «litografía» escrito en el campo. Un menú desplegable sugiere automáticamente términos, entre ellos «litografías en color», que es el seleccionado. El texto de ayuda, que aparece en una pequeña ventana superpuesta, dice: «Litografías impresas en varios colores».](../modules/modulesfiles/ValSug-ItemProperty2.png)

Tras seleccionar un valor, debería aparecer un recuadro con una URL debajo del valor. Este enlace dirigirá a los visitantes a una página web con información adicional sobre el valor seleccionado. Este recuadro se puede eliminar haciendo clic en la «X».

![Propiedad del objeto «Tipo de obra» con «Ilustraciones de moda (características de maquetación)» seleccionada. Debajo, en rojo, aparece un hipervínculo a Getty Collections, con una pequeña «X» roja.](../modules/modulesfiles/ValSug-ItemProperty3.png)

### Aplicar vocabularios de forma masiva

También puedes aplicar los vocabularios de Value Suggest como tipos de datos a los **valores de propiedad existentes** de los recursos, independientemente de si utilizan alguna plantilla de recurso o no. Esto **no** establecerá un tipo de datos de Value Suggest en la propiedad de los recursos para su uso futuro, tal y como lo hace una plantilla de recurso. 

Esto permite convertir un valor de texto o URI existente en un valor reconocido de Value Suggest procedente de uno de sus vocabularios. Por ejemplo, es posible que hayas introducido manualmente URIs de RightsStatements en el campo de derechos de autor de muchos elementos y ahora desees convertir esos valores en una de las entradas estructuradas del «tipo de datos» RightsStatements de Value Suggest para que coincidan con futuras entradas. 

Esta conversión puede funcionar con valores de texto. Value Suggest busca que la cadena de texto coincida con un formato de URL (por ejemplo, «https://creativecommons.org/licenses/by/4.0/»). Si tus valores están en formato URI, Value Suggest buscará que coincida bien el valor URI o bien la cadena de texto de la etiqueta.

Para ello, selecciona los recursos deseados y edítalos por lotes. Busca el botón «Convertir tipo de datos» cerca de la parte inferior del formulario, en la sección «Valores». Selecciona la propiedad (por ejemplo, «Derechos» en Dublin Core) y, a continuación, elige el vocabulario de Value Suggest en el menú desplegable «Tipo de datos» (por ejemplo, Creative Commons o RightsStatements). 

![La pantalla de edición por lotes mostrando la opción «Convertir tipo de datos» desplegada, con la propiedad «Derechos» en la primera selección y «Creative Commons» en la segunda selección.](../modules/modulesfiles/ValSug-BatchConvert.png)

Al convertir un valor existente a un tipo de datos de Value Suggest, **la etiqueta estructurada no se importará** del vocabulario de origen a tus campos de metadatos. Si utilizas URI, se conservarán tus etiquetas existentes; si los campos de etiqueta están vacíos, permanecerán así. Si utilizas valores de texto, se conservará el URI y se convertirá en un URI, pero el campo de etiqueta quedará vacío.

Puede comprobar si la conversión del tipo de datos se ha realizado correctamente al consultar el elemento en la interfaz de administración. El valor original, ya sea texto (sin enlace) o URI (enlace con un icono de sitio web externo a la derecha), debería aparecer ahora como un enlace sin icono. 

Recomendamos comprobar que la conversión se ha realizado correctamente entrando en el modo de edición de los recursos una vez finalizado el proceso y verificando que, al hacer clic en el valor, se muestra el menú desplegable «Sugerencias de valores» correcto. En ese momento, podrá seleccionar la etiqueta adecuada proporcionada por el vocabulario. 

## Sugerencias internas

Este módulo ofrece la posibilidad de sugerir valores almacenados actualmente en tu instalación de Omeka, es decir, aquellos que un recurso ya tiene en una propiedad:

- Omeka: Propiedad (valores de la misma propiedad, por ejemplo, `dcterms:creator`)
- Omeka: Propiedad / Plantilla de recurso (valores de la misma propiedad que están siendo utilizados por elementos que comparten la misma plantilla de recurso, por ejemplo, «Recurso base»)
- Omeka: Propiedad / Clase de recurso (valores de la misma propiedad que están siendo utilizados por elementos que comparten la misma clase, por ejemplo, `dctype:StillImage`).

![Captura de pantalla del campo «Editor» utilizándose para sugerir varias opciones de otros elementos que comienzan por «Glasg».](modulesfiles/ValSug-OmekaProperty.png)

## Configuración

Este módulo tiene un campo en su pantalla de configuración, que solo es necesario rellenar si utilizas los servicios de [GeoNames](https://www.geonames.org/){target=_blank}. 

![La página de configuración del módulo ValueSuggest, con un campo para el «nombre de usuario de GeoNames».](modulesfiles/ValSug-config.png)

[GeoNames](https://www.geonames.org/){target=_blank} limita el número de búsquedas que puede realizar cada nombre de usuario. Te recomendamos que configures tu propio nombre de usuario de GeoNames para el tipo de datos «GeoNames: la base de datos geográfica de GeoNames»; sin él, es posible que en ocasiones dejen de aparecer sus sugerencias.

1. Crea una cuenta gratuita en [GeoNames](https://www.geonames.org/){target=_blank}.
2. En la página «Módulos», haz clic en «Configurar» junto a «Value Suggest», introduce tu nombre de usuario en el campo «Nombre de usuario de GeoNames» y haz clic en «Enviar».

## Vocabularios disponibles

Este módulo incluye los siguientes vocabularios:

- Creative Commons
- Dublin Core
- Gemeinsame Normdaten (GND)
- GeoNames (Ten en cuenta que [te recomendamos crear una cuenta en GeoNames](#configuración) para utilizar este servicio)
- Los vocabularios del Getty
- Homosaurus
- IdRef
- Servicio de datos enlazados de la Biblioteca del Congreso
- Nomenclatura
- Nuovo Soggettario
- Servicios de metadatos de OCLC
- ORCID (Identificador abierto de investigadores y colaboradores)
- Vocabularios controlados de PBCore
- PACTOLS de Frantiq
- PeriodO
- Vocabularios de valores de la RDA
- RightsStatements.org
- Registro de Organizaciones de Investigación (ROR)
- Tesauros del patrimonio cultural de España
- UNESCO
- Vocabularios del Ministerio de Cultura
- Tesauro de la Universitat de Barcelona (THUB).

Ten en cuenta que [los vocabularios de NDE Termennetwerk ya están disponibles como un módulo independiente](ndetermennetwerk.md). Dicho módulo requiere que Value Suggest esté instalado y activo.

!!! nota
  Algunos vocabularios aparecen en varios idiomas en la lista siguiente: por ejemplo, «Homosaurus» (en inglés) aparece por separado de la traducción al neerlandés de «Homosaurus» que se encuentra en el [módulo NDE Termennetwerk](ndetermennetwerk.md). Busca en la lista y consulta los servicios para ver qué idiomas admiten. Hemos indicado aquí los idiomas de los servicios que ofrecen principalmente un idioma (distinto del inglés).

### [Creative Commons (CC)](https://creativecommons.org/share-your-work/cclicenses/)

- Ofrece una forma estandarizada de conceder al público permiso para utilizar sus obras creativas al amparo de la ley de derechos de autor.

### [Dublin Core (Términos de metadatos DCMI)](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/){target=_blank}

- Clases
- Elementos
- Términos
- Tipos.

### [Gemeinsame Normdatei (GND)](http://lobid.org/gnd){target=_blank} (`de`)

- El GND contiene entradas estandarizadas para personas, entidades, congresos, áreas geográficas, palabras clave y títulos de obras.

### [GeoNames](http://www.geonames.org/){target=_blank}

- La base de datos geográfica GeoNames (véase [Configuración](#configuration))
- Características de GeoNames.

### [Los vocabularios del Getty](https://www.getty.edu/research/tools/vocabularies/index.html){target=_blank}

- El Tesauro de Arte y Arquitectura (AAT)
- El Tesauro de Nombres Geográficos del Getty (TGN)
- La Lista Unificada de Nombres de Artistas (ULAN)
- Autoridad de Nombres de Objetos Culturales (CONA)
- Autoridad Iconográfica del Getty (IA).

### [Homosaurus](http://homosaurus.org/){target=_blank}

- Vocabulario de datos enlazados de Homosaurus.org.

### [IdRef](https://www.idref.fr/){target=_blank} (`fr`)

- Base de datos nacional francesa de identificadores para la investigación (todos los repositorios)
- Nombres de personas
- Colectividades (corporaciones)
- Congresos
- Encabezamientos de materia (todos)
- Términos de materia [RAMEAU](https://rameau.bnf.fr){target=_blank} (Répertoire d’autorité-matière encyclopédique et alphabétique unifié, o Lista unificada enciclopédica y alfabética de autoridades de materia)
- Términos de materia [F-MeSH](http://mesh.inserm.fr/FrenchMesh){target=_blank} (versión francesa de los términos de materia médicos)
- Nombres geográficos
- Apellidos
- Títulos
- Autores-Títulos
- Marcas registradas
- PPN (identificador único utilizado para cualquier elemento de toda la base de datos)
- Bibliotecas (RCR: Répertoire des centres de ressources).

### [Servicio de datos enlazados de la Biblioteca del Congreso](http://id.loc.gov/){target=_blank}

- Todos
- Términos de materia
- Fichero de autoridad de nombres (LCNAF)
- Clasificación
- Términos de materia infantiles
- Términos de género/forma (LCGFT)
- Tesauro de soportes de interpretación musical
- Términos de grupos demográficos
- Tesauro de materiales gráficos
- Tesauro etnográfico de la AFS
- Organizaciones de patrimonio cultural
- Idiomas ISO 639-1
- Idiomas ISO 639-2
- Idiomas ISO 639-5
- Países MARC
- Áreas geográficas MARC
- Idiomas MARC
- Reladores MARC
- Catalogación de materiales raros de la Biblioteca del Congreso.

### [Nomenclatura para la catalogación museística](https://page.nomenclature.info/apropos-about.app?lang=en){target=_blank}

- Todo
- Categoría 01: Objetos del entorno construido
- Categoría 02: Mobiliario
- Categoría 03: Objetos personales
- Categoría 04: Herramientas y equipos para materiales
- Categoría 05: Herramientas y equipos para ciencia y tecnología
- Categoría 06: Herramientas y equipos para la comunicación
- Categoría 07: Objetos de distribución y transporte
- Categoría 08: Objetos de comunicación
- Categoría 09: Objetos recreativos
- Categoría 10: Objetos inclasificables.

### [Nuevo Sujetario](https://thes.bncf.firenze.sbn.it/){target=_blank} (`it`)

- Agentes: Organismos
- Agentes: Organizaciones
- Agentes: Personas y grupos
- Acciones: Actividades
- Acciones: Disciplinas
- Acciones: Procesos
- Cosas: Formas
- Cosas: Materia
- Cosas: Objetos
- Cosas: Espacio
- Cosas: Instrumentos
- Cosas: Estructuras
- Tiempo.

### [Servicios de metadatos de OCLC](https://www.oclc.org/en/services/a-z.html/:F2664:/){target=_blank}

- El Fichero de Autoridad Internacional Virtual (VIAF)
- Aplicación facetada de terminologías temáticas (FAST).

### [ORCID (Identificador abierto de investigadores y colaboradores)](https://info.orcid.org/){target=_blank}

- ORCID. Búsqueda por nombre o introduciendo un número ORCID y seleccionando el nombre en el menú desplegable.

### [Vocabularios controlados de PBCore](https://pbcore.org/pbcore-controlled-vocabularies)

- pbcoreAssetType
- @dateType
- @titleType
- @descriptionType
- pbcoreRelationType
- instantiationRelationType
- creatorRole y contributorRole
- publisherRole
- instantiationPhysical: Audio
- instantiationPhysical: Película
- instantiationPhysical: Vídeo
- instantiationMediaType
- instantiationGenerations.

### [PACTOLS de Frantiq](https://pactols.frantiq.fr/){target=_blank} (`fr`)
 
- El tesauro PACTOLS completo
- Solo el grupo temático.

### [PeriodO](http://perio.do/en/){target=_blank}

- Un nomenclátor de definiciones de períodos para vincular y visualizar datos.

### [Vocabularios de valores RDA](http://www.rdaregistry.info/termList/){target=_blank}

#### Vocabularios de valores de referencia de la RDA

- Designación de la relación de aspecto
- Formato bibliográfico
- Norma de radiodifusión
- Unidad de extensión del soporte
- Tipo de soporte
- Tipo de datos cartográficos
- Contenido de color
- Configuración de los canales de reproducción
- Tipo de contenido
- Título colectivo convencional
- Tipo de archivo
- Tamaño de fuente
- Forma de notación musical
- Forma del movimiento notado
- Forma de notación táctil
- Formato de la música notada
- Frecuencia
- Generación
- Altura del surco de un cilindro analógico
- Ancho del surco de un disco analógico
- Contenido ilustrativo
- Maquetación
- Material
- Tipo de soporte
- Modo de publicación
- Polaridad
- Formato de presentación
- Método de producción
- Soporte de grabación
- Designación de la relación de reducción
- Codificación regional
- Designación de escala
- Contenido sonoro
- Características especiales de reproducción
- Estado de identificación
- Términos
- Configuración de pistas
- Tipo de grabación
- Formato de vídeo.

#### Vocabularios de valores locales de RDA

- Género.

#### Vocabularios de valores del marco RDA/ONIX

- Carácter
- Modo de extensión
- Requisito de extensión
- Finalización de la extensión
- Formato de alojamiento
- Dimensionalidad de la imagen
- Movimiento de la imagen
- Interacción
- Herramienta de intermediación
- Modo de revisión
- Requisito de revisión
- Finalización de la revisión
- Modo sensorial
- Formato del soporte de almacenamiento.

### [RightsStatements.org](https://rightsstatements.org/){target=_blank}

- Declaraciones de derechos estandarizadas para instituciones del patrimonio cultural que pueden utilizarse para comunicar al público la situación de los derechos de autor y la reutilización de los objetos digitales.

### [Registro de Organizaciones de Investigación (ROR)](https://ror.org/){target=_blank}

- El Registro de Organizaciones de Investigación (ROR) es un registro global, gestionado por la comunidad, de identificadores abiertos y persistentes para organizaciones de investigación y financiación.

### [Tesauros del patrimonio cultural de España](http://tesauros.mecd.es/tesauros){target=_blank} (`es`)

- Diccionario de bienes culturales
- Diccionario de materias
- Diccionario de técnicas
- Diccionario de contextos culturales
- Diccionario geográfico
- Diccionario de toponimia histórica
- Diccionario de cerámica
- Diccionario de numismática
- Diccionario de mobiliario.

### [UNESCO](http://skos.um.es/){target=_blank} (`es`)

- Tesauro
- Nomenclatura de ciencia y tecnología
- Biblioteca digital Floridablanca.

### [Los vocabularios del Ministerio de Cultura](http://data.culture.fr/thesaurus/){target=_blank} (`fr`)

- Categorías técnicas y ámbitos - Inventario/MH
- Ámbitos archivísticos para la indexación de circulares
- Estado de conservación del patrimonio mueble - Inventario/MH
- Inscripciones, marcas, emblemas y punzones - Inventario/MH
- Lista de autoridad «Acciones» para la indexación de los archivos locales
- Lista de autoridad «Contexto histórico» para la indexación de los archivos locales
- Lista de autoridad «Tipología documental» para la indexación de los archivos locales
- Lista de autoridades «Autores» - Joconde
- Lista de autoridades «Ámbitos» - Joconde
- Lista de autoridades «Descubrimiento» - Joconde
- Lista de autoridades «Denominación» - Joconde
- Lista de autoridades «Génesis» - Joconde
- Lista de autoridades: Inscripciones - Joconde
- Lista de autoridades: Lugares - Joconde
- Lista de autoridades: Localización - Joconde
- Lista de autoridades: Periodos - Joconde
- Lista de autoridades: Representación - Joconde
- Lista de autoridades: Fuentes de la representación - La Gioconda
- Lista de autoridades: Técnicas – La Gioconda
- Lista de autoridades: Uso - La Gioconda
- Lista de autoridades: Escuelas - La Gioconda
- Lista de autoridades: Épocas - La Gioconda
- Material de la cubierta - Inventario/MH
- Material de la obra gruesa y ejecución - Inventario/MH
- Materiales y técnicas del patrimonio mueble - Inventario/MH
- Nomenclaturas HADOC
- Referencial de comunicabilidad de los archivos públicos
- Etapa de creación de los objetos muebles - Inventario/MH
- Régimen de propiedad de los bienes culturales - Inventario/MH
- Técnicas fotográficas
- Tesauro de designación de objetos muebles
- Tesauro de la designación de obras arquitectónicas y espacios acondicionados
- Tesauro temático para la indexación de los archivos locales
- Tipo de cubierta - Inventario/MH
- Tipo de protección MH - Inventario/MH
- Vocabulario de las actividades de las entidades productoras de archivos
- Vocabulario de las alteraciones
- Vocabulario de los ámbitos de actuación u objetos de las entidades productoras de archivos
- Vocabulario de técnicas fotográficas.

### [Tesauro de la Universidad de Barcelona (THUB)](https://vocabularis.crai.ub.edu/ca/thub){target=_blank} (`es`)
 
- Tesauro de la Universidad de Barcelona (THUB).

## Solicitar más vocabularios

Puedes solicitar que se añadan nuevos vocabularios a este módulo. Ponte en contacto con el equipo de Omeka en [el repositorio de GitHub dedicado al módulo](https://github.com/omeka-s-modules/ValueSuggest){target=_blank}, creando una incidencia y compartiendo los vocabularios que te gustaría que se añadieran. 

Quizá te interese utilizar o crear una bifurcación de [el módulo NDE Termennetwerk](https://github.com/omeka-s-modules/NdeTermennetwerk/){target=_blank}, que es una bifurcación de este módulo diseñada específicamente para proporcionar [términos de la Red Neerlandesa del Patrimonio Digital](https://termennetwerk.netwerkdigitaalerfgoed.nl/en){target=_blank}. 
