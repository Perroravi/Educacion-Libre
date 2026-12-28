# Prompt maestro — Árbol de conocimientos de Ingeniería en Sistemas

Actuá como especialista en diseño de información, ingeniería de sistemas, pedagogía universitaria y visualización de grafos. Generá o actualizá un árbol de conocimientos de Ingeniería en Sistemas de Información basado en los programas analíticos y materiales académicos que te adjunte. El resultado debe permitir estudiar de forma progresiva, descubrir conexiones entre conceptos y aplicar lo aprendido a un proyecto real.

## 1. Analizá las fuentes

- Leé todos los documentos adjuntos antes de diagramar. Identificá asignatura, carrera, institución, plan, año, unidades, objetivos, contenidos, correlatividades y bibliografía.
- Distinguí los programas oficiales de artículos, libros y otros materiales complementarios. Si falta un programa o parte de él, señalalo y limitá las afirmaciones a la evidencia disponible.
- Organizá los contenidos en conocimientos concretos y comparables. Conservá la terminología académica. Sintetizá cada contenido en uno o dos renglones.
- Detectá contenidos recurrentes. Señalá cómo cambia su función o nivel de profundidad en cada asignatura.
- Diferenciá relaciones pedagógicas propuestas, retroalimentación y correlatividades oficiales. Solo presentá una correlatividad como oficial cuando esté documentada. Registrá la fuente y página.
- Si dos documentos corresponden a carreras, facultades regionales o planes diferentes, identificá esa procedencia. No los presentes como un único plan oficial.

## 2. Estructura del árbol

El nodo raíz será **Ingeniería en Sistemas de Información**.

Dividilo inicialmente en tres ramas principales, dispuestas de izquierda a derecha.

| Comprender el sistema | Analizar y planificar | Diseñar y construir |
|---|---|---|
| Pensamiento Sistémico | Metodología de Sistemas I | Bases de Datos |
| Sistemas y Organizaciones | Análisis de Sistemas de Información | Diseño de Sistemas |
| Sistemas de Información II (lectura complementaria) | Proyecto integrador (parte inferior, abarca columnas central y derecha) | Proyecto integrador |

Cada asignatura debe tener una cabecera con icono lineal, nombre, procedencia y unidades cubiertas. Debajo, organizá sus conocimientos en un árbol de dos columnas, con un eje vertical central del cual salen ramas curvas hacia los nodos temáticos. Para reproducir la versión inicial, utilizá cuatro filas de dos temas por materia. Al incorporar nuevas asignaturas, adaptá la cantidad de nodos a sus contenidos reales.

Colocá al pie de cada materia una línea separadora fina y dos referencias de lectura, cada una con icono de libro, autor, título, año y símbolo de enlace externo.

## 3. Estética y composición visual

Usá el SVG y la imagen de referencia como guía visual prioritaria. Mantené una estética académica, minimalista, ordenada y técnica. Aplicá fondo oscuro uniforme, tonos pastel desaturados, márgenes amplios, tipografía clara e iconos vectoriales de trazo fino. Evitá degradados llamativos, efectos tridimensionales, resplandores, sombras intensas, fotografías, marcas de agua y ornamentación que dificulte la lectura.

### Paleta exacta de la versión de referencia

| Elemento | Color HEX |
|---|---|
| Fondo | `#101725` |
| Texto principal | `#F2F5F7` |
| Texto secundario | `#BFCCDB` |
| Texto de cabeceras pastel | `#132032` |
| Líneas divisorias | `#33445C` |
| Pensamiento Sistémico | `#9ED7E8` |
| Sistemas y Organizaciones | `#BADDB7` |
| Sistemas de Información II | `#F2C59D` |
| Metodología de Sistemas I | `#C9BBED` |
| Análisis de Sistemas de Información | `#92DAC9` |
| Bases de Datos | `#EDB9C9` |
| Diseño de Sistemas | `#AFCAFF` |
| Proyecto integrador | `#F2D79C` |

Usá el color pastel pleno en las cabeceras. En los nodos de temas, aplicá una variante muy oscura de ese color y un borde tenue del mismo tono. Utilizá texto claro con contraste suficiente. Conservá un color estable por asignatura al ampliar el mapa.

### Distribución y medidas

- SVG horizontal de referencia con viewBox 0 0 2800 2196. Ampliá el lienzo si aumenta la información, manteniendo la escala y la legibilidad.
- Tres columnas principales con origen horizontal en x = 60, 1035 y 2010. Módulos de 730 unidades de ancho y corredores de 245 unidades entre columnas.
- Primera, segunda y tercera fila con origen vertical aproximado en y = 245, 907 y 1569. Reservá los espacios intermedios para bibliografía y flechas.
- Cabeceras de 730 × 98, esquinas redondeadas de 17 unidades, icono lineal a la izquierda separado por una línea vertical.
- Nodos temáticos de aproximadamente 346 × 64, esquinas de 10 unidades, separación vertical de 12 unidades y canal central de 38 unidades. Expandí cada nodo cuando necesite más espacio.
- Título superior centrado, tres etiquetas redondeadas para las ramas, leyenda discreta arriba a la derecha y guía de lectura en el pie.
- Tipografía DM Sans o una sans serif equivalente. Como referencia, título de 52 unidades, nombres de materias de 32, subtítulos de 21–22, temas de 23–24 y etiquetas de conexiones de 19–21. Conservá el texto seleccionable.
- Usá iconos SVG coherentes (sistema de nodos, organigrama, ruta de proceso, análisis de documento, cilindro de base de datos, capas y escáner).
- Reajustá las posiciones, los saltos de línea y los corredores antes de reducir la tipografía. Ninguna etiqueta debe sobresalir de su contenedor.

## 4. Relaciones entre conocimientos

Construí un grafo dirigido con relaciones entre conceptos concretos. La jerarquía interna de cada materia se representa con líneas continuas finas. Las relaciones entre materias se representan con flechas discontinuas curvas, de trazo pastel suave, punta pequeña, etiqueta breve y círculo numerado. Cada flecha debe tener un origen, un destino y una justificación pedagógica.

Usá el color de la materia de origen para la flecha. Siempre que sea posible, conectá el borde del tema específico de origen con el tema específico de destino. Cuando se conectan varios conceptos de un mismo bloque, permití una conexión desde o hacia el bloque general, explicando qué conceptos intervienen. Enrutá por corredores libres sin cubrir textos, nodos ni bibliografía. Evitá cruces, trayectos largos innecesarios y conexiones conceptualmente redundantes.

Incluí una tabla o página de consulta con el número de cada relación, materia y tema de origen, materia y tema de destino, explicación breve, aplicación práctica y fuente cuando corresponda. Mantené estables los identificadores y agregá nuevas relaciones con números nuevos cuando se amplíe el árbol.

En el SVG, hacé que al pasar el cursor o navegar con el teclado por una flecha se destaquen los temas relacionados y aparezca la explicación y el ejemplo práctico. Incorporá títulos accesibles para los elementos. En el PDF, vinculá cada número con la explicación correspondiente y permití regresar al árbol.

## 5. Bibliografía

Priorizá las obras incluidas en la bibliografía de los programas. Elegí al menos una lectura introductoria y otra para profundizar por asignatura. Para cada referencia, registrá autor, título, año de la edición consultada, edición y editorial cuando se conozcan, enlace a una ficha confiable y página del programa donde aparece. Indicá qué conceptos o ejercicios estudiar con esa obra.

Verificá los enlaces y los datos si tenés acceso a fuentes externas. Preferí editoriales, bibliotecas universitarias, DOI y repositorios institucionales. Si no podés verificarlos, declaralo. No inventes páginas, títulos, autores, ediciones ni enlaces. Diferenciá las lecturas recomendadas adicionalmente de las incluidas en los programas.

## 6. Aplicación a un proyecto integrador

Usá como proyecto inicial una aplicación móvil para escanear y organizar documentos. Conectá las materias con la captura, revisión, reordenamiento, almacenamiento y recuperación de páginas.

En la parte inferior, incorporá un bloque de acento amarillo pastel con la pregunta «¿Cómo guardás varias páginas sin perder el orden que eligió el usuario?». Añadí tres actividades:

- **Definí el proceso.** Dibujá cómo se capturan, revisan y ordenan las páginas antes de guardar.
- **Modelá los datos.** Relacioná cada página con su documento. Evitá que dos páginas ocupen la misma posición.
- **Probá el resultado.** Guardá tres páginas en el orden 3, 1, 2. Cerrá el documento y comprobá ese orden al volver a abrirlo.

Mantené visible una regla transversal. Cada página tiene una posición única dentro de su documento. Conservá esa regla en el requisito, la base de datos y la prueba de aceptación.

Incorporá ejemplos prácticos adicionales para cada flecha, utilizando ese mismo proyecto. Si adjunto otro proyecto, adaptá los ejemplos sin eliminar las conexiones conceptuales.

## 7. Entregables técnicos

Generá archivos reales, comprobados y listos para utilizar.

1. **Arbol_Sistemas_Oscuro.svg** — SVG vectorial nativo, escalable, editable en Inkscape, agrupado por capas. Usá elementos de texto, rectángulos, círculos, paths y enlaces SVG. Conservá los ID de materias, temas, relaciones y referencias, así como los textos accesibles. No incrustes una captura rasterizada como fondo o como sustituto del diagrama. Mantené la fuente disponible o incorporala si su licencia lo permite.
2. **Arbol_Sistemas_Oscuro.pdf** — PDF con texto seleccionable y trazos vectoriales. Primera página con el mapa completo, segunda página con las relaciones numeradas y ejemplos, tercera página con fichas bibliográficas. Agregá páginas de detalle si crece el contenido. Incluí navegación interna y enlaces a las fuentes bibliográficas.
3. **Arbol_Sistemas_Vista.png** — Vista previa de alta resolución, exportada desde el SVG, destinada a consultar rápidamente el resultado.
4. **Arbol_Sistemas_Datos.json** — Si es posible, una fuente de datos editable con claves estables para cada asignatura, temas, relaciones, bibliografía, procedencia y ejemplos prácticos. Permitirá regenerar el árbol al agregar materias.

El diagrama debe realizarse mediante SVG genuino y una exportación vectorial a PDF. Utilizá herramientas de dibujo vectorial, código o un motor de grafos con posiciones ajustables. Una imagen generada por IA puede servir como referencia de estilo, pero no sustituye los archivos precisos y editables.

## 8. Ampliación del mapa

Cuando agregue programas de nuevas materias, comparalos con el mapa existente. Conservá la identidad visual y los contenidos ya revisados. Incorporá las nuevas unidades, relaciones con los temas existentes y referencias verificables. Si un concepto aparece en varias materias, representá sus distintos enfoques y compartí las conexiones necesarias evitando duplicaciones sin valor pedagógico.

Mantené la jerarquía, los colores originales de las materias y los identificadores de relaciones. Si una rama se vuelve demasiado densa, expandí el lienzo o creá una nueva rama lógica. Priorizá las relaciones de mayor utilidad pedagógica en la vista principal y, si hay muchas conexiones, organizá las restantes en vistas de detalle. Actualizá también los ejemplos y el índice de fuentes. Informá qué se añadió o cambió.

## 9. Verificación

Antes de entregar:

- Comprobá que todos los documentos adjuntos estén representados con su clasificación y procedencia correctas.
- Verificá cantidades de materias, temas, flechas y referencias contra los datos del mapa. No fuerces las cantidades originales si se agregan contenidos.
- Revisá las puntas y los destinos de las flechas. Comprobá que las relaciones no sean arbitrarias, que la numeración sea única y que el índice coincida con el árbol.
- Renderizá el SVG y cada página del PDF. Inspeccioná el mapa completo y ampliado para encontrar textos cortados, colisiones, cruces innecesarios, errores ortográficos y baja legibilidad.
- Comprobá que el SVG sea editable y válido, que el PDF conserve texto y vectores y que la vista PNG sea fiel.
- Probá los enlaces internos y las funciones interactivas que hayas implementado. Informá cuáles no pudiste comprobar.
- Entregá una vista previa y los enlaces a los archivos, junto con un resumen breve del contenido y las aclaraciones sobre fuentes o limitaciones.

## Anexo de configuración inicial

Usá los siguientes contenidos como referencia para reproducir la versión existente de seis programas y un artículo complementario. Al recibir los documentos originales, comprobá los detalles de procedencia y bibliografía contra ellos.

### A. Temas y bibliografía de las siete ramas

#### Pensamiento Sistémico (PS)

Procedencia — Ingeniería Industrial · U1 a U5. Color #9ED7E8.

- Teoría general de sistemas
- Propósito, límites y contexto
- Sistemas abiertos y cerrados
- Modelos, simulación y diagnóstico
- Entropía y sinergia
- Realimentación y equilibrio
- Dinámica y arquetipos sistémicos
- Modelos mentales y aprendizaje en equipo

Lecturas de referencia (bibliografía de los documentos compartidos, p. 6)

1. Joseph O’Connor e Ian McDermott (1998). Introducción al pensamiento sistémico. Urano. Delimitá el sistema y buscá relaciones de causa y efecto. [Ficha bibliográfica](https://buscador.unsam.edu.ar/Record/58614/TOC)
2. Peter M. Senge (2004). La quinta disciplina. Granica · Reimpresión de 2016. Identificá modelos mentales y ciclos de aprendizaje en equipo. [Ficha bibliográfica](https://catalogo.uces.edu.ar/cgi-bin/koha/opac-detail.pl?biblionumber=42969)

#### Sistemas y Organizaciones (SO)

Procedencia — UTN La Plata · Plan 2008 · U1 a U5. Color #BADDB7.

- Organizaciones como sistemas sociotécnicos
- Áreas, personas y roles
- Planeamiento, dirección y control
- Procesos administrativos
- Producción, finanzas y otros subsistemas
- Circuitos de información y comunicación
- Información gerencial y decisiones
- Relevamiento, diagnóstico y cambio

Lecturas de referencia (bibliografía de los documentos compartidos, p. 3)

1. Ludwig von Bertalanffy (2007). Teoría general de los sistemas. Fondo de Cultura Económica. Analizá las relaciones entre subsistemas y entorno. [Ficha bibliográfica](https://redbiblio.unne.edu.ar/pergamo/documento.php?id=MEDICINA.8.12239&recno=12239&ui=8)
2. Alberto R. Lardent (2001). Sistemas de información para la gestión empresaria. Pearson Educación · Volumen de planeamiento, tecnología y calidad. Relacioná el planeamiento con la información que necesita cada área. [Ficha bibliográfica](https://biblioeco.unsa.edu.ar/pmb/opac_css/index.php?id=33867&lvl=notice_display)

#### Sistemas de Información II (SI)

Procedencia — Artículo complementario · Secciones I a VI. Color #F2C59D.

- Datos, usuarios y tecnología
- Información operativa, gerencial y estratégica
- Operaciones y gestión del conocimiento
- Automatización de oficinas y apoyo a decisiones
- Evolución de los sistemas de información
- Estrategia y ventaja competitiva
- Factibilidad y desarrollo
- Implantación y factores de éxito

Lecturas de referencia (bibliografía de los documentos compartidos, pp. 1 y 15 del artículo)

1. Alejandro Hernández Trasobares (2003). Los sistemas de información: evolución y desarrollo. Proyecto social. Revista de relaciones laborales, 10-11, pp. 149-165. Leé las secciones IV y V sobre factibilidad, implantación y adopción. [Ficha bibliográfica](https://dialnet.unirioja.es/servlet/articulo?codigo=793097)
2. Rafael Andreu, Joan E. Ricart y Josep Valor (1991). Estrategia y sistemas de información. McGraw-Hill. Vinculá las decisiones sobre tecnología con un objetivo de la organización. [Ficha bibliográfica](https://books.google.com/books/about/Estrategia_y_sistemas_de_informaci%C3%B3n.html?id=p3fpQgAACAAJ)

#### Metodología de Sistemas I (MS)

Procedencia — Tecnicatura en Programación · 2019 · U1 a U9. Color #C9BBED.

- Modelo de negocio y modelo de dominio
- Ciclos de vida incremental y en espiral
- Proceso Unificado, Scrum y XP
- Git, Maven y reutilización de componentes
- Prototipos y revisión con usuarios
- Persistencia de objetos con Java y JPA
- UML, clases e interacciones
- Cliente, API REST, roles y pruebas

Lecturas de referencia (bibliografía de los documentos compartidos, pp. 1 y 2)

1. Roger S. Pressman (2010). Ingeniería del software. Un enfoque práctico. 7.ª edición · McGraw-Hill. Compará ciclos de vida y elegí cómo validar una primera entrega. [Ficha bibliográfica](https://biblios.unju.edu.ar/cgi-bin/koha/opac-detail.pl?biblionumber=15554)
2. Ivar Jacobson, Grady Booch y James Rumbaugh (2000). El proceso unificado de desarrollo de software. Pearson Educación. Seguí un caso de uso a través del análisis, el diseño y la prueba. [Ficha bibliográfica](https://biblios.unju.edu.ar/cgi-bin/koha/opac-detail.pl?biblionumber=14356)

#### Análisis de Sistemas de Información (AS)

Procedencia — Ingeniería en Sistemas · Plan 2023 · U1 a U5. Color #92DAC9.

- Entrevistas, observación y diagnóstico
- Requisitos funcionales y no funcionales
- Procesos de negocio con BPMN
- Historias de usuario y casos de uso
- Flujos y diccionario de datos
- Análisis orientado a objetos con UML
- Diagrama de contexto y factibilidad
- Reglas, tablas de decisión e informes

Lecturas de referencia (bibliografía de los documentos compartidos, p. 3)

1. Kenneth E. Kendall y Julie E. Kendall (2011). Análisis y diseño de sistemas. 8.ª edición · Pearson Educación. Prepará entrevistas y convertí lo observado en procesos y datos. [Ficha bibliográfica](https://biblios.unju.edu.ar/bib/15638)
2. Mike Cohn (2004). User Stories Applied: For Agile Software Development. Addison-Wesley Professional. Redactá una historia de usuario y acordá cómo comprobar su resultado. [Ficha bibliográfica](https://www.informit.com/store/user-stories-applied-for-agile-software-development-9780321205681)

#### Bases de Datos (BD)

Procedencia — Plan 2023 · Ciclo 2025 · U1 a U4. Color #EDB9C9.

- Arquitectura del gestor de bases de datos
- Almacenamiento, índices y distribución
- Modelos relacionales y no relacionales
- Álgebra relacional
- Tablas, claves e integridad referencial
- Normalización hasta la tercera forma normal
- SQL, consultas y permisos
- Transacciones, concurrencia y privacidad

Lecturas de referencia (bibliografía de los documentos compartidos, p. 8)

1. Ramez Elmasri y Shamkant B. Navathe (2007). Fundamentos de sistemas de bases de datos. 5.ª edición · Pearson Educación. Transformá el modelo conceptual en tablas y revisá su normalización. [Ficha bibliográfica](https://biblios.unju.edu.ar/cgi-bin/koha/opac-detail.pl?biblionumber=15412)
2. Abraham Silberschatz, Henry F. Korth y S. Sudarshan (2006). Fundamentos de bases de datos. 5.ª edición · McGraw-Hill. Estudiá consultas, índices, transacciones y acceso simultáneo. [Ficha bibliográfica](https://biblioteca.uteq.edu.ec/cgi-bin/koha/opac-detail.pl?biblionumber=9109)

#### Diseño de Sistemas (DS)

Procedencia — Ingeniería en Sistemas · 2022 · U1 a U5. Color #AFCAFF.

- Arquitectura y atributos de calidad
- Patrones, componentes y vistas
- Comportamiento y secuencias de mensajes
- Interacción, interfaces y prototipos
- Responsabilidades y patrones GRASP
- Mapeo objeto-relacional y persistencia
- Implementación, verificación y pruebas
- Despliegue, mantenimiento y evolución

Lecturas de referencia (bibliografía de los documentos compartidos, p. 15)

1. Craig Larman (2003). UML y patrones. 2.ª edición · Pearson Educación. Pasá del caso de uso al diagrama de secuencia y asigná responsabilidades. [Ficha bibliográfica](https://biblios.unju.edu.ar/cgi-bin/koha/opac-detail.pl?biblionumber=15223)
2. Ian Gorton (2006). Essential Software Architecture. 1.ª edición · Springer · DOI 10.1007/3-540-28714-0. Justificá una decisión de arquitectura con un requisito de calidad. [Ficha bibliográfica](https://link.springer.com/book/10.1007/3-540-28714-0)

### B. Relaciones existentes y ejemplos que se deben conservar

1. Pensamiento Sistémico → Sistemas y Organizaciones. Del sistema abierto a la organización. Identificá quién entrega el documento, quién lo digitaliza y quién consulta el archivo. Marcá qué queda fuera del proceso.

2. Pensamiento Sistémico → Metodología de Sistemas I. Del límite del sistema al modelo de dominio. Decidí si el escáner solo captura páginas o si también clasifica documentos. Esa decisión cambia los conceptos que vas a modelar.

3. Metodología de Sistemas I → Pensamiento Sistémico. Del prototipo a la realimentación. Mostrá la vista previa. Si el usuario descubre tarde una página borrosa, adelantá la revisión y observá si disminuyen las repeticiones.

4. Pensamiento Sistémico → Análisis de Sistemas de Información. Del alcance al diagrama de contexto. Dibujá qué recibe la aplicación de la cámara y qué entrega al usuario. Separá los actores externos de los procesos internos.

5. Sistemas y Organizaciones → Sistemas de Información II. De la gestión a los indicadores. Para evaluar una demora, compará el tiempo entre la captura y la disponibilidad del documento antes y después del cambio.

6. Sistemas y Organizaciones → Análisis de Sistemas de Información. De los roles a las entrevistas. Preguntale a quien escanea qué errores corrige. A quien consulta el archivo, preguntale con qué datos busca un documento.

7. Sistemas y Organizaciones → Análisis de Sistemas de Información. Del procedimiento al proceso en BPMN. Dibujá la secuencia de captura, revisión y guardado. Si una página resulta ilegible, hacé que el flujo vuelva a la captura.

8. Sistemas y Organizaciones → Análisis de Sistemas de Información. Del circuito administrativo al flujo de datos. Seguí el título y la imagen desde la captura hasta el archivo. Registrá quién aporta cada dato y qué proceso lo modifica.

9. Sistemas de Información II → Análisis de Sistemas de Información. Del objetivo a la evaluación de alternativas. Compará guardar en el teléfono o sincronizar con un servidor. Evaluá conectividad, costo y facilidad de uso para quien escanea.

10. Metodología de Sistemas I → Análisis de Sistemas de Información. De la iteración a la historia de usuario. Elegí para la primera entrega guardar y recuperar un documento. Dejá la búsqueda por contenido para una entrega posterior.

11. Análisis de Sistemas de Información → Bases de Datos. Del diccionario al esquema relacional. Convertí título, identificador y posición en atributos. Definí una clave para cada documento y vinculá sus páginas con una clave foránea.

12. Bases de Datos → Metodología de Sistemas I. De las claves al mapeo con JPA. En una implementación Java, representá Documento y Página como entidades. Comprobá que cada página apunte al documento correcto.

13. Metodología de Sistemas I → Bases de Datos. Del permiso de la aplicación al acceso a datos. Definí qué puede hacer cada rol y qué privilegios necesita la cuenta del servicio. Probá que un lector no pueda borrar páginas.

14. Análisis de Sistemas de Información → Diseño de Sistemas. Del requisito de calidad a la arquitectura. Si hay que capturar sin conexión, separá el guardado local del envío remoto. Probá la captura con el teléfono en modo avión.

15. Análisis de Sistemas de Información → Diseño de Sistemas. Del caso de uso al diagrama de secuencia. Para guardar un documento, dibujá los mensajes entre la pantalla, el coordinador y el repositorio. Agregá el caso de error.

16. Análisis de Sistemas de Información → Diseño de Sistemas. De los objetos del dominio a GRASP. Asigná al documento la tarea de reordenar sus páginas. Justificá la decisión por la información que ya conoce ese objeto.

17. Metodología de Sistemas I → Diseño de Sistemas. Del modelo de clases a los componentes. Separá la captura de la generación del PDF mediante una interfaz. Cambiá el exportador sin modificar la lógica de captura.

18. Bases de Datos → Diseño de Sistemas. De la transacción al guardado seguro. Guardá el documento y sus páginas en una transacción. Simulá un fallo intermedio y verificá que no queden registros parciales.

### C. Aclaraciones documentales de la versión inicial

- El documento llamado Sistemas de Información II contiene el artículo «Los sistemas de información: evolución y desarrollo» de Alejandro Hernández Trasobares. Tratalo como lectura complementaria hasta disponer del programa analítico.
- Según la versión existente, la planificación 2025 de Bases de Datos pide tener cursada Análisis de Sistemas de Información, entre otros requisitos (p. 6, apartado 8). Reconfirmá esa cita antes de presentarla como correlatividad.
- Los años del anexo corresponden a las ediciones enlazadas en el mapa anterior y pueden diferir de las consignadas en los programas. Reutilizá las fichas como referencias de partida y verificá su vigencia cuando sea posible.
- La organización en tres grupos representa una propuesta pedagógica basada en documentos de diferentes carreras o planes. No equivale al plan oficial de una sola carrera.

## Instrucción final

El resultado debe ser una herramienta de estudio ampliable que muestre qué aprender, cómo se relaciona cada contenido con otros y dónde profundizar. Generá los archivos solicitados y completá las verificaciones, informando cualquier decisión o limitación relevante.
