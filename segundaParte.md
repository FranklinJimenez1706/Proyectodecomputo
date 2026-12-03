# Página web para el reporte de problemas urbanos – Mérida, Yucatán

## Descripción general de la solución

La solución propuesta consiste en el desarrollo de una página web para el reporte de problemas urbanos, diseñada para facilitar la comunicación entre los ciudadanos y las dependencias gubernamentales encargadas del mantenimiento y atención de la infraestructura pública.

La plataforma permitirá a los ciudadanos reportar incidencias de manera sencilla a través de Internet, proporcionando información relevante como la ubicación del problema, fotografías y una descripción detallada. Además, permitirá consultar el estado de los reportes realizados para dar seguimiento a su atención.

## Problema que resuelve

Actualmente, muchos problemas urbanos como baches, alumbramiento público dañado, cortes de agua o luz no son reportados oportunamente o no existe un mecanismo eficiente para que los ciudadanos conozcan el seguimiento de sus solicitudes.

La página web busca resolver esta situación proporcionando un medio digital centralizado donde los ciudadanos puedan registrar incidencias y las autoridades puedan administrar y actualizar la información relacionada con su atención.

De esta manera, se promueve una comunicación más eficiente entre la ciudadanía y las instituciones responsables, mejorando el control y seguimiento de los reportes.

## Requerimientos no funcionales

| Código | Categoría | Requerimiento |
|--------|-----------|---------------|
| RNF-01 | Seguridad | Las contraseñas se almacenarán cifradas y toda la comunicación entre la aplicación y el servidor usará el protocolo HTTPS (diseñada para transmitir datos de forma privada, confiable y protegida entre un navegador web y un servidor). |
| RNF-02 | Rendimiento | El envío de un reporte con fotografía tardará un máximo de 10 segundos con una conexión móvil 4G. |
| RNF-03 | Usabilidad | Es usable para todo tipo de usuarios, sin necesidad de capacitación. |
| RNF-04 | Disponibilidad | La plataforma estará disponible al menos el 99 % del tiempo cada mes. |
| RNF-05 | Compatibilidad | La aplicación funcionará en dispositivos con Android 10 o superior e iOS 14 o superior. |
| RNF-06 | Accesibilidad | Los textos tendrán un tamaño legible y un contraste de colores adecuado, y los botones principales serán lo bastante grandes para usarse con facilidad en pantalla táctil. |
| RNF-07 | Mantenimiento | El código estará documentado y organizado en módulos, de modo que se puedan agregar nuevas categorías de reporte sin rehacer el sistema. |

## Alcance y limitaciones

**Alcance:** En esta etapa, el sistema incluirá el registro y autenticación de usuarios, la selección de la ubicación en un mapa, la captura de fotografías, el formulario de categorías (baches, alumbrado, falta de agua y cortes de luz), el envío automático del reporte a la dependencia correspondiente, el filtrado de duplicados y la consulta del estatus en "Mis reportes". La aplicación está pensada para la ciudad de Mérida, Yucatán.

**Funciones que no se desarrollarán en esta etapa:** No se desarrollarán el chat con las autoridades, el apoyo o votación de otros vecinos a un reporte y la implementación de la IA para mejorar la calidad de imagen.

**Limitaciones técnicas:** La aplicación requiere conexión a internet y servicio de ubicación (GPS) para funcionar, y la calidad de la fotografía depende de la cámara del dispositivo.

**Limitaciones económicas y de tiempo:** Se utilizarán herramientas gratuitas o de bajo costo, como un servicio de mapas con plan gratuito, y el proyecto deberá desarrollarse dentro del periodo del curso.

**Limitaciones de recursos:** Al no existir un convenio oficial con el gobierno, el envío se realizará a los contactos públicos de cada dependencia, por lo que no se garantiza que el reporte sea atendido.

**Límite de la solución:** El sistema se encarga de reportar y notificar a la autoridad, pero no gestiona ni garantiza la reparación del problema, ya que esta depende de la dependencia de gobierno responsable.

## Módulos principales del sistema

La página web estará organizada en tres módulos principales:

### 1. Módulo de Gestión de Usuarios

Este módulo permitirá administrar el acceso de los usuarios a la plataforma.

Sus funciones principales serán:

- Registro de nuevos usuarios.
- Inicio de sesión.
- Verificación de credenciales.
- Administración de datos del usuario.

### 2. Módulo de Reportes

Es el módulo principal del sistema.

Permite a los ciudadanos:

- Crear reportes.
- Seleccionar la ubicación de la incidencia.
- Adjuntar fotografías.
- Registrar una descripción del problema.
- Consultar reportes enviados.

Asimismo, permite almacenar toda la información relacionada con cada reporte.

### 3. Módulo de Gestión y Seguimiento

Este módulo está destinado a las dependencias gubernamentales responsables.

Sus funciones son:

- Revisar reportes asignados.
- Consultar la información de cada incidencia.
- Actualizar el estado de los reportes.
- Informar avances en la atención de los problemas reportados.

Esto permite que los ciudadanos puedan conocer el progreso de sus solicitudes.

## Cómo los usuarios interactúan con la solución

| Ciudadano | Dependencia de Gobierno |
|-----------|-------------------------|
| Puede:<br>• Registrarse.<br>• Iniciar sesión.<br>• Crear reportes.<br>• Adjuntar fotografías.<br>• Seleccionar ubicaciones.<br>• Consultar el estado de sus reportes.<br>• Recibir avisos de actualización. | Puede:<br>• Revisar reportes asignados.<br>• Consultar información de los reportes.<br>• Actualizar el estado de las incidencias. |

Los ciudadanos registran los reportes y consultan su seguimiento, mientras que las dependencias reciben los reportes y actualizan su estado. Esta comunicación permite centralizar la información, mejorar el control de las incidencias urbanas y facilitar la colaboración entre la ciudadanía y las autoridades responsables.

## Arquitectura

### Frontend (Interfaz web)

Sus principales funciones son:

- Mostrar el formulario para registrar reportes.
- Mostrar el mapa para seleccionar la ubicación.
- Permitir la carga de fotografías.
- Mostrar el historial y estado de los reportes anteriores.

### Backend (Servidor Web)

Es el encargado de procesar toda la información enviada por los usuarios.

Sus principales funciones son:

- Recibir solicitudes del Frontend.
- Validar la información ingresada.
- Gestionar los reportes.
- Verificar la autenticación de los usuarios.
- Guardar la información en la base de datos.

### Base de datos

Almacena toda la información del sistema. La información permanece disponible para consultas futuras y seguimiento de reportes.

Entre los datos almacenados se encuentran:

- Usuarios registrados.
- Reportes enviados.
- Categorías de incidencias.
- Dependencias gubernamentales responsables.

## Organización y priorización de actividades

Para organizar el trabajo se clasificaron las actividades en tres niveles de prioridad: **alta** (sin ellas el sistema no funciona), **media** (mejoran el sistema, pero la versión básica ya funciona sin ellas) y **baja** (detalles de pulido que se realizan si el tiempo lo permite). Además, se ordenaron según su dependencia, es decir, qué actividad debe terminar antes de que otra pueda comenzar.

| N.º | Actividad | Depende de | Prioridad | Inicio | Fin |
|----:|-----------|------------|-----------|--------|-----|
| 1 | Revisar y ajustar los requerimientos | — | Alta | 24 nov | 25 nov |
| 2 | Investigar los correos públicos de las dependencias (CFE, agua, alumbrado y bacheo en Mérida) | 1 | Alta | 24 nov | 27 nov |
| 3 | Diseñar la base de datos | 1 | Alta | 25 nov | 28 nov |
| 4 | Diseñar la interfaz (pantallas) | 1 | Alta | 25 nov | 1 dic |
| 5 | Programar registro e inicio de sesión (RF-01) | 3 | Alta | 30 nov | 4 dic |
| 6 | Programar el mapa y la ubicación (RF-02) | 3, 4 | Alta | 30 nov | 7 dic |
| 7 | Programar la carga de fotografía y el formulario (RF-03, RF-04) | 4, 5 | Alta | 2 dic | 8 dic |
| 8 | Programar el envío por correo y el registro de notificaciones (RF-05, RF-08) | 2, 7 | Alta | 7 dic | 11 dic |
| 9 | Programar "Mis reportes", el cambio de estatus y el rol de administrador (RF-07, RF-09, RF-10) | 5, 8 | Media | 8 dic | 12 dic |
| 10 | Programar el filtrado de reportes duplicados (RF-06) | 6, 7 | Media | 10 dic | 14 dic |
| 11 | Pruebas en navegadores y en celular (RNF-02, RNF-05) | 5 al 10 | Media | 14 dic | 17 dic |
| 12 | Ajustes de accesibilidad y presentación visual (RNF-06) | 4, 11 | Baja | 15 dic | 17 dic |
| 13 | Documentación del código y del proyecto (RNF-07) | Todo el proceso | Media | 24 nov | 18 dic |

**Orden de ejecución:** primero se prepara la base del proyecto, porque antes de programar se necesitan requerimientos claros, los contactos de las dependencias y el diseño de las pantallas. Después se programan las funciones principales siguiendo el recorrido del ciudadano. Luego se desarrollan las funciones que dependen de que ya existan reportes guardados (actividades 9 y 10). Al final se realizan las pruebas, el pulido visual y la documentación final. Las fechas son estimadas y se ajustarán si hay cambios en el calendario del curso.

## Distribución de responsabilidades

Las actividades se repartieron entre los tres integrantes buscando que cada uno tenga una parte técnica y una parte de organización, pruebas o documentación, de manera que todos participen activamente.

| Integrante | Actividades | Qué deberá realizar |
|------------|-------------|---------------------|
| Narváez Jiménez Franklin | 1, 2, 3, 5, 8, 9, 10 | **Parte técnica:** diseñar la base de datos; programar el registro y el inicio de sesión con contraseñas cifradas; programar el envío del reporte por correo electrónico y el registro de notificaciones; programar el filtro de reportes duplicados.<br>**Organización:** coordinar la revisión de requerimientos; investigar los correos públicos de las dependencias; programar "Mis reportes". |
| Medina Molina Isabella | 4, 6, 7, 11, 12, 13 | **Parte técnica:** diseñar las pantallas de la página; programar el mapa con pin arrastrable y ubicación actual; programar la carga de fotografía y el formulario con las categorías; cuidar el tamaño de letra, el contraste y el tamaño de los botones.<br>**Organización:** el cambio de estatus y el rol de administrador; realizar las pruebas; integrar la documentación final del proyecto. |

**Responsabilidades compartidas:** los tres integrantes revisan la ortografía y la redacción del documento final y participan en la presentación del proyecto.

## Conclusión

En este documento se presentó el diseño y la planificación de una página web para reportar problemas de infraestructura urbana en Mérida, Yucatán. Mediante los diagramas de arquitectura, de casos de uso y de flujo se mostró cómo interactúan el ciudadano, el sistema y las dependencias de gobierno.

Además, se organizaron las actividades por prioridad y dependencia, se repartieron las responsabilidades entre los tres integrantes y se justificaron las modificaciones necesarias para evitar contradicciones entre las etapas del proyecto. Con ello, el equipo cuenta con una base clara y realista para iniciar la implementación de la solución.
