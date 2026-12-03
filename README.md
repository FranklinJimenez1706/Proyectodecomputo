Nustro proyecto de Fundamentos de computacion 
Nuestro proyecto en Markdown 

# Proyecto integrador final 
## Fundamentos de Computación

**Equipo:** Isabella Medina Molina y Franklin Jiménez Narváez

---

## Introduccíon

Ante los constantes daños en las calles, las fallas en el alumbrado y los problemas con servicios básicos tales son la luz y el agua, este proyecto busca ofrecer una herramienta digital que facilite la comunicación directa entre los ciudadanos y las autoridades.
Este documento presenta toda la documentacion correspondiente necesaria para el proyecto de una pagina web para reportar a las dependencias de gobierno problemas con la infraestructura publica, cortes de luz y agua.
Para finalizar con una conclusión del proyecto donde se expondrá su importancia del proyecto.

---

## Descripcíon de la problemática

### Descripción de la situación actual: 
Las colonias y fraccionamientos enfrentan un deterioro severo de la infraestructura pública, lo cual se observa en calles y aceras dañadas, postes de luz sin funcionar, cortes constantes de luz y falta de agua.

### Problema principal y necesidad:
El problema es la falta de un canal directo y eficiente para reportar estas fallas, lo que genera la necesidad urgente de contar con una herramienta que permita visibilizar y atender los daños comunitarios con mayor rapidez.

### Causas y consecuencias:

- **Causas**: La ausencia de una plataforma centralizada para realizar reportes, el uso de métodos manuales y la falta de comunicación directa con las autoridades encargadas.

- **Consecuencias**: Que los problemas tarden mucho tiempo en resolverse, que las personas se desanimen al reportar y que el deterioro de la comunidad siga aumentando.

### Proceso actual:
Actualmente, los reportes se hacen de manera desordenada mediante llamadas o quejas informales, lo que dificulta saber la ubicación exacta de la falla y qué oficina de gobierno debe atenderla.

### Justificación de la solución de software:
Una aplicación digital facilitará el proceso al permitir tomar fotos, usar un mapa con la ubicación exacta, enviar la información directo a la dependencia correcta de forma automática y dar seguimiento al estado del reporte, beneficiando tanto a los ciudadanos como a las autoridades.

---

## Objetivo del proyecto

Ayudar a reportar y hacer más visibles los problemas estructurales y/o de servicio en las comunidades mediante la creación de una aplicación en la cual se permita a los usuarios reportar problemas de infraestructura pública, mostrando un mapa de la ciudad, en el cual se pueda seleccionar la ubicación exacta de la falla; tomar una foto del problema y describirlo. 
Ya con el problema identificado, se envía el reporte a los canales oficiales correspondientes del gobierno para su atención y seguimiento.

---

## Identificación de usuarios y necesidades

**1.Ciudadano**

- **1.1 Registro y autenticación:** El ciudadano se registra e inicia sesión en la plataforma para gestionar su participación y acceder a su historial personal de reportes.
- **1.2 Localización de la falla:** Utiliza un mapa interactivo para señalar la ubicación exacta del problema estructural mediante un pin arrastrable o seleccionando el botón de ubicación actual.
- **1.3 Documentación del problema:** Tomar una fotografía directamente con la cámara o la selecciona desde su galería, y completa un formulario especificando la categoría de la problemática (baches, alumbrado, falta de agua o cortes de luz) junto con una descripción detallada del problema.
- **1.4 Envío y seguimiento del reporte:** Enviar el reporte a través de la plataforma y consultar la sección "Mis reportes" para revisar en tiempo real el estatus de sus solicitudes (enviado, en proceso o resuelto).

**2.Dependencia de Gobierno**

- **2.1 Recepción automatizada de avisos:** Recibe notificaciones por correo electrónico de acuerdo con la categoría de la problemática detectada (ejemplo, reportes de electricidad directamente a la CFE).
- **2.2 Gestión y filtrado:** El sistema ayuda a su labor filtrando automáticamente reportes duplicados para evitar la saturación de avisos por una misma falla urbana así se mantiene un registro detallado de las notificaciones enviadas.
- **2.3 Atención y actualización:** Se encarga de atender los reportes de infraestructura pública asignados y actualizar su estatus dentro del flujo de la plataforma.

---

## Requerimientos funcionales

| **Código** | **Requerimiento** | **Resultado esperado** |
| :--- | :--- | :--- |
| RF-01 | **Registro e inicio de sesión:** El sistema permitirá al ciudadano registrarse e iniciar sesión con correo electrónico y contraseña. | El usuario accede a su cuenta y a su historial personal de reportes. |
| RF-02 | **Selección de la ubicación:** El sistema mostrará un mapa interactivo de la ciudad de Mérida, Yucatán, donde el usuario podrá colocar un pin arrastrable o usar el botón de ubicación actual. | El reporte queda asociado a la ubicación exacta de la falla. |
| RF-03 | **Captura de la fotografía:** El sistema permitirá tomar una fotografía con la cámara del celular o seleccionarla desde la galería. | La imagen del problema queda adjunta al reporte. |
| RF-04 | **Formulario del reporte:** El sistema ofrecerá un formulario para elegir la categoría del problema (baches, alumbrado, falta de agua o cortes de luz) y escribir una descripción detallada. | El reporte queda clasificado y documentado. |
| RF-05 | **Envío del reporte:** El sistema enviará el reporte a la dependencia de gobierno correspondiente según su categoría, por correo electrónico o WhatsApp. | La autoridad recibe la fotografía, la ubicación y la descripción del problema. |
| RF-06 | **Filtrado de reportes duplicados:** El sistema detectará los reportes repetidos de una misma falla en una misma ubicación y los agrupará. | Se evita la saturación de avisos a las dependencias. |
| RF-07 | **Seguimiento del reporte:** El sistema contará con la sección “Mis reportes”, donde el ciudadano consultará el estatus de sus solicitudes (enviado, en proceso o resuelto). | El usuario da seguimiento a cada reporte en tiempo real. |
| RF-08 | **Registro de notificaciones:** El sistema guardará un registro detallado de las notificaciones enviadas a las dependencias. | Existe un historial que permite comprobar qué avisos se enviaron y cuándo. |
| RF-09 | **Actualización del estatus:** El sistema permitirá a la dependencia de gobierno actualizar el estatus de los reportes que le fueron asignados. | El cambio de estatus se refleja de inmediato en la sección “Mis reportes” del ciudadano. |

---
