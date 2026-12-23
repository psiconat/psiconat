# Preguntas del banco que me pasaste (con las respuestas de las transcripciones)

> Ojo: algunas respuestas vienen de transcripciones de otra IA y pueden tener errores. Las correcciones están en el mapa mental (rama «Tu banco de preguntas»).

1. Pregunta 1 (Clasificación de imágenes — AI Practitioner): Una empresa de comercio electrónico ha implementado un modelo de IA para categorizar productos basados en imágenes subidas por los vendedores. ¿Cuál es la métrica más adecuada para evaluar la efectividad del modelo de clasificación de imágenes? (Opciones: Precision, RMSE, Recall, Accuracy).
2. Ingresos mensuales — ML / Regresión: Un ingeniero de machine learning tiene la tarea de predecir los ingresos mensuales de un servicio basado en suscripción. ¿Qué métricas de evaluación deben utilizarse para evaluar el rendimiento del modelo? (Selecciona dos).
3. AWS CAF — Transformación organizacional: According to the AWS Cloud Adoption Framework (AWS CAF), what are two tasks that a company should perform when planning to migrate to the AWS Cloud and aiming to become more responsive to customer inquiries and feedback as part of their organizational transformation? (Select two).
4. Asesoría profesional y migración — APN: A multi-national corporation wants to get expert professional advice on migrating to AWS and managing their applications on AWS Cloud. Which of the following entities would you recommend for this engagement?
5. Pregunta 5 — Créditos de AWS: A Project Manager, working on AWS for the first time, is confused about how credits are used in AWS... (Credit one $100 S3/EC2, Credit two $50 EC2; charges $1000 EC2, $500 S3).
6. Escalado — AWS Well-Architected Framework (Reliability): Which of the following is an INCORRECT statement about Scaling, a design principle of Reliability pillar of the AWS Well-Architected Framework?
7. Compra de instancias EC2 — Costo a largo plazo: A startup wants to provision an EC2 instance for the lowest possible cost for a long-term duration but needs to make sure that the instance would never be interrupted. As a Cloud Practitioner, which of the following options would you recommend?
8. Estrategia de migración — MySQL a administrado: An organization is currently operating MySQL databases on its own on-premises servers. To reduce the operational burden of database maintenance and management, the organization wants to move to a fully managed AWS database offering. Which migration strategy best aligns with this goal?
9. Mitigación de DDoS: Which AWS Service can be used to mitigate a Distributed Denial of Service (DDoS) attack?
10. Uso prohibido / IPs maliciosas de AWS: A cyber forensics team has detected that AWS owned IP-addresses are being used to carry out malicious attacks. As this constitutes prohibited use of AWS services, which of the following is the correct solution to address this issue? Migración de una startup desde on-premises a AWS Cloud (Select two):

* Pregunta: "A startup wants to migrate its data and applications from the on-premises data center to AWS Cloud. Which of the following options can be used by the startup to help with this migration? (Select two)"
* Respuestas correctas: Leverage AWS Professional Services to accelerate the infrastructure migration y Utilize AWS Partner Network (APN) to build a custom solution for this infrastructure migration.Conversation with Gemini

expert-aws-certified
Las dos opciones correctas son:

* Server administration
* Power/Cooling

Explicación
En una estimación de Total Cost of Ownership (TCO) para comparar una infraestructura on-premises frente a AWS Cloud, se consideran los costos directos e indirectos de operar y mantener el entorno actual:

* Server administration (Administración de servidores): Incluye la mano de obra de TI necesaria para gestionar, parchear y mantener servidores físicos o virtuales.
* Power/Cooling (Energía y refrigeración): Forma parte de los costos de instalaciones y centros de datos (facilities), un componente clásico del TCO on-premises que se reduce o elimina al migrar a AWS.

Por qué se descartan las demás

* Number of end-users: No es un factor de infraestructura base para calcular el TCO on-premises (aunque puede influir indirectamente en licencias o demanda).
* Application advertising: Es un gasto de marketing/negocio, no un costo de infraestructura TI.
* Electronic equipment at office: Equipos de oficina del usuario final (como laptops o periféricos) no forman parte del alcance típico de TCO de infraestructura de centro de datos a migrar.

necesito primero que traduzcas la pregunta y despues si me das las explciaciones gracias
Traducción de la pregunta
«A una empresa le gustaría mover su infraestructura a AWS Cloud. ¿Cuál de los siguientes elementos debería incluirse en la estimación del Costo Total de Propiedad (TCO)? (Selecciona DOS)»   
Captura de pantalla 2026-12-20 a la(s) 10.12.04 p.m..png

Opciones:

* Server administration: Administración de servidores
* Number of end-users: Número de usuarios finales
* Power/Cooling: Energía/Refrigeración
* Application advertising: Publicidad de la aplicación
* Electronic equipment at office: Equipos electrónicos en la oficina

Captura de pantalla 2026-12-20 a la(s) 10.12.04 p.m..png
Respuesta correcta

* Server administration
* Power/Cooling

Captura de pantalla 2026-12-20 a la(s) 10.12.04 p.m..png
Explicación
En una estimación de Total Cost of Ownership (TCO) para evaluar la migración desde un entorno on-premises hacia AWS, se contabilizan los costos asociados a operar y mantener la infraestructura actual:

* Server administration: Incluye el esfuerzo y la mano de obra de TI necesarios para administrar, parchear y sostener servidores.
* Power/Cooling: Corresponde a los costos de instalaciones y centros de datos (electricidad y climatización) que se reducen o desaparecen al delegar la infraestructura física en AWS.

Por qué se descartan las demás

* Number of end-users: No es un rubro base de infraestructura en el cálculo de TCO del centro de datos (aunque puede relacionarse indirectamente con demanda o licencias).
* Application advertising: Es un gasto comercial/de marketing, no un costo de infraestructura TI.
* Electronic equipment at office: El hardware de puesto de trabajo en oficinas (como equipos de usuarios) no corresponde al alcance típico de TCO de infraestructura a migrar.

∑
Traducción de la pregunta
«Una empresa de medios quiere habilitar sugerencias de contenido personalizadas para los usuarios de su plataforma de streaming de películas. ¿Qué servicio de AWS puede proporcionar estas recomendaciones personalizadas basándose en datos históricos?»   

Opciones:

* Amazon SageMaker
* Amazon Customize
* Amazon Personalize
* Amazon Comprehend   
Captura de pantalla 2026-12-20 a la(s) 10.14.09 p.m..png

Respuesta correcta

* Amazon Personalize

Captura de pantalla 2026-12-20 a la(s) 10.14.09 p.m..png
Explicación
Amazon Personalize es el servicio gestionado de AWS diseñado específicamente para crear sistemas de recomendaciones en tiempo real y personalización (como sugerencias de películas, productos o artículos) a partir de datos históricos y de comportamiento de los usuarios, sin necesidad de construir los modelos desde cero.
Por qué se descartan las demás

* Amazon SageMaker: Sirve para construir, entrenar y desplegar modelos de machine learning personalizados de propósito general; requiere mucho más trabajo manual que usar un servicio especializado en recomendaciones.
* Amazon Customize: No es un servicio estándar de AWS para este caso (es un distractor típico de examen).
* Amazon Comprehend: Es un servicio de procesamiento de lenguaje natural (NLP) para analizar texto (sentimientos, entidades, temas), no un motor de recomendaciones personalizadas.

Traducción de la pregunta
«Pregunta 4: Una startup quiere monitorear sus costos en AWS Cloud y elegir un Savings Plan óptimo. Como Cloud Practitioner, ¿qué servicio de AWS utilizarías?»
Opciones:

* AWS Cost Explorer
* AWS Cost & Usage Report (AWS CUR)
* AWS Budgets
* AWS Pricing Calculator   
Captura de pantalla 2026-12-20 a la(s) 10.15.30 p.m..png

Respuesta correcta

* AWS Cost Explorer

Captura de pantalla 2026-12-20 a la(s) 10.15.30 p.m..png
Explicación
AWS Cost Explorer te permite visualizar, analizar y monitorear tus costos y uso de AWS a lo largo del tiempo, además de incluir recomendaciones de Savings Plans (y Reserved Instances) basadas en tu historial de consumo para elegir el compromiso más conveniente.
Por qué se descartan las demás

* AWS Cost & Usage Report (AWS CUR): Entrega los datos de facturación y uso más detallados a nivel de granularidad en Amazon S3 para análisis avanzados (por ejemplo, con Athena o BI), no es la herramienta principal interactiva para obtener recomendaciones directas de Savings Plans.
* AWS Budgets: Sirve para definir presupuestos y recibir alertas cuando el gasto o uso supera (o se proyecta que superará) un umbral, no para recomendar Savings Plans.
* AWS Pricing Calculator: Estima costos de arquitecturas antes de desplegarlas o para escenarios hipotéticos, pero no analiza el uso real de tu cuenta para recomendar un Savings Plan óptimo.

Traducción de la pregunta
«Pregunta 7: ¿Cuál de las siguientes afirmaciones es una buena práctica de AWS al diseñar arquitecturas para la nube?»
Opciones:

* Servers, not services: Servidores, no servicios
* Automation: Automatización
* Security comes last: La seguridad va al final
* Close coupling: Acoplamiento estrecho   
Captura de pantalla 2026-12-20 a la(s) 10.18.14 p.m..png

Respuesta correcta

* Automation

Captura de pantalla 2026-12-20 a la(s) 10.18.14 p.m..png
Explicación
La automatización es un pilar clave de las buenas prácticas de AWS (y del AWS Well-Architected Framework), ya que permite aprovisionar, probar, escalar y recuperar infraestructura de forma repetible, reduciendo errores humanos y costos operativos.
Por qué se descartan las demás

* Servers, not services: En la nube se promueve lo contrario: priorizar servicios gestionados o serverless (cuando aplique) para reducir la carga operativa de administrar servidores.
* Security comes last: La seguridad debe integrarse desde el inicio (security by design) y en todas las capas, nunca dejarse para el final.
* Close coupling: AWS recomienda el bajo acoplamiento (loose coupling), por ejemplo usando colas o eventos, para que el fallo o la carga de un componente no tumbe al resto del sistema.

Traducción de la pregunta
«¿Qué herramienta de control de seguridad se puede usar para denegar el tráfico desde una dirección IP específica?»
Opciones:

* Network Access Control List (network ACL): Lista de control de acceso a la red
* Amazon GuardDuty
* Security Group: Grupo de seguridad
* VPC Flow Logs: Registros de flujo de VPC   
Captura de pantalla 2026-12-20 a la(s) 10.20.38 p.m..png

Respuesta correcta

* Network Access Control List (network ACL)

Captura de pantalla 2026-12-20 a la(s) 10.20.38 p.m..png
Explicación
Una Network ACL (NACL) opera a nivel de subred en una VPC y soporta explícitamente reglas de ALLOW (permitir) y DENY (denegar), por lo que es la herramienta adecuada para bloquear una dirección IP específica.
Por qué se descartan las demás

* Amazon GuardDuty: Es un servicio de detección inteligente de amenazas (monitorea logs y actividad anómala), no una lista de control para denegar tráfico por IP directamente.
* Security Group: Opera a nivel de instancia/ENI, es stateful y solo permite reglas de ALLOW (no soporta reglas explícitas de DENY).
* VPC Flow Logs: Sirven para registrar y auditar el tráfico de red (aceptado o rechazado), no para bloquearlo.

Traducción de la pregunta
«¿Cuál de las siguientes afirmaciones es CORRECTA respecto al alcance de una Amazon Virtual Private Cloud (VPC)?»
Opciones:

* A VPC spans all AWS regions within an Availability Zone (AZ): Una VPC abarca todas las regiones de AWS dentro de una Zona de Disponibilidad (AZ).
* A VPC spans all Availability Zones (AZs) within an AWS region: Una VPC abarca todas las Zonas de Disponibilidad (AZ) dentro de una región de AWS.
* A VPC spans all Availability Zones (AZs) in all AWS regions: Una VPC abarca todas las Zonas de Disponibilidad (AZ) en todas las regiones de AWS.
* Amazon VPC spans all subnets in all AWS regions: Amazon VPC abarca todas las subredes en todas las regiones de AWS.   
Captura de pantalla 2026-12-20 a la(s) 10.22.14 p.m..png

Respuesta correcta

* A VPC spans all Availability Zones (AZs) within an AWS region

Captura de pantalla 2026-12-20 a la(s) 10.22.14 p.m..png
Explicación
Una VPC es un recurso regional, no global: pertenece a una única región de AWS y puede abarcar todas las Zonas de Disponibilidad (AZ) que existan dentro de esa región (mientras que cada subred sí pertenece a una sola AZ).
Por qué se descartan las demás

* A VPC spans all AWS regions within an Availability Zone (AZ): Invierte la jerarquía; las AZ están dentro de las regiones, no al revés.
* A VPC spans all Availability Zones (AZs) in all AWS regions: Una VPC no se extiende de forma nativa a todas las regiones de AWS.
* Amazon VPC spans all subnets in all AWS regions: Tampoco abarca subredes de otras regiones.

Traducción de la pregunta
«¿Cuál de los siguientes planes de soporte de AWS es el MÁS rentable para obtener soporte técnico mejorado por parte de Cloud Support Engineers?»
Opciones:

* AWS Business Support: Soporte empresarial de AWS
* AWS Basic Support: Soporte básico de AWS
* AWS Developer Support: Soporte para desarrolladores de AWS
* AWS Enterprise Support: Soporte empresarial avanzado / corporativo de AWS   
Captura de pantalla 2026-12-20 a la(s) 10.24.13 p.m..png

Respuesta correcta

* AWS Developer Support (vas por buen camino, ya la tenías marcada en la captura).

Captura de pantalla 2026-12-20 a la(s) 10.24.13 p.m..png
Explicación
AWS Developer Support es el plan de pago más económico que incluye acceso a Cloud Support Engineers (por correo electrónico/chat en horario comercial) para consultas de arquitectura y solución de problemas en entornos de prueba o desarrollo.
Por qué se descartan las demás

* AWS Business Support: Incluye soporte técnico 24/7 por teléfono, chat y correo con tiempos de respuesta más rápidos y acceso a más revisiones de Trusted Advisor, pero es considerablemente más costoso que Developer.
* AWS Basic Support: Es gratuito y solo cubre atención a cuentas, facturación, límites de servicio y documentación; no incluye soporte técnico de ingenieros.
* AWS Enterprise Support: Está orientado a cargas críticas en producción con TAM (Technical Account Manager) y soporte 24/7 de máxima prioridad, por lo que es el más costoso de los planes estándar.

Toda la razón — me equivoqué en la respuesta anterior y te pido disculpas por hacerte perder ese acierto.   
Captura de pantalla 2026-12-20 a la(s) 10.24.13 p.m..png+ 1

Por qué la pregunta marca AWS Business Support
En la terminología de los bancos de preguntas de AWS Cloud Practitioner, cuando el enunciado pide "enhanced technical support" (soporte técnico mejorado/avanzado) con Cloud Support Engineers, la clave suele estar en la cobertura operativa real:

* AWS Business Support: Es el primer plan que ofrece soporte 24/7 por teléfono, chat y correo con Cloud Support Engineers, arquitectura/casos de uso en producción y tiempos de respuesta con SLA mucho más estrictos. Por eso, en este tipo de preguntas de examen, se considera el punto de entrada rentable para "soporte técnico mejorado".
* AWS Developer Support: Sí es más barato en precio absoluto, pero su soporte es más limitado (horario comercial, sin cobertura 24/7 ni enfoque de producción crítica), por lo que el banco de preguntas lo descarta frente al adjetivo enhanced.

Tip para el examen
Si ves Developer en una pregunta, suele asociarse a "lowest-cost paid plan for email/chat guidance in dev/test". Si ves 24/7, production workloads o enhanced/full soporte técnico, ve directo por Business Support.   
Captura de pantalla 2026-12-20 a la(s) 10.24.13 p.m..png+ 1

¿Seguimos con la siguiente pregunta del simulacro?
expert-aws-certified
Traducción de la pregunta
«Pregunta 12: ¿Cuál de los siguientes servicios de AWS se puede utilizar para generar, usar y administrar claves de cifrado en AWS Cloud?»   
Captura de pantalla 2026-12-20 a la(s) 10.27.28 p.m..png

Opciones:

* AWS Secrets Manager
* AWS GuardDuty
* AWS CloudHSM
* Amazon Inspector

Captura de pantalla 2026-12-20 a la(s) 10.27.28 p.m..png
Respuesta correcta

* AWS CloudHSM

Captura de pantalla 2026-12-20 a la(s) 10.27.28 p.m..png
Explicación
AWS CloudHSM proporciona módulos de seguridad por hardware (HSM) dedicados y gestionados en la nube, validados bajo estándares como FIPS 140-3 Nivel 3, que permiten generar, almacenar, usar y administrar claves de cifrado bajo control exclusivo de tu organización. (En el ecosistema de AWS, AWS KMS es el servicio gestionado más habitual para claves, pero entre las opciones de esta captura la correcta es AWS CloudHSM.)   
Captura de pantalla 2026-12-20 a la(s) 10.27.28 p.m..png

Por qué se descartan las demás

* AWS Secrets Manager: Está enfocado en almacenar, rotar y recuperar secretos (como contraseñas de bases de datos, API keys o tokens), no en administrar HSM dedicados para claves de cifrado.
* AWS GuardDuty: Es un servicio de detección inteligente de amenazas que analiza registros y actividad anómala.
* Amazon Inspector: Es un servicio de evaluación automatizada de vulnerabilidades y exposición de seguridad en cargas de trabajo (como EC2, contenedores o funciones Lambda).

Traducción de la pregunta
«¿Cuáles de las siguientes son ventajas de usar AWS Cloud? (Selecciona DOS)»
Opciones:

* AWS is responsible for security in the cloud: AWS es responsable de la seguridad en la nube
* Limited scaling: Escalabilidad limitada
* Stop guessing about capacity: Dejar de adivinar la capacidad
* Trade operational expense for capital expense: Cambiar gasto operativo por gasto de capital
* Increase speed and agility: Aumentar la velocidad y la agilidad   
Captura de pantalla 2026-12-20 a la(s) 10.28.28 p.m..png

Respuestas correctas

* Stop guessing about capacity
* Increase speed and agility   
Captura de pantalla 2026-12-20 a la(s) 10.28.28 p.m..png

Explicación
En AWS Cloud, dos de las ventajas clásicas de cómputo en la nube son:

* Stop guessing about capacity: Puedes aprovisionar y ajustar recursos bajo demanda según el tráfico real, sin sobreprovisionar ni quedarte corto antes de lanzar.
* Increase speed and agility: Al tener infraestructura y servicios listos en minutos, los equipos pueden experimentar, iterar y desplegar más rápido.

Por qué se descartan las demás

* AWS is responsible for security in the cloud: Es falso según el modelo de responsabilidad compartida; AWS es responsable de la seguridad de la nube (of the cloud), mientras que tú eres responsable de la seguridad en la nube (in the cloud).
* Limited scaling: Es lo contrario a una ventaja; la nube ofrece escalabilidad elástica y amplia, no limitada.
* Trade operational expense for capital expense: Está invertido; la nube permite cambiar gastos de capital (CapEx, por adelantado en hardware) por gastos operativos (OpEx, pago por uso).

expert-aws-certified
Traducción de la pregunta
«Pregunta 14: Una startup en crecimiento tiene problemas para identificar y proteger datos sensibles a gran escala. ¿Qué servicio totalmente administrado de AWS puede ayudar con esta tarea?»
Opciones:

* AWS Artifact
* AWS Secrets Manager
* AWS Key Management Service (AWS KMS)
* Amazon Macie   
Captura de pantalla 2026-12-20 a la(s) 10.29.26 p.m..png

Respuesta correcta

* Amazon Macie

Captura de pantalla 2026-12-20 a la(s) 10.29.26 p.m..png
Explicación
Amazon Macie es un servicio totalmente administrado de seguridad y privacidad de datos que utiliza machine learning y coincidencia de patrones para descubrir, clasificar y proteger datos sensibles (como información de identificación personal, PII) a gran escala, principalmente en Amazon S3.
Por qué se descartan las demás

* AWS Artifact: Proporciona informes de cumplimiento, certificaciones y acuerdos de seguridad de AWS bajo demanda (no escanea ni clasifica datos sensibles de tu empresa).
* AWS Secrets Manager: Almacena, rota y gestiona secretos (contraseñas, tokens, claves de API), no identifica datos sensibles masivos en repositorios.
* AWS Key Management Service (AWS KMS): Crea y controla claves criptográficas para cifrar datos, pero no descubre ni clasifica qué archivos contienen datos sensibles.

expert-aws-certified
Traducción de la pregunta
«Pregunta 15: A una corporación le gustaría simplificar la administración de accesos a múltiples cuentas de AWS, así como facilitar el inicio de sesión único (AWS SSO) a sus cuentas de AWS. Como Cloud Practitioner, ¿qué servicio de AWS usarías para esta tarea?»   
Captura de pantalla 2026-12-20 a la(s) 10.32.34 p.m..png

Opciones:

* AWS Identity and Access Management (AWS IAM)
* AWS IAM Identity Center
* AWS Cognito
* AWS Command Line Interface (CLI)

Captura de pantalla 2026-12-20 a la(s) 10.32.34 p.m..png
Respuesta correcta

* AWS IAM Identity Center

Captura de pantalla 2026-12-20 a la(s) 10.32.34 p.m..png
Explicación
AWS IAM Identity Center (antes conocido como AWS Single Sign-On / AWS SSO) es el servicio recomendado para administrar de forma centralizada el acceso de los usuarios a múltiples cuentas de AWS y aplicaciones en la nube, integrándose con proveedores de identidad externos o su propio directorio.
Por qué se descartan las demás

* AWS Identity and Access Management (AWS IAM): Administra identidades y permisos principalmente a nivel de una cuenta individual (usuarios, roles, políticas); no es el mecanismo centralizado de SSO multi-cuenta que describe la pregunta.
* AWS Cognito: Sirve para autenticación, autorización y gestión de usuarios en aplicaciones web y móviles (clientes finales), no para gobernanza SSO de empleados hacia cuentas de AWS.
* AWS Command Line Interface (CLI): Es una herramienta de línea de comandos para interactuar con los servicios de AWS, no un servicio de identidad o SSO.

expert-aws-certified
Traducción de la pregunta
«Según el AWS Well-Architected Framework, ¿cuáles de las siguientes afirmaciones son recomendaciones dentro del pilar de Excelencia Operativa (Operational Excellence)? (Selecciona dos)»   
Captura de pantalla 2026-12-20 a la(s) 10.34.16 p.m..png

Opciones:

* Make frequent, small, reversible changes: Realizar cambios frecuentes, pequeños y reversibles
* Enable traceability: Habilitar la trazabilidad
* Automatically recover from failure: Recuperarse automáticamente ante fallos
* Anticipate failure: Anticiparse a los fallos
* Use serverless architectures: Usar arquitecturas serverless

Captura de pantalla 2026-12-20 a la(s) 10.34.16 p.m..png
Respuestas correctas

* Make frequent, small, reversible changes
* Enable traceability

Captura de pantalla 2026-12-20 a la(s) 10.34.16 p.m..png
Explicación
El pilar de Excelencia Operativa (Operational Excellence) se centra en ejecutar y monitorear sistemas para aportar valor de negocio y mejorar continuamente los procesos y procedimientos:

* Make frequent, small, reversible changes: Permite aislar fallos con rapidez, revertir cambios sin impacto severo y facilitar la mejora continua.
* Enable traceability: Facilita auditar cambios, correlacionar telemetría/logs con despliegues y entender el origen de incidentes operativos.

Por qué se descartan las demás

* Automatically recover from failure y Anticipate failure: Son principios clásicos asociados principalmente al pilar de Fiabilidad (Reliability).
* Use serverless architectures: Es una decisión de diseño/optimización de cómputo (muy ligada a eficiencia de rendimiento y reducción de carga operativa), no uno de los principios rectores enumerados como recomendaciones centrales de Excelencia Operativa en este banco de preguntas.

dame el listado de todas la preguntas que te he pasado
Aquí tienes el listado de las 11 preguntas distintas que me compartiste (la captura de corrección del plan de soporte corresponde a la misma pregunta de esa serie):

1. TCO en migración a AWS (Selecciona DOS): Estimar qué elementos incluir en el Costo Total de Propiedad (TCO) al mover infraestructura a AWS Cloud.   
Captura de pantalla 2026-12-20 a la(s) 10.12.04 p.m..png

2. Recomendaciones personalizadas: Identificar qué servicio de AWS ofrece sugerencias de contenido personalizadas basadas en datos históricos para una plataforma de streaming.   
Captura de pantalla 2026-12-20 a la(s) 10.14.09 p.m..png

3. Pregunta 4 — Savings Plan: Elegir qué servicio de AWS usar para monitorear costos y seleccionar un Savings Plan óptimo en una startup.   
Captura de pantalla 2026-12-20 a la(s) 10.15.30 p.m..png

4. Pregunta 7 — Buenas prácticas de arquitectura: Señalar cuál afirmación es una buena práctica de AWS al diseñar en la nube.   
Captura de pantalla 2026-12-20 a la(s) 10.18.14 p.m..png

5. Denegar tráfico por IP: Determinar qué herramienta de control de seguridad bloquea el tráfico desde una dirección IP específica.   
Captura de pantalla 2026-12-20 a la(s) 10.20.38 p.m..png

6. Alcance de una VPC: Identificar la afirmación correcta sobre el alcance de una Amazon VPC respecto a regiones y Zonas de Disponibilidad (AZ).   
Captura de pantalla 2026-12-20 a la(s) 10.22.14 p.m..png

7. Plan de soporte rentable: Definir cuál plan de soporte de AWS es el más rentable para obtener soporte técnico mejorado con Cloud Support Engineers (incluye su captura de resultado/corrección).   
Captura de pantalla 2026-12-20 a la(s) 10.24.13 p.m..png+ 1

8. Pregunta 12 — Claves de cifrado: Reconocer qué servicio de AWS permite generar, usar y administrar claves de cifrado en la nube.   
Captura de pantalla 2026-12-20 a la(s) 10.27.28 p.m..png

9. Ventajas de AWS Cloud (Selecciona DOS): Elegir dos ventajas de usar AWS Cloud.   
Captura de pantalla 2026-12-20 a la(s) 10.28.28 p.m..png

10. Pregunta 14 — Datos sensibles a gran escala: Indicar qué servicio totalmente administrado ayuda a identificar y proteger datos sensibles.   
Captura de pantalla 2026-12-20 a la(s) 10.29.26 p.m..png

11. Pregunta 15 — Acceso multicuentas y SSO: Determinar qué servicio facilita la administración de accesos a múltiples cuentas de AWS y el inicio de sesión único (AWS SSO).   
Captura de pantalla 2026-12-20 a la(s) 10.32.34 p.m..png

12. Pilar de Excelencia Operativa (Selecciona DOS): Identificar dos recomendaciones del pilar Operational Excellence según el AWS Well-Architected Framework.   
Captura de pantalla 2026-12-20 a la(s) 10.34.16 p.m..png

Conversation with Gemini
expert-aws-certified
The correct answer is Hybrid Cloud.
Why Hybrid Cloud?
A hybrid cloud deployment model connects an organization's existing on-premises infrastructure (or private cloud) with public cloud services like AWS so they can operate as a unified environment. This lets you keep regulated or sensitive data in your own data center while still provisioning, scaling, and deploying workloads on AWS.
Why the other options don't fit

* Public Cloud: Applications and resources are deployed entirely in the cloud provider's shared infrastructure (no on-premises data center component).
* Private Cloud: Dedicated infrastructure used exclusively by one organization, which does not specifically describe combining it with AWS public cloud deployments.
* On-premises: Resources are hosted and managed strictly in your own local data center rather than deploying resources using AWS.

AWS exam tip (Cloud Practitioner / Solutions Architect)
When you see compliance, data residency, or existing hardware constraints paired with AWS services, look for AWS hybrid options such as AWS Outposts, AWS Direct Connect, AWS Storage Gateway, or Amazon EKS Anywhere.
dame el listado de todas la preguntas que te he pasado
En esta conversación solo me has pasado 1 pregunta (en la captura de pantalla):

1. A company needs to keep sensitive data in its own data center due to compliance but would still like to deploy resources using AWS. Which Cloud deployment model does this refer to? (Opciones: Public Cloud, Private Cloud, On-premises, Hybrid Cloud.)Pilar de Seguridad del AWS Well-Architected Framework
   * Según el AWS Well-Architected Framework, ¿cuál de las siguientes acciones se recomienda en el pilar de Seguridad? (According to the AWS Well-Architected Framework, which of the following action is recommended in the Security pillar?)
   * Opciones: Usar AWS Cost Explorer para ver y rastrear tu uso en detalle (Use AWS Cost Explorer to view and track your usage in detail); Usar AWS Key Management Service (AWS KMS) para cifrar datos (Use AWS Key Management Service (AWS KMS) to encrypt data); Usar Amazon CloudWatch para medir la eficiencia general (Use Amazon CloudWatch to measure overall efficiency); Usar AWS CloudFormation para automatizar las mejores prácticas de seguridad (Use AWS CloudFormation to automate security best practices).
Captura de pantalla 2026-12-21 a la(s) 7.27.56 p.m..png
2. Desplegar instancias EC2 en otra región
   * Una empresa con sede en Sídney aloja su aplicación en una instancia de Amazon EC2 en `ap-southeast-2` y desea desplegar las mismas instancias en `eu-south-1`. ¿Cuál entidad de AWS puede resolver este caso de uso? (A company based in Sydney hosts its application on an Amazon Elastic Compute Cloud (Amazon EC2) instance in ap-southeast-2. They would like to deploy the same Amazon EC2 instances in eu-south-1. Which of the following AWS entities can address this use case?)
Captura de pantalla 2026-12-21 a la(s) 7.29.27 p.m..png

   * Opciones: AWS Lambda; Instantáneas de volúmenes elásticos de Amazon EBS (Amazon EBS Elastic Volume snapshots); Imagen de máquina de Amazon (Amazon Machine Image (AMI)); Balanceo elástico de carga (Elastic Load Balancing (ELB)).
Captura de pantalla 2026-12-21 a la(s) 7.29.27 p.m..png

3. Almacenamiento de instantáneas de Amazon EBS
   * Una organización desea copiar datos entre diferentes Zonas de Disponibilidad (AZs) usando instantáneas de Amazon EBS. ¿Dónde se almacenan en la nube de AWS? (An organization would like to copy data across different Availability Zones (AZs) using Amazon EBS snapshots. Where are Amazon EBS snapshots stored in the AWS Cloud?)
   * Opciones: Amazon Simple Storage Service (Amazon S3); Amazon Elastic File System (Amazon EFS); Amazon Relational Database Service (Amazon RDS); Amazon Elastic Compute Cloud (Amazon EC2).
Captura de pantalla 2026-12-21 a la(s) 7.30.38 p.m..png
4. Pregunta 55 — Lo que NO es una función de Amazon Inspector
   * ¿Cuál de las siguientes opciones NO es una función de Amazon Inspector? (Which of the following options is NOT a feature of Amazon Inspector?)
   * Opciones: Rastrear cambios de configuración (Track configuration changes); Automatizar evaluaciones de seguridad (Automate security assessments); Analizar frente a accesibilidad de red no deseada (Analyze against unintended network accessibility); Inspeccionar sistemas operativos (SO) en ejecución frente a vulnerabilidades conocidas (Inspect running operating systems (OS) against known vulnerabilities).
Captura de pantalla 2026-12-21 a la(s) 7.31.12 p.m..png
5. Mejores prácticas con AWS Organizations (Selecciona DOS)
   * ¿Cuáles de las siguientes son mejores prácticas al usar AWS Organizations? (Which of the following are the best practices when using AWS Organizations? (Select TWO))
   * Opciones: Restringir los privilegios de las cuentas mediante SCP (Restrict account privileges using Service Control Policies (SCP)); Deshabilitar AWS CloudTrail en varias cuentas (Disable AWS CloudTrail on several accounts); Crear cuentas de AWS por departamento (Create AWS accounts per department); Nunca usar etiquetas para facturación (Never use tags for billing); No usar AWS Organizations para automatizar la creación de cuentas (Do not use AWS Organizations to automate AWS account creation).
Captura de pantalla 2026-12-21 a la(s) 7.31.58 p.m..png
6. Pregunta 59 — Ingeniería del caos (Chaos Engineering)
   * Una empresa planea implementar ingeniería del caos para exponer puntos ciegos de resiliencia. ¿Qué servicio de AWS ayudará con el menor esfuerzo? (A company is planning to implement Chaos Engineering to expose any blind spots that can disrupt the resiliency of the application. Which AWS service will help implement this requirement with the least effort?)
Captura de pantalla 2026-12-21 a la(s) 7.33.10 p.m..png

   * Opciones: Amazon GuardDuty; Amazon Inspector; AWS Trusted Advisor; AWS Fault Injection Simulator (AWS FIS).
Captura de pantalla 2026-12-21 a la(s) 7.33.10 p.m..png

7. Pregunta 60 — Modelo de Responsabilidad Compartida (Selecciona dos)
   * Según el Modelo de Responsabilidad Compartida de AWS, ¿cuáles son responsabilidades de AWS? (According to the AWS Shared Responsibility Model, which of the following are the responsibilities of AWS? (Select two))
   * Opciones: Operabilidad de la red (Network operability); Seguridad del centro de datos (Data center security); Configurar roles de IAM (Configuring IAM Roles); Cifrar los datos de la aplicación (Encrypting application data); Instalar parches de seguridad del SO invitado (Installing security patches of the guest operating system (OS)).
Captura de pantalla 2026-12-21 a la(s) 7.33.46 p.m..png
8. Administración centralizada de nodos
   * Un Cloud Practitioner desea ver, administrar y operar nodos de forma centralizada para identificar rápidamente problemas. ¿Qué servicio de AWS ayuda con esta tarea? (A Cloud Practitioner would like to centrally view, manage, and operate nodes to quickly identify any issues that might impact applications using those resources. Which AWS service can help with this task?)
   * Opciones: AWS Systems Manager; Amazon Inspector; AWS Trusted Advisor; Panel de salud de AWS - Estado de tu cuenta (AWS Health Dashboard - Your Account Health).
Captura de pantalla 2026-12-21 a la(s) 7.34.20 p.m..png
9. Configuración de cuentas y usuarios para empleados que viajan
   * Una empresa multinacional con empleados que viajan por oficinas en el mundo trasladó su infraestructura a AWS. ¿Cómo debería configurar las cuentas de AWS? (A multinational company has just moved its infrastructure to AWS Cloud and has employees traveling to different offices around the world. How should the company set the AWS accounts?)
   * Opciones: Crear un usuario de IAM por región (Create an IAM user for each user in each AWS region); No hay nada que hacer, AWS IAM es un servicio global (There is nothing to do, AWS Identity and Access Management (AWS IAM) is a global service); Crear permisos globales (Create global permissions so users can access resources from all around the world); Usar las cuentas de otros empleados al viajar (As employees travel, they can use other employees' accounts).
Captura de pantalla 2026-12-21 a la(s) 7.34.57 p.m..png
10. Pregunta 63 — Despliegue con plantillas y estimación de costos
   * Un Cloud Practitioner desea desplegar recursos idénticos en todas las regiones y cuentas usando plantillas mientras estima costos. ¿Qué servicio puede ayudar? (A Cloud Practitioner would like to deploy identical resources across all AWS regions and accounts using templates while estimating costs. Which AWS service can assist with this task?)
   * Opciones: Amazon LightSail; AWS CloudFormation; AWS Directory Service para Microsoft Active Directory (AWS Managed Microsoft AD); AWS CodeDeploy.
Captura de pantalla 2026-12-21 a la(s) 7.35.51 p.m..png
11. Transferencia segura en línea y respaldos incrementales desde on-premises
   * Una empresa necesita automatizar transferencias continuas en línea desde sistemas on-premises hacia AWS con respaldos incrementales. ¿Qué herramienta o servicio encaja mejor? (A company needs to use a secure online data transfer tool/service that can automate the ongoing transfers from on-premises systems into AWS while providing support for incremental data backups. Which AWS tool/service is an optimal fit for this requirement?)
Captura de pantalla 2026-12-21 a la(s) 7.36.44 p.m..png

   * Opciones: AWS Snowball; AWS DataSync; AWS Snowball Edge; AWS Storage Gateway.
Captura de pantalla 2026-12-21 a la(s) 7.36.44 p.m..png

12. Clase de S3 para respaldos secundarios óptimos en costo y acceso rápido
   * Una empresa en nube híbrida quiere almacenar copias de respaldo secundarias de datos on-premises. ¿Qué Storage Class de Amazon S3 usaría para costo óptimo y acceso rápido? (A company using a hybrid cloud would like to store secondary backup copies of the on-premises data. Which Amazon S3 Storage Class would you use for a cost-optimal yet rapid access solution?)
   * Opciones: Amazon S3 One Zone-IA; Amazon S3 Glacier Deep Archive; Amazon S3 Standard-IA; Amazon S3 Standard.
Captura de pantalla 2026-12-21 a la(s) 7.37.17 p.m..png
13. Fuentes de datos de Amazon Detective
   * ¿Qué fuentes de datos utiliza Amazon Detective para analizar eventos e identificar posibles problemas de seguridad? (Which of the following data sources are used by Amazon Detective to analyze events and identify potential security issues?)
   * Opciones: Registros de CloudWatch, CloudTrail y Inspector; Registros de CloudWatch, CloudTrail y S3 Access Logs; Registros de CloudTrail, VPC Flow Logs y hallazgos de GuardDuty; Registros de CloudWatch, VPC Flow Logs y hallazgos de GuardDuty.
Captura de pantalla 2026-12-21 a la(s) 7.39.34 p.m..png
14. AWS Control Tower y SCPs (Selecciona dos)
   * ¿Cuáles afirmaciones son correctas respecto a AWS Control Tower y las SCPs? (Which of the following statements are correct regarding the AWS Control Tower and Service Control Policies? (Select two))
   * Opciones: Las SCPs son un tipo de política de organización para administrar permisos; AWS Control Tower ofrece blueprints y guardrails para una landing zone; Las SCPs pueden otorgar permisos a las cuentas; Las SCPs por defecto afectan a todos los usuarios y requieren configurarse para cuentas miembro.
