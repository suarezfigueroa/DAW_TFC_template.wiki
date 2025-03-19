# Ejemplo documentación proyecto

![image](https://github.com/user-attachments/assets/31b750d3-81f2-4bc3-aad5-8a08fdbde56d)

### **Ciclo Formativo de Grado Superior de Desarrollo de Aplicaciones Web (D.A.W.)**
### *Centro Educativo : I.E.S. SUAREZ DE FIGUEROA*

![image](https://github.com/user-attachments/assets/2b52b815-b4bd-4c86-90d8-282af1f61485)

***Autor del proyecto*** : <Autor>

***Tutor del proyecto*** : <Nombre del tutor>

***Fecha de presentación*** : <fecha de presentación>

***Repositorio***: [Github](https://)

<hr>


# Índice

1. [Introducción](#introducción)
    - [Objetivo del proyecto](#objetivo-del-proyecto)
    - [Justificación del proyecto](#justificación-del-proyecto)
        - [Análisis del mercado](#análisis-del-mercado)
        - [Vinculación de contenidos vistos en el ciclo formativo](#vinculación-de-contenidos-vistos-en-el-ciclo-formativo)
2. [Recursos utilizados](#2-recursos-utilizados)
   - [Entornos de desarrollo](#entornos-de-desarrollo)
   - [Lenguajes de programación](#lenguajes-de-programación)
   - [Utilidades](#utilidades)
3. [Tecnologías de desarrollo](#3-tecnologías-de-desarrollo)
4. [Diseño del proyecto](#4-diseño-del-proyecto)
    - [Diseño de la base de datos](#diseño-de-la-base-de-datos)
        - [Diagrama E/R](#diagrama-er)
        - [Modelo relacional](#modelo-relacional)
    - [Carga de datos inicial](#carga-de-datos-inicial)
    - [Diseño de la interfaz de usuario](#diseño-de-la-interfaz-de-usuario)
    - [Roles de la aplicación](#roles-de-la-aplicación)
    - [Usuarios creados para pruebas](#usuarios-creados-para-pruebas)
5. [Lógica/codificación del proyecto](#5-lógica-codificación-del-proyecto)
   - [Principales procesos](#principales-procesos)
   - [Aspectos relevantes de la implementación](#aspectos-relevantes-de-la-implementación)
     - [Validación de datos](#validación-de-datos)
     - [Control de accesos](#control-de-accesos)
     - [Sistemas de carpetas](#sistemas-de-carpetas)
6. [Despliegue web del proyecto](#6-despliegue-web-del-proyecto)
    - [Requisitos hardware](#requisitos-hardware)
    - [Servidores utilizados](#servidores-utilizados)
    - [Seguridad](#seguridad)
    - [Script de despliegue](#script-de-despliegue)
7. [Manual del usuario](#7-manual-del-usuario)
8. [Conclusiones o aspectos a mejorar](#8-conclusiones-o-aspectos-a-mejorar)
9. [Bibliografía](#9-bibliografía)


<hr>

## Introducción

Este documento trata de documentar la realización del proyecto final de ciclo de **Sergio Holguera** en el **CFGS Desarrollo de Aplicaciones Web** del curso 23/24.

### Objetivo del proyecto

Desarrollar una aplicación web de cálculos de nómina según cuadrante del operario. Cada usuario será un operario diferente, en el que cada cual podrá insertar su cuadrante diario, para poder calcular a final de mes su salario. 

Se desarrollará la aplicación de forma local y después se desplegará en un servidor privado, tipo raspberry donde se instalarán todos los programas necesarios, o de forma remota a través de un host gratuito o en un entorno tipo DigitalOcean.

Además se marcarán los siguientes objetivos:

   - **Automatización del Proceso de Cálculo de Nómina:** Desarrollar una aplicación web que permita automatizar el proceso de cálculo de nómina.

   - **Cálculo Preciso de Salarios:** Desarrollar algoritmos y funciones para calcular de manera precisa los salarios de los empleados, teniendo en cuenta aspectos como horas trabajadas, impuestos, bonificaciones, deducciones y otros conceptos variables.


   - **Seguridad y Privacidad de los Datos:** Garantizar la seguridad y privacidad de la información sensible de los empleados, implementando medidas de protección de datos y acceso seguro a la plataforma.

   - **Interfaz de Usuario Intuitiva:** Diseñar una interfaz de usuario intuitiva y fácil de usar que permita a los usuarios navegar por la aplicación de manera eficiente y realizar tareas como la introducción de datos, la revisión de información y la generación de reportes de forma sencilla.

   - **Compatibilidad y Accesibilidad:** Asegurar que la aplicación sea compatible con diferentes dispositivos y navegadores web.

   - **Documentación y Soporte:** Proporcionar documentación completa y detallada sobre el funcionamiento de la aplicación, así como ofrecer soporte técnico para resolver dudas y problemas que puedan surgir durante su uso.

### Justificación del proyecto

El desarrollo de la nomina es complejo y delicado. Hay muchas variables dependiendo del turno de trabajo, de la fecha, de la categoría del trabajador, de los diferentes pluses y las ausencias misma del trabajador. Añadiendo al volumen de trabajadores, el desarrollo de la nómina puede fallar. El operario es ajeno a todos los algoritmos complejos de cálculo de la nómina y solo se fija que la cuenta esté bien, pero no tiene un punto para poder comparar, al menos que escuche de algun compañero que su nómina le falta algún concepto.

#### Analisis del mercado

Durante el año 2023 ha habido diversas reclamaciones por diferencias en las nóminas y otros conceptos y en los últimos años ha ido incrementando al ser el trabajador más conciente de su nómina.

![image](https://github.com/user-attachments/assets/ac2f93ec-f608-4437-bd48-df36e96bb206)
Tabla reclamaciones 2023

Poder tener un punto para poder comparar que la nómina está correcta, o por contrario, falla y poder iniciar una reclamación o consulta de la nómina, es por lo que MyEdApp nace y se desarrolla.

Además, la empresa tiene delegada el cálculo de la nómina a una subcontrata que trabaja con datos exportados a excel, con lo que pueden llegar datos incompletos o no actualizados en el momento del cálculo. Por esta causa, se trabaja con datos desactualizado teniendo un defase en los conceptos como pluses y abonos de un mes de diferencia, es decir, se cobra el salario base del mes trabajado, pero el resto de concepto son del mes anterior de trabajo.

#### Vinculación de contenidos vistos en el ciclo formativo

Durante el ciclo formativo de desarrollo de aplicaciones web, se han adquirido conocimientos y habilidades que son fundamentales para el desarrollo de la aplicación de cálculo de nómina. A continuación, se detalla cómo estos contenidos se relacionan con la creación de la aplicación:

- **Programación Web:**

    Durante el curso, se ha aprendido sobre diversos lenguajes de programación y tecnologías web que son esenciales para el desarrollo de la aplicación de cálculo de nómina:

    - **HTML, CSS y JavaScript:** Estos lenguajes se utilizan para crear la interfaz de usuario de la aplicación.

    - **Lenguajes de Programación del Lado del Servidor como PHP:** Estos lenguajes se utilizan para desarrollar la lógica de negocio de la aplicación y procesar los datos de la nómina en el servidor.

- **Bases de Datos:**

    El conocimiento sobre bases de datos adquirido durante el curso es crucial para el desarrollo de la aplicación:

    - **Diseño de la Base de Datos:** Se utilizarán técnicas de modelado de datos para diseñar la estructura de la base de datos que almacenará la información de los empleados, los registros de la nómina y otros datos relacionados.

    - **Lenguajes de Consulta como SQL:** Se utilizarán consultas SQL para interactuar con la base de datos, recuperar información, realizar cálculos y generar informes de nómina.

- **Seguridad y Cumplimiento Normativo:**

    El conocimiento sobre seguridad de la información y cumplimiento normativo es esencial para garantizar la protección de los datos sensibles de los empleados y cumplir con las regulaciones laborales y de privacidad:

    - **Protección de Datos:** Se deben implementar medidas de seguridad para proteger la información confidencial de los empleados, como el uso de cifrado, la autenticación de usuarios y el control de acceso.

    - **Cumplimiento Normativo:** Se deben tener en cuenta las regulaciones laborales locales e internacionales al diseñar y desarrollar la aplicación, asegurándose de que cumpla con requisitos como la protección de datos personales y la privacidad del empleado.


## 2. Recursos Utilizados

### Entornos de Desarrollo

Durante el desarrollo de la aplicación, se han utilizado diversos entornos de desarrollo que proporcionan herramientas y características específicas para la codificación, depuración y pruebas del software. Algunos de los entornos de desarrollo más utilizados incluyen:

- **Visual Studio Code:** Es un editor de código ligero pero potente que ofrece una amplia gama de extensiones para el desarrollo web. Proporciona características como resaltado de sintaxis, autocompletado de código, depuración integrada y control de versiones.

- **MySQL Workbench:** Es una herramienta visual de diseño de bases de datos y modelado de datos desarrollada por MySQL. Es una aplicación de software libre y de código abierto que proporciona a los desarrolladores una interfaz gráfica intuitiva para diseñar, modelar, generar y administrar bases de datos MySQL.

### Lenguajes de Programación

Para el desarrollo de la aplicación, se han utilizado varios lenguajes de programación en diferentes partes del sistema. Algunos de los lenguajes de programación más comunes incluyen:

- **JavaScript:** Se utiliza para la programación del lado del cliente, especialmente en la creación de interfaces de usuario interactivas y dinámicas.

- **Node.js:** Se utiliza para la programación del lado del servidor, permitiendo la creación de servicios web y la manipulación de datos del lado del servidor.

- **SQL:** Se utiliza para interactuar con la base de datos, realizar consultas y manipular datos relacionados con la nómina y los empleados.

### Utilidades

Además de los entornos de desarrollo y los lenguajes de programación, se han utilizado varias utilidades y herramientas adicionales que han facilitado el desarrollo de la aplicación. Algunas de estas utilidades incluyen:

- **Git:** Se utiliza para el control de versiones del código fuente, permitiendo el seguimiento de cambios, la colaboración entre desarrolladores y la gestión de ramas de código.

- **Docker:** Se utiliza para la creación, implementación y ejecución de aplicaciones en contenedores, lo que facilita la portabilidad y la escalabilidad del software.

## Tecnologías de desarrollo

En el desarrollo de la aplicación, se pueden utilizar diversas tecnologías para implementar las diferentes partes del sistema, desde el frontend hasta el backend y la base de datos. A continuación, se describen algunas de las tecnologías más comunes que pueden ser apropiadas para este proyecto:

### Frontend:

- **HTML, CSS y JavaScript:** Estos son los lenguajes fundamentales para el desarrollo del frontend de la aplicación. HTML se utiliza para estructurar el contenido de las páginas web, CSS para estilizar el diseño y la presentación, y JavaScript para agregar interactividad y funcionalidad dinámica a la interfaz de usuario.

### Backend:

- **PHP:** PHP es un lenguaje de programación popular para el desarrollo web del lado del servidor. Se puede utilizar con frameworks como Laravel o Symfony para construir aplicaciones web escalables y seguras.

### Base de Datos:

- **MySQL:** MySQL es un sistema de gestión de bases de datos relacional ampliamente utilizado que es adecuado para aplicaciones web de tamaño mediano a grande. Ofrece una excelente velocidad y confiabilidad, así como soporte para transacciones ACID y funciones avanzadas de consulta.

## Diseño del proyecto

El diseño del proyecto para la aplicación abarca varios aspectos importantes que incluyen el diseño de la base de datos, el modelo relacional, la carga de datos inicial, el diseño de la interfaz de usuario, los roles de la aplicación y la creación de usuarios para pruebas.

### Diseño de la Base de Datos

El diseño de la base de datos es fundamental para el funcionamiento eficiente y la integridad de la aplicación. Se define la estructura de la base de datos, incluyendo tablas, relaciones, claves primarias y foráneas, así como otros elementos necesarios para almacenar y gestionar la información relacionada con la nómina de los empleados.

#### Diagrama E/R (Entidad-Relación)

El diagrama Entidad-Relación (E/R) proporciona una representación visual de las entidades y las relaciones entre ellas en la base de datos. Este diagrama ayuda a comprender la estructura de la base de datos y las interacciones entre las diferentes entidades, lo que facilita el diseño y la implementación del sistema.

A continuación se presenta un diagrama E/R simplificado

Entidades - Relacion

- **Usuario**
    - TIP (PK)
    - Nombre
    - Categoria (FK)
    - Seccion (FK)
    - Localidad (FK)
    - Fecha_ant
    - nombre_localidad
    - pass
    - usuario
    - administrador
    - imagen

- **Nomina**
    - id (PK)
    - fecha
    - codigo
    - denominacion
    - cantidad
    - precio
    - importe
    - estado
    - usuario (FK)

- **Turnotrabajo**
    - id_turno_trabajo (PK)
    - fecha 
    - turno (FK)
    - toxico
    - bolsa
    - canthe
    - nota
    - horasJ
    - horas_sin_j
    - usuario (FK)

- **Categoria**
    - id (PK)
    - nombre

- **Seccion**
    - id (PK)
    - nombre

- **Localidad**
    - id (PK)
    - nombre

- **TablaSalarial**
    - id_tabla_salarial (PK)
    - categoria (FK)
    - salario
    - prima
    - irtp
    - anho

- **Turno**
    - id (PK)
    - nombre
    - color

- **Dias**
    - id (PK)
    - tipo (FK)
    - comentario

- **Tipo**
    - id (PK)
    - nombre
    - colo

- **Pluses**
    - id_pluses (PK)
    - anho
    - turno3
    - turno4
    - exp
    - zafra
    - puebla
    - santos
    - horas_totales
    - dias_laborales
    - dias_posibles

Relaciones

- **Usuario-Nomina**. Un usuario puede tener muchas nóminas, pero una nómina solo pertenece a un usuario
- **Usuario-TurnoTrabajo**. Un usuario puede tener muchos turnos de trabajo, pero ese turno solo puede pertenecer a un único usuario.
- **Usuario-Categoria**. Un usuario solo puede pertenecer a una única categoria. Una categoria puede pertenecer a muchos usuarios.
- **Usuario-Seccion**. Un usuario pertenece a una sola seccion. Una seccion puede tener muchos usuarios.
- **Usuario-Localidad**. Un usuario solo puede pertenecer a una única localidad. La localidad puede tener a muchos usuarios.
- **Categoria-TablaSalarial**. Una categoria puede tener muchas tablas salariales, pero una tabla salarial solo puede pertenecer a una categoría.
- **TurnoTrabajo-Turno**. Un turno puede tener muchos turnos de trabajo, pero el turno de trabajo solo puede tener un turno
- **Dias-Tipo**. Un dia solo puede tener un tipo, pero los tipos puede ser en muchos dias diferentes.

#### Modelo Relacional

El modelo relacional define la estructura de la base de datos en términos de tablas, columnas y restricciones. Es una representación detallada de cómo se organizarán y almacenarán los datos en la base de datos, lo que permite realizar consultas y operaciones de manera eficiente.

![image](https://github.com/user-attachments/assets/80c9e6da-fc1e-445d-b379-57c3bc96bc9c)

### Carga de Datos Inicial

La carga de datos inicial implica la inserción de datos básicos en la base de datos para inicializar el sistema. Esto puede incluir información sobre empleados, departamentos, roles, permisos y otros datos necesarios para el funcionamiento básico de la aplicación.

Esta se realiza a través de un archivo de código fuente situado **[script-carga-inicial-datos]()**. En este archivo se cargará la información básica para arrancar tal y como tablas salariales y categorias, localidades, secciones, loacalidades y turnos.

### Diseño de la Interfaz de Usuario

El diseño de la interfaz de usuario es crucial para proporcionar una experiencia de usuario intuitiva y eficiente. Se deben diseñar interfaces de usuario limpias y fáciles de usar que permitan a los usuarios navegar y utilizar la aplicación de manera efectiva para realizar tareas relacionadas con la nómina.

### Roles de la Aplicación

Los roles de la aplicación definen los diferentes niveles de acceso y privilegios que tienen los usuarios dentro del sistema.

Existen dos tipos de roles:
- Usuario. Podrá navegar por toda la aplicacion y realizar las consultas correspondiente al cálculo de la nómina. Podrá ver las diferentes tablas salariales y sus nóminas creadas.
- Administrador. Además de la funcionalidad de usuario, podrá crear usuarios nuevos. Además tendrá opcion de modificar y crear tablas salariales para nuevos años

### Usuarios Creados para Pruebas

Los usuarios de prueba se utilizan para validar y probar diferentes aspectos de la aplicación, como la autenticación, la autorización, el flujo de trabajo y la funcionalidad en general. Estos usuarios de prueba ayudan a identificar y corregir errores y problemas antes de implementar la aplicación en un entorno de producción.

El diseño del proyecto es una fase crítica en el desarrollo de la aplicación, ya que sienta las bases para la implementación y el funcionamiento exitoso del sistema.

> Para el desarrollo de la aplicación se ha creado el siguiente usuario de prueba  
> Usuario: *prueba*  
> Pass: *1234*  

## Lógica/Codificación del Proyecto

En esta sección se detallan los principales procesos, aspectos relevantes de la implementación, validación de datos, control de accesos y el sistema de carpetas utilizados en el desarrollo de la aplicación.

### Principales Procesos

La aplicación implementa varios procesos clave para garantizar su funcionamiento eficiente y preciso. Algunos de los principales procesos incluyen:

- **Cálculo de Nómina:** Este proceso calcula el salario neto de los empleados considerando el salario base, las horas extras, las bonificaciones y las deducciones. El cálculo se realiza automáticamente y se almacena en la base de datos.

- **Generación de Reportes:** Este proceso permite la generación de reportes de nómina. Los reportes pueden exportarse en PDF.

- **Autenticación y Autorización:** Este proceso garantiza que solo los usuarios autorizados puedan acceder a la aplicación y realizar acciones según sus roles.

### Aspectos Relevantes de la Implementación

#### Validación de Datos

La validación de datos es crucial para garantizar la integridad y exactitud de la información procesada por la aplicación. Algunos aspectos clave de la validación de datos incluyen:

- **Validación de Formularios:** Se implementan reglas de validación en los formularios de entrada de datos para asegurar que los campos obligatorios estén completos, los datos tengan el formato correcto y se respeten los rangos de valores permitidos.

- **Validación en el Servidor:** Además de la validación en el frontend, se realiza una validación adicional en el servidor para proteger contra intentos de manipulación de datos y garantizar la integridad de la base de datos.

#### Control de Accesos

El control de accesos es esencial para proteger la información sensible y garantizar que los usuarios solo puedan realizar acciones permitidas según sus roles. Algunos aspectos clave del control de accesos incluyen:

- **Roles y Permisos:** La aplicación define varios roles de usuario y asigna permisos específicos a cada rol. Esto asegura que los usuarios solo puedan acceder a las funcionalidades y datos relevantes para sus roles.

- **Autenticación:** Se implementa un sistema de autenticación que verifica la identidad de los usuarios mediante nombres de usuario y contraseñas.


#### Sistemas de Carpetas

La organización del sistema de carpetas es importante para mantener el código ordenado y facilitar el mantenimiento y la escalabilidad de la aplicación

```
.
├───app
│   ├───html
│   ├───img
│   ├───imgPerfil
│   ├───js
│   ├───modal
│   ├───node_modules
│   ├───php
│   └───Style
├───docker
│   ├───nginx
│   │   ├───config
│   │   └───snippets
│   └───php
├───Documentacion
│   ├───Anexos
│   └───img
└───mysql
    └───init.sql
```

- **app**: Contendrá todos los archivos de la aplicación
    - **html**. Contiene las diferentes páginas por donde se podrá navegar en la aplicacion
    - **img**. Contiene las imagenes base de la aplicación.
    - **imgPerfil**. Contendrá las imagenes de perfil de los usuarios.
    - **js**. Contendrá los archivos *JavaScript* que se utilizen en la aplicación
    - **modal**. Contiene los archivos de las distintas modales que tiene la aplicación.
    - **node_modules**. Carpeta contenedora del framework Bootstrapt
    - **php**. Contiene los archivos funcionales de *PHP*
    - **Style**. Tiene los archivos *CSS* para el diseño de la aplicación.
- **docker**. Contiene los archivos para la configuración del despliegue del docker
    - **nginx**. Contiene los archivos de configuración de funcionamiento del servicio web
    - **php**. Contiene el archivo para crear el servicio de *PHP*
- **Documentacion** Contendrá este documento y las imagenes relacionadas con el mismo. Además contendrá la documentación adjunta.
- **mysql**. Carpeta con el archivo fuente de la base de datos.


## Despliegue web del proyecto

El despliegue web del proyecto incluye la configuración de los requisitos hardware, los servidores utilizados, la implementación de medidas de seguridad y la creación de scripts de despliegue. A continuación, se detallan estos aspectos:

### Requisitos Hardware

Para el despliegue de la aplicación, se deben considerar los siguientes requisitos de hardware:

- **Servidor de Desarrollo/Producción:**
  - **CPU:** Procesador de al menos 2 núcleos.
  - **RAM:** Mínimo 4 GB de memoria RAM, recomendado 8 GB para un rendimiento óptimo.
  - **Almacenamiento:** Al menos 50 GB de espacio en disco para la base de datos y archivos de la aplicación.
  - **Conectividad:** Conexión de red de alta velocidad para asegurar un acceso rápido y confiable a la aplicación para el despliegue en la nube.

### Servidores Utilizados

Para el despliegue de la aplicación, se utilizan los siguientes servidores:

- **Servidor Web:**
  - **Nginx**: Servidor HTTP que maneja las solicitudes de los usuarios y sirve la aplicación web.

- **Servidor de Aplicaciones:**
  - **PHP**: Lenguaje de programación del lado del servidor utilizado para gestionar la lógica del servidor y las interacciones con la base de datos.

- **Servidor de Base de Datos:**
  - **MySQL**: Sistema de gestión de bases de datos relacional para almacenar la información de los empleados, registros de nómina y otros datos relacionados.

- **Herramienta de Administración de Base de Datos:**
  - **PhpMyAdmin**: Herramienta de administración de bases de datos MySQL accesible a través de la web, utilizada para gestionar la base de datos de manera intuitiva.


### Seguridad

La seguridad es un aspecto crítico en el despliegue de la aplicación. Se implementan las siguientes medidas de seguridad:

- **Cifrado SSL/TLS:** Configuración de un certificado SSL para asegurar la comunicación entre el cliente y el servidor mediante el cifrado de datos.
  
- **Autenticación y Autorización:** Uso de técnicas de autenticación segura (como OAuth o JWT) para verificar la identidad de los usuarios y control de acceso basado en roles para limitar el acceso a funcionalidades específicas.

- **Firewall y Reglas de Seguridad:** Configuración de un firewall para proteger el servidor de ataques malintencionados y definir reglas de seguridad para permitir solo el tráfico necesario.

- **Actualizaciones y Parches:** Mantener el software del servidor y la aplicación actualizados con los últimos parches de seguridad para proteger contra vulnerabilidades conocidas.

### Script de Despliegue

A continuación, se presenta los scripts para el despliegue utilizando Docker:

```bash

# Detener y eliminar contenedores existentes
docker-compose down

# Iniciar los contenedores en segundo plano forzando la construcción de los contenedores
docker-compose up -d --build

```

> Ver **[Anexo I](Anexos/ANEXO%20I.%20Despliegue.md)** para más información para el despliegue  
> Ver **[Anexo II](Anexos/ANEXO%20II.%20DigitalOcean.md)** para más información para el despliegue sobre **DigitalOcean**


## Manual del usuario

Ver **[Anexo IV](Anexos/ANEXO%20IV.%20Manual%20de%20Usuario.md)**

## Conclusiones o Aspectos a Mejorar

### Conclusiones

El desarrollo de la aplicación que ha permitido aplicar una amplia variedad de conocimientos adquiridos durante el ciclo formativo. A continuación, se presentan algunas conclusiones clave:

1. **Integración de Tecnologías:** La combinación de tecnologías, así como la integración con bases de datos relacionales, ha permitido crear una aplicación robusta y eficiente que satisface los requisitos del proyecto.

2. **Seguridad de la Información:** La implementación de medidas de seguridad como el cifrado SSL/TLS y el control de acceso basado en roles ha sido crucial para proteger la información sensible de los usuarios y cumplir con las normativas de privacidad de datos.

3. **Desarrollo Colaborativo:** El uso de herramientas de control de versiones como Git ha facilitado compartir el código con los miembros del proyecto, permitiendo un seguimiento detallado de los cambios y una mejor organización del código.

### Aspectos a Mejorar

Aunque la aplicación cumple con los objetivos establecidos, siempre hay espacio para mejorar. A continuación, se identifican algunos aspectos que podrían mejorarse en futuras iteraciones del proyecto:

1. **Optimización del Rendimiento:** Aunque la aplicación funciona correctamente, se podría optimizar aún más el rendimiento, especialmente en consultas complejas a la base de datos y en la carga de grandes volúmenes de datos.

2. **Experiencia de Usuario:** Mejorar la interfaz de usuario para hacerla más intuitiva y accesible, añadiendo nuevas funcionalidades que los usuarios soliciten para el bien de todos.

3. **Escalabilidad:** Planificar y desarrollar la arquitectura de la aplicación para soportar un mayor número de usuarios y transacciones simultáneas, asegurando que el sistema pueda crecer y adaptarse a las necesidades futuras de la organización.


## Bibliografía

A continuación, se enumeran los recursos más importantes utilizados durante el desarrollo de la aplicación de cálculo de nómina. Estos recursos incluyen tutoriales, documentación, manuales y guías que han sido fundamentales para la correcta implementación del proyecto:

1. **Documentación Oficial de Bootstrap:**
   - Título: BootStrapt Documentation
   - Enlace: [https://getbootstrap.com/docs/5.3](https://getbootstrap.com/docs/5.3)

2. **Tutorial de GitHub:**
   - Título: GitHub Guides - Understanding the GitHub flow
   - Enlace: [https://guides.github.com/introduction/flow/](https://guides.github.com/introduction/flow/)

3. **Documentación Oficial de MySQL:**
   - Título: MySQL Documentation
   - Enlace: [https://dev.mysql.com/doc/](https://dev.mysql.com/doc/)

4. **Documentación Oficial de Docker:**
   - Título: Docker Documentation
   - Enlace: [https://docs.docker.com/](https://docs.docker.com/)

5. **Guía de Estilos de CSS:**
   - Título: CSS-Tricks - A Complete Guide to Flexbox
   - Enlace: [https://css-tricks.com/snippets/css/a-guide-to-flexbox/](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

6. **Tutorial de jsPDF:**
   - Título: jsPDF Guides - A library to generate PDFs in JavaScript.
   - Enlace: [https://raw.githack.com/MrRio/jsPDF/master/docs/index.html](https://raw.githack.com/MrRio/jsPDF/master/docs/index.html)

7. **Manual de PHP:**
   - Título: Manual de PHP en español
   - Enlace: [https://www.php.net/manual/es/](https://www.php.net/manual/es/)

8. **Documentación Digital Ocean:**
   - Título: Digital Ocean - Products Docs
   - Enlace: [https://docs.digitalocean.com/products/](https://docs.digitalocean.com/products/)





## Anexos

### Anexo I: DESPLIEGUE DE SERVICIO CON DOCKER

#### Presentación

En este documento se detallará y explicará el proceso de despliegue de una aplicación utilizando Docker. Este documento ha sido elaborado por:

- Sergio Holguera [GitHub](https://github.com/EdSerYo) | [DockerHub](https://hub.docker.com/u/edseryo)

**Recursos Previos**

Para seguir este documento, es necesario tener instalados en su sistema Docker, Docker Compose y Visual Studio Code. Puede descargarlos e instalarlos desde sus sitios web oficiales:

- [Docker](https://www.docker.com/products/docker-desktop/)
- [Visual Studio Code](https://code.visualstudio.com/)

Asegúrese de seleccionar la versión adecuada según su sistema operativo.

**Objetivos**

- **Construir una imagen Docker**: Crear una imagen Docker que contenga una aplicación dinámica y todas las dependencias necesarias para su correcto funcionamiento.
- **Configuración correcta de aplicaciones**: Garantizar que las aplicaciones estén configuradas adecuadamente dentro del contenedor Docker para que se ejecuten sin problemas una vez desplegadas.
- **Desplegar la aplicación**: Desarrollar y desplegar una aplicación que funcione correctamente en el entorno Docker.
te.

**Desarrollo**

En esta sección, configuraremos el despliegue de los servicios necesarios para el funcionamiento de una aplicación web. Configuraremos el servidor web, la base de datos y PHP para asegurar su correcto funcionamiento.

##### Paso 1. Preparación

En este paso, crearemos la estructura de carpetas e introduciremos los archivos básicos necesarios para la tarea.

Primero, crearemos la siguiente estructura de carpetas, ya sea mediante comandos como **mkdir** o utilizando el explorador de archivos:

```
.
├───app
├───docker
│   ├───nginx
│   │   ├───config
│   │   │   └────default.conf
│   │   └───snippets
│   │       └────fastcgi-php.conf
│   └───php
│       └────dockerfile
│
├───Documentacion
│   ├───Anexos
│   └───img
├───mysql
│   └───init.sql
└───docker-compose.yml
```

- En la raíz del proyecto, crearemos el archivo **docker-compose.yml** que contiene la configuración necesaria para levantar los servicios.
- En **/docker/nginx/config/**, crearemos el archivo de configuración de la aplicación.
- En **/app/**, se almacenarán todos los archivos de la aplicación.
- En **Documentacion**, guardaremos toda la documentación relacionada con la aplicación.
- En **mysql**, estará el script **init.sql** con el código base de la base de datos para ser importado durante el despliegue.


##### Paso 2. Archivos de configuración de servidor.

A continuación, explicaremos el archivo de configuración de Nginx.

El archivo **default.conf** contendrá la configuración del servidor para la aplicación, y se verá de la siguiente manera:

```bash
listen 80;
    server_name myedapp.net www.myedapp.net;

    root /var/www/html;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include /etc/nginx/snippets/fastcgi-php.conf;
        fastcgi_pass php:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
```

Cada línea es una directiva del servidor, y está separada por un ";". A continuación, desglosamos cada línea en detalle:

- **listen 80;**: Indica que el servidor *Nginx* escuchará en el puerto 80.

- **server_name myedapp.net www.myedapp.net;**: Especifica los nombres de dominio que el servidor gestionará.

- **root /var/www/html;**: Define el directorio raíz donde se encuentran los archivos de la aplicación.

- **index index.php;**: Establece el archivo *index.php* como el archivo de índice predeterminado.

- **location / { ... }**:  es un bloques de Localización.

- **try_files $uri $uri/ /index.php?$query_string;**: Intenta servir el archivo solicitado. Si no lo encuentra, redirige a *index.php* pasando los parámetros de consulta.

- **location ~ \.php$ { ... }:** es otro bloque de localizacion para php.

- **include /etc/nginx/snippets/fastcgi-php.conf;**: Incluye la configuración *FastCGI* para *PHP*.

- **fastcgi_pass php:9000;**: Define el servidor *FastCGI (PHP-FPM)* al que se pasarán las solicitudes *PHP*.

- **fastcgi_index index.php**;: Establece *index.php* como el índice para las solicitudes *FastCGI*.

- **fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;**: Define el parámetro de archivo de script para FastCGI.

- **include fastcgi_params;**: Incluye parámetros adicionales de *FastCGI*.

- **location ~ /\.ht { ... }**: Es otro bloque de localizacion para tipos de archivos *ht*.

- **deny all;**: Niega el acceso a archivos *.ht* para mayor seguridad.

Este archivo de configuración garantiza que *Nginx* gestione correctamente las solicitudes de la aplicación, redirigiendo las solicitudes *PHP* al servidor *PHP-FPM* y asegurando que los archivos *.ht* estén protegidos.

A continuación, explicaremos el archivo de configuración de PHP.

El archivo de configuración de PHP contiene las directivas necesarias para manejar las solicitudes PHP a través de FastCGI. El contenido del archivo es el siguiente:

```bash
fastcgi_split_path_info ^(.+\.php)(/.+)$;
fastcgi_param PATH_INFO $fastcgi_path_info;
fastcgi_param PATH_TRANSLATED $document_root$fastcgi_path_info;
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
include fastcgi_params;
```

Desglosemos cada línea para comprender su función:

- **fastcgi_split_path_info ^(.+\.php)(/.+)$;**: Esta directiva divide la *URL* en dos partes: la primera parte es el archivo *PHP* y la segunda es la información de la ruta. Esto permite que las solicitudes se procesen correctamente, incluso cuando incluyen información adicional en la *URL* después del archivo *PHP*.

- **fastcgi_param PATH_INFO $fastcgi_path_info;**: Establece el parámetro *PATH_INFO* que contiene la información de la ruta extraída de la *URL*. Esto es útil para las aplicaciones *PHP* que utilizan rutas amigables o parámetros en la *URL*.

- **fastcgi_param PATH_TRANSLATED $document_root$fastcgi_path_info;**: Establece el parámetro PATH_TRANSLATED que traduce la información de la ruta en una ruta del sistema de archivos. Esto es necesario para que *PHP* pueda acceder a los archivos correspondientes en el sistema de archivos del servidor.

- **fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;**: Define el parámetro SCRIPT_FILENAME que especifica la ubicación del archivo de script *PHP* que se va a ejecutar. Combina el directorio raíz del documento con el nombre del script solicitado.

- **include fastcgi_params;**: Incluye un conjunto predeterminado de parámetros FastCGI necesarios para el correcto funcionamiento del servidor *PHP-FPM*. Estos parámetros aseguran que se pasen todas las variables de entorno y configuraciones necesarias a *PHP*.

Este archivo de configuración garantiza que las solicitudes *PHP* se manejen correctamente, permitiendo a Nginx pasar las solicitudes al servidor *PHP-FPM* con los parámetros adecuados.

##### Paso 3. Docker-compose

En este paso, vamos a asegurarnos de que todo funciona correctamente configurando un archivo `docker-compose` para desarrollar nuestro servicio y probar que todo va bien.

Para ello, escribimos el siguiente código:

```yml
version: '3.8'

services:
  web:
    image: nginx:latest
    container_name: web
    ports:
      - "8000:80"
      - "443:443"
    volumes:
      - ./app:/var/www/html
      - ./docker/nginx/config/default.conf:/etc/nginx/conf.d/default.conf
      - ./docker/nginx/snippets/fastcgi-php.conf:/etc/nginx/snippets/fastcgi-php.conf
    depends_on:
      - php
    networks:
      - app-network

  php:
    build:
      context: ./docker/php
    container_name: php
    volumes:
      - ./app:/var/www/html
    networks:
      - app-network

  db:
    image: mysql:8.0
    container_name: db
    ports:
      - "3307:3306"  # Cambia el puerto externo a 3307
    environment:
      MYSQL_ROOT_PASSWORD: root_password
      MYSQL_DATABASE: MyEdApp
      MYSQL_USER: user
      MYSQL_PASSWORD: user_password
    volumes:
      - db_data:/var/lib/mysql
      - ./mysql:/docker-entrypoint-initdb.d
    networks:
      - app-network

  phpmyadmin:
    image: phpmyadmin/phpmyadmin:latest
    container_name: phpmyadmin
    environment:
      PMA_HOST: db
      MYSQL_ROOT_PASSWORD: root_password
    ports:
      - "8080:80"
    depends_on:
      - db
    networks:
      - app-network

volumes:
  db_data:

networks:
  app-network:
    driver: bridge

```

Destripando un poco el código tenemos que:

- version: '3.8': Especifica la versión de Docker Compose que estamos utilizando.
- services: Define los diferentes servicios que se ejecutarán en contenedores Docker. Serán los siguientes:

###### Servicio Web (Servidor Web Nginx)

Este servicio configura un contenedor que ejecuta Nginx para servir la aplicación web.

- **image**: nginx:latest: Utiliza la última imagen de Nginx.
- **container_name**: web: Asigna el nombre web al contenedor.
- **ports**: Mapea los puertos del host a los puertos del contenedor.
    - **"8000:80"**: El puerto 8000 del host se mapeará al puerto 80 del contenedor, que es el puerto por defecto de Nginx para HTTP.
    - **"443:443"**: El puerto 443 del host se mapeará al puerto 443 del contenedor, que es el puerto por defecto de Nginx para HTTPS.
- **volumes**: Monta los directorios y archivos del host en el contenedor.
    - **./app:/var/www/html**: Monta el directorio ./app del host en /var/www/html del contenedor, donde Nginx buscará los archivos de la aplicación.
    - **./docker/nginx/config/default.conf:/etc/nginx/conf.d/default.conf**: Monta el archivo de configuración de Nginx default.conf en el contenedor.
    - **./docker/nginx/snippets/fastcgi-php.conf:/etc/nginx/snippets/fastcgi-php.conf**: Monta el archivo de configuración fastcgi-php.conf en el contenedor.
- **depends_on**: Especifica que el servicio web depende del servicio php.
- **networks**: Conecta el contenedor a la red app-network.

###### Servicio PHP (Servidor PHP-FPM)

Este servicio configura un contenedor que ejecuta PHP-FPM para procesar archivos PHP.

- **build**: Construye la imagen del contenedor a partir del contexto ./docker/php.
    - **context: ./docker/php:** Define el contexto de construcción del Dockerfile.
- **container_name: php**: Asigna el nombre php al contenedor.
- **volumes**: Monta los directorio del host en el contenedor.
    - **./app:/var/www/html**: Monta el directorio ./app del host en /var/www/html del contenedor, permitiendo a PHP-FPM procesar los archivos PHP.
- **networks**: Conecta el contenedor a la red app-network.

###### Servicio DB (Servidor de Base de Datos MySQL)

Este servicio configura un contenedor que ejecuta MySQL para la gestión de la base de datos.

- **image: mysql:8.0**: Utiliza la imagen de MySQL versión 8.0.
- **container_name: db**: Asigna el nombre db al contenedor.
- **ports**: Mapea los puertos del host a los puertos del contenedor.
    - **"3307:3306"**: El puerto 3307 del host se mapeará al puerto 3306 del contenedor, que es el puerto por defecto de MySQL.
- **environment**: Define las variables de entorno necesarias para configurar la base de datos:
    - **MYSQL_ROOT_PASSWORD**: Contraseña del usuario root.
    - **MYSQL_DATABASE**: Nombre de la base de datos.
    - **MYSQL_USER**: Nombre del usuario de la base de datos.
    - **MYSQL_PASSWORD**: Contraseña del usuario de la base de datos.
- **volumes**:
    - **db_data:/var/lib/mysql**: Monta el volumen db_data en /var/lib/mysql del contenedor para persistir los datos de la base de datos.
    - **./mysql:/docker-entrypoint-initdb.d**: Monta el directorio ./mysql en /docker-entrypoint-initdb.d del contenedor para inicializar la base de datos.
- **networks**: Conecta el contenedor a la red app-network.

Una cosa a tener en cuenta en este servicio es que de aquí vamos a partir para la configuración de la conexión de la base de datos. Por ejemplo, en esta configuración sacaremos para nuestra aplicacion la siguiente configuración para acceso a la base de datos:

- **host**: db (nombre del servicio)
- **port**: 3306 (puerto del contenedor)
- **user**: user (usuario de base de datos)
- **password**: user (password de usuario)

##### Servicio phpmyadmin (Interfaz de Administración PhpMyAdmin)

- **image: phpmyadmin/phpmyadmin:latest**: Utiliza la última imagen de PhpMyAdmin.
- **container_name: phpmyadmin**: Asigna el nombre phpmyadmin al contenedor.
- **environment**: Define las variables de entorno necesarias para configurar PhpMyAdmin:
    - **PMA_HOST**: Nombre del host de la base de datos.
    - **MYSQL_ROOT_PASSWORD**: Contraseña del usuario root.
- **ports**: Mapea el puerto 8080 del host al puerto 80 del contenedor.
- **depends_on**: Especifica que el servicio phpmyadmin depende del servicio db.
- **networks**: Conecta el contenedor a la red app-network.

##### Volumenes y redes

Por último se establecen y configuran los volumens y redes que interconectan los servicios

- volumes:
    - **db_data**: Define un volumen para almacenar los datos de la base de datos, permitiendo la persistencia de datos entre reinicios de contenedores.
- networks:
    - **app-network**: Define una red de tipo bridge para conectar los contenedores, permitiendo la comunicación entre ellos..

Este archivo docker-compose.yml configura todos los servicios necesarios para ejecutar la aplicación web, incluyendo el servidor web, PHP, la base de datos MySQL y PhpMyAdmin para la administración de la base de datos.


##### Paso 4. Despliegue

Para desplegar la aplicación, abrimos una consola de comandos y escribimos el siguiente código:

```bash
docker compose up -d --build
```
![image](https://github.com/user-attachments/assets/25421162-67be-4995-9d15-f679df76eb62)

Este comando construye y levanta los contenedores en modo desacoplado (detached), permitiendo que la consola siga disponible para otros comandos.

Una vez que los contenedores se hayan construido y estén en funcionamiento, abrimos un navegador web e introducimos la siguiente dirección:

```web
localhost:8000
```

Esto nos debería mostrar la página principal de nuestra aplicación web:

![image](https://github.com/user-attachments/assets/6c893b15-091f-455f-89bc-f267195dc23d)

¡Ya tenemos nuestra web desplegada y funcionando correctamente!

Si hemos terminado de trabajar y queremos detener la aplicación, usamos los siguientes comandos para parar y limpiar los contenedores de Docker:

```bash
# Paramos el servicio
docker-compose stop

# Paramos el servicio y borramos contenedores
docker-compose down
```
El primer comando (docker-compose stop) detiene los servicios en ejecución pero mantiene los contenedores, volúmenes y redes para poder reiniciarlos rápidamente. El segundo comando (docker-compose down) detiene los servicios y elimina los contenedores, volúmenes y redes creados por Docker Compose, limpiando completamente el entorno.

