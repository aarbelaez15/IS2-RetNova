# Documentación

Alejandro Arbeláez Hoyos

Este documento resume los datos de **6 archivos Excel** ubicados en `IS2-RetNova`.

## 🧭 Índice

- [AlternativaSoluciónSeleccionada](#alternativasoluciónseleccionada)
- [atributoslistado](#atributoslistado)
- [DiagramaComponentes](#diagramacomponentes)
- [DiagramaPaquetes](#diagramapaquetes)
- [DiagramaSecuencia](#diagramasecuencia)
- [DriversArquitectónicos](#driversarquitectónicos)

---

## 📁 AlternativaSoluciónSeleccionada

[Abrir archivo Excel](./AlternativaSoluciónSeleccionada.xlsx)

Contiene **6 hojas**:

- [Arquitectura de referencia](#alternativasoluciónseleccionada-arquitectura-de-referencia)
- [Arquetipo de referencia](#alternativasoluciónseleccionada-arquetipo-de-referencia)
- [AlternativaSoluciónSeleccionada](#alternativasoluciónseleccionada-alternativasoluciónseleccionada)
- [BloquesConstrucciónAdoptados](#alternativasoluciónseleccionada-bloquesconstrucciónadoptados)
- [BloquesConstrucciónDesarrollado](#alternativasoluciónseleccionada-bloquesconstruccióndesarrollado)
- [Valores](#alternativasoluciónseleccionada-valores)

### 🧾 Hoja: `Arquitectura de referencia`
<a name="alternativasoluciónseleccionada-arquitectura-de-referencia"></a>

[Abrir imagen ](./imagenes/Arquetipo.png)

### 🧾 Hoja: `Arquetipo de referencia`
<a name="alternativasoluciónseleccionada-arquetipo-de-referencia"></a>

[Abrir imagen ](./imagenes/ArquetipoReferencia.png)

### 🧾 Hoja: `AlternativaSoluciónSeleccionada`
<a name="alternativasoluciónseleccionada-alternativasoluciónseleccionada"></a>

| Componente | Tipo componente | Descripción | Justificación | ¿Es un bloque de construcción? | Tipo Componente Construcción |
| --- | --- | --- | --- | --- | --- |
| Front-End | Desarrollo propio | Interfaz visual que usan los usuarios (Administrador, Solicitante, Líder de equipo y Equipo de trabajo). Permite autenticarse, crear y gestionar retos, cambiar estados y agregar observaciones. | Es esencial para la interacción de todos los roles del sistema. Facilita la comunicación con el backend mediante HTTPS y garantiza la usabilidad del sistema. | Sí | Core |
| API Gateway | Componente adoptado | Punto central que recibe todas las solicitudes externas, aplica políticas de seguridad, y enruta las peticiones a los microservicios correspondientes. | Asegura un control unificado del tráfico, autentica peticiones y mejora la escalabilidad del sistema. | Sí | Genérico |
| WAF (Web Application Firewall) | Componente adoptado | Filtra y protege las comunicaciones HTTP/HTTPS contra ataques comunes como inyección SQL, XSS o denegación de servicio. | Proporciona una capa adicional de seguridad que mitiga amenazas antes de llegar al backend o a los microservicios. | Sí | Genérico |
| Identity Provider (Autenticación y Autorización) | Componente adoptado | Gestiona la identidad y los permisos de los usuarios según su rol (Administrador, Solicitante, Líder, Equipo). | Garantiza autenticación segura y control de acceso basado en roles, requisito clave para la operación del sistema. | Sí | Genérico |
| Baúl de Llaves (Key Vault) | Componente adoptado | Almacena de forma segura claves, tokens y certificados usados por los microservicios y la base de datos. | Permite proteger credenciales y secretos, mejorando la seguridad general del sistema. | Sí | Genérico |

---

### 🧾 Hoja: `BloquesConstrucciónAdoptados`
<a name="alternativasoluciónseleccionada-bloquesconstrucciónadoptados"></a>

| Componente | ¿Componente de Pago? | Fabricante | Producto | Versión | Protocolo de comunicación | Justificación | Tipo Bloque Construcción |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CDN | NO | AWS | Amazon CloudFront | Latest | HTTPS | Distribuye contenido estático del Front-End, mejorando rendimiento, disponibilidad y reduciendo latencia. | Genérico |
| WAF (Web Application Firewall) | NO | AWS | AWS WAF | Latest | HTTPS | Protege la aplicación frente a ataques comunes (SQLi, XSS, DoS), asegurando las peticiones antes de llegar a la capa de negocio. | Genérico |
| API Gateway | NO | AWS / NGINX / Kong | API Gateway | Latest | HTTPS | Gestiona el tráfico hacia los microservicios, aplicando políticas de autenticación, control de tráfico y rate limiting. | Genérico |
| Identity Provider | NO | AWS Cognito / Keycloak / Auth0 | Identity & Access Management | Latest | HTTPS | Centraliza autenticación y autorización de usuarios según su rol (Administrador, Solicitante, Líder, Equipo). | Genérico |
| Baúl de Llaves (Key Vault) | NO | AWS | AWS Secrets Manager | Latest | HTTPS | Permite almacenar credenciales y claves sensibles de forma segura para los microservicios y base de datos. | Genérico |

---

### 🧾 Hoja: `BloquesConstrucciónDesarrollado`
<a name="alternativasoluciónseleccionada-bloquesconstruccióndesarrollado"></a>

| Componente | ¿Componente de Pago? | Tipo | Fabricante | Producto | Versión | Descripción | Justificación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Front-End | NO | Python | Streamlit | Latest | HTTPS | Desarrollado en Python con Streamlit, ofrece una interfaz interactiva y moderna para todos los roles del sistema. Permite visualizar, crear y gestionar retos. | Core |
| Microservicio “Solicitar Retos” | NO | Python | FastAPI | Latest | HTTPS | Servicio que permite al Solicitante crear solicitudes de retos, registrar detalles y enviarlas al líder correspondiente. | Core |
| Microservicio “Asignar Retos” | NO | Python | FastAPI | Latest | HTTPS | Servicio que gestiona las asignaciones realizadas por el Líder de equipo, incluyendo fechas, estados y miembros responsables. | Core |
| Microservicio “Cambiar Estado” | NO | Python | FastAPI | Latest | HTTPS | Servicio que permite al Equipo de trabajo actualizar el estado de los retos asignados y agregar observaciones. | Core |
| Catálogo de Mensajes | NO | Python | Módulo interno (JSON / REST API) | Latest | HTTPS | Centraliza los mensajes de validación, errores y notificaciones para mantener coherencia en la comunicación del sistema. | Común |

---

### 🧾 Hoja: `Valores`
<a name="alternativasoluciónseleccionada-valores"></a>

| Valores | Tipo Driver | Respuesta | Ponderación | Tipo bloque construcción |
| --- | --- | --- | --- | --- |
| Desarrollo propio | Atributo de Calidad | SI | 1 | Core |
| Componente adoptado | Funcionalidad Crítica | NO | 2 | Soporte |
|  |  |  | 3 | Genérico |
|  |  |  | 4 |  |
|  |  |  | 5 |  |

---

---

## 📁 atributoslistado

[Abrir archivo Excel](./atributoslistado.xlsx)

Contiene **6 hojas**:

- [Atributos de calidad](#atributoslistado-atributos-de-calidad)
- [5. Capacidad para ser auditado](#atributoslistado-5.-capacidad-para-ser-auditado)
- [4. Experiencia de usuario](#atributoslistado-4.-experiencia-de-usuario)
- [3. Disponibilidad](#atributoslistado-3.-disponibilidad)
- [2. Confiabilidad](#atributoslistado-2.-confiabilidad)
- [1. Seguridad](#atributoslistado-1.-seguridad)

### 🧾 Hoja: `Atributos de calidad`
<a name="atributoslistado-atributos-de-calidad"></a>

| Atributos Calidad |
| --- |
| Seguridad |
| Confiabilidad |
| Disponibilidad |
| Experiencia de usuario/Usabilidad |
| Capacidad para ser auditado |

---

### 🧾 Hoja: `5. Capacidad para ser auditado`
<a name="atributoslistado-5.-capacidad-para-ser-auditado"></a>

| Unnamed: 0 | Unnamed: 1 |
| --- | --- |
| ¿Auditar retos asignación de retos y desarrollados diariamente?  | SI |
| ¿Auditar creación/edición/eliminación/asignación/cambio de estado/exportaciones? | SI |
| ¿Auditar inicios/cierres de sesión, intentos fallidos y cambios de permisos? | SI |
| ¿Auditar lectura de registros sensibles (quién vio qué y cuándo)? | NO |
| ¿Campos de auditoría: quién, cuándo, desde dónde (IP/UA), antes/después? | NO |

---

### 🧾 Hoja: `4. Experiencia de usuario`
<a name="atributoslistado-4.-experiencia-de-usuario"></a>

| ¿Interfaz responsiva (móvil/tablet/desktop) y soporte a navegadores específicos? | NO | Unnamed: 2 |
| --- | --- | --- |
| ¿Tema claro/oscuro seleccionable? | NO |  |
| ¿El sistema debe tener colorimetría corporativa, logo? | SI |  |
| ¿Debe contener un calendario para la asignación)? | SI | El usuario ingrese desde su rol asignado y valida que tenga un calendario para la asignación de retos |
| ¿Accesibilidad: WCAG 2.1 AA (contraste, teclado, lectores de pantalla, foco visible)? | NO |  |
| ¿Onboarding con guías interactivas, tooltips y tours? | NO |  |

---

### 🧾 Hoja: `3. Disponibilidad`
<a name="atributoslistado-3.-disponibilidad"></a>

| ¿24x7 o ventanas de mantenimiento planificadas? ¿Cuándo? | SI |
| --- | --- |
| ¿Objetivo de disponibilidad (p. ej., 99.5%, 99.9%)? | NO |
| ¿Estrategia de alta disponibilidad (nodos redundantes, multi-AZ)? | NO |
| ¿Monitoreo de uptime y alertas (correo, Teams/Slack, SMS)? | NO |
| ¿Balanceador de carga y detección de fallos? | NO |
| ¿Mantenimiento sin caída (blue/green, rolling updates)? | NO |

---

### 🧾 Hoja: `2. Confiabilidad`
<a name="atributoslistado-2.-confiabilidad"></a>

| ¿Backups automáticos de base de datos?  | SI |
| --- | --- |
| ¿Puntos de recuperación (PITR) en PostgreSQL habilitados? | NO |
| ¿Replicación en frío/caliente y failover automático/manual? | NO |
| ¿Tiempo máximo de inactividad aceptable (SLA/SLO)? | NO |
| ¿Validaciones de negocio para evitar estados inválidos de retos? | SI |
| ¿Retries e idempotencia en operaciones críticas (asignar, cambiar estado)? | NO |

---

### 🧾 Hoja: `1. Seguridad`
<a name="atributoslistado-1.-seguridad"></a>

| ¿Desea que el sistema tenga autenticación por usuario y contraseña? | SI | Ingrese a la aplicación con su usuario y contraseña (El sistema valida, el inicio de sesión es correcto, Ingresa a la aplicación), Ingrese a la aplicación con su usuario y contraseña (El sistema valida, el inicio de sesión es incorrecto, Sale una alerta de Inicio de Sesión Fallido) |
| --- | --- | --- |
| ¿Desea que el sistema soporte autenticación de dos factores (2FA) por app o SMS? | NO |  |
| ¿Desea permitir inicio de sesión con terceros (Google, Microsoft, LinkedIn, GitHub)? | NO |  |
| ¿Requiere SSO (SAML/OAuth2/OIDC) con el directorio corporativo (Azure AD/LDAP)? | NO |  |
| ¿Contraseñas con requisitos mínimos (longitud, mayúsculas, números, símbolos)? | SI | Ingrese la contraseña con carácteres especiales, Ingrese la contraseña con carácteres simples |
| ¿Caducidad de contraseñas (p. ej., cada 90 días)? | NO |  |

---

---

## 📁 DiagramaComponentes

[Abrir archivo Excel](./DiagramaComponentes.xlsx)

Contiene **2 hojas**:

- [Diagrama Componentes](#diagramacomponentes-diagrama-componentes)
- [Componentes](#diagramacomponentes-componentes)

### 🧾 Hoja: `Diagrama Componentes`
<a name="diagramacomponentes-diagrama-componentes"></a>

[Abrir imagen ](./imagenes/componentes.png)

---

### 🧾 Hoja: `Componentes`
<a name="diagramacomponentes-componentes"></a>

| Diagrama | Componentes | Unnamed: 2 | Unnamed: 3 | Unnamed: 4 |
| --- | --- | --- | --- | --- |
| Componente: | Arquetipo general |  |  |  |
| Descripción: | Diagrama que muestra el 100 % de los componentes que serán construidos o adoptados para la implementación del microservicio RetNova bajo FastAPI y PostgreSQL. relacionados. |  |  |  |
| Componente | Descripción | Motivación | Depende/Usa | Tipo Componente |
| RetNova | Componente principal del sistema que agrupa toda la lógica del dominio, la capa de aplicación, infraestructura e interfaces. Implementa la arquitectura limpia. | Representa el microservicio desarrollado bajo el patrón de arquitectura limpia, centralizando la lógica de negocio y la comunicación con los demás componentes. | FastAPI, Psycopg2, PostgreSQL, Python | Componente a desarrollar |
| FastAPI 0.1 | Framework de desarrollo web moderno y asíncrono para construir servicios RESTful. | Acelera el desarrollo de la API y maneja la comunicación HTTP, serialización, validación y documentación automática. | Python 3.9+ | Framework/Acelerador |

---

---

## 📁 DiagramaPaquetes

[Abrir archivo Excel](./DiagramaPaquetes.xlsx)

Contiene **2 hojas**:

- [Diagrama Paquetes](#diagramapaquetes-diagrama-paquetes)
- [Paquetes](#diagramapaquetes-paquetes)

### 🧾 Hoja: `Diagrama Paquetes`
<a name="diagramapaquetes-diagrama-paquetes"></a>

[Abrir imagen ](./imagenes/paquetes.png)

---

### 🧾 Hoja: `Paquetes`
<a name="diagramapaquetes-paquetes"></a>

| Diagrama | Paquetes | Unnamed: 2 | Unnamed: 3 |
| --- | --- | --- | --- |
| Componente: | Arquitectura general RetNova |  |  |
| Descripción: | Diagrama que muestra la distribución de paquetes en la aplicación RetNova, orientada a una estrategia de arquitectura limpia (Clean Architecture) con separación por capas: dominio, aplicación, infraestructura e interfaces. |  |  |
| Paquete | Paquete padre | Descripción | Usa / Importa |
| co | (raíz) | Paquete raíz que representa el namespace organizacional de la solución. | — |
| edu | co | Indica que la solución pertenece a un entorno educativo. | — |

---

---

## 📁 DiagramaSecuencia

[Abrir archivo Excel](./DiagramaSecuencia.xlsx)

Contiene **2 hojas**:

- [Diagrama Secuencia](#diagramasecuencia-diagrama-secuencia)
- [Documentación](#diagramasecuencia-documentación)

### 🧾 Hoja: `Diagrama Secuencia`
<a name="diagramasecuencia-diagrama-secuencia"></a>

[Abrir imagen ](./imagenes/secuencia.png)

---

### 🧾 Hoja: `Documentación`
<a name="diagramasecuencia-documentación"></a>

| Diagrama | Secuencia | Unnamed: 2 | Unnamed: 3 |
| --- | --- | --- | --- |
| Transacción: | Secuencia de una transacción general |  |  |
| Descripción: | Modela una secuencia de una transacción general con el fin de poder mostrar cómo funciona la interacción entre las diferentes capas de la arquitectura definida. |  |  |
| Líneas de Tiempo |  |  |  |
| Nombre | Descripción |  |  |
| Usuario | Actor externo que realiza la solicitud para registrar un nuevo reto a través del frontend. |  |  |

---

---

## 📁 DriversArquitectónicos

[Abrir archivo Excel](./DriversArquitectónicos.xlsx)

Contiene **9 hojas**:

- [1. Trade-off extra](#driversarquitectónicos-1.-trade-off-extra)
- [2. Mapa de empatía](#driversarquitectónicos-2.-mapa-de-empatía)
- [3. Escenarios de calidad](#driversarquitectónicos-3.-escenarios-de-calidad)
- [3. 30% Escenarios](#driversarquitectónicos-3.-30%-escenarios)
- [4. Restricciones funcionales](#driversarquitectónicos-4.-restricciones-funcionales)
- [5. Restricciones técnicas Impue](#driversarquitectónicos-5.-restricciones-técnicas-impue)
- [6. Restricciones técnicas adopt](#driversarquitectónicos-6.-restricciones-técnicas-adopt)
- [Componentes](#driversarquitectónicos-componentes)
- [7. Restricciones de negocio](#driversarquitectónicos-7.-restricciones-de-negocio)

### 🧾 Hoja: `1. Trade-off extra`
<a name="driversarquitectónicos-1.-trade-off-extra"></a>

| Atributos de calidad | Priridad | <++++++++++Prioridad----------------> | Unnamed: 3 | Unnamed: 4 | Unnamed: 5 | Unnamed: 6 |
| --- | --- | --- | --- | --- | --- | --- |
|  |  | 1.0 | 2.0 | 3.0 | 4.0 | 5.0 |
| Seguridad | 1.0 |  |  |  |  |  |
| Usabilidad | 2.0 |  |  |  |  |  |
| Disponibilidad | 3.0 |  |  |  |  |  |
| Confiabilidad | 4.0 |  |  |  |  |  |

---

### 🧾 Hoja: `2. Mapa de empatía`
<a name="driversarquitectónicos-2.-mapa-de-empatía"></a>

| Atributos de calidad | Administrador | Solicitante de retos | Líder de equipo | Equipo de trabajo | Puntuación | Ponderado |
| --- | --- | --- | --- | --- | --- | --- |
| Usabilidad | 3 | 1 | 1 | 1 | 6 | 0.1 |
| Disponibilidad | 2 | 2 | 3 | 2 | 9 | 0.15 |
| Seguridad | 1 | 3 | 4 | 4 | 12 | 0.2 |
| Confiabilidad | 4 | 4 | 5 | 3 | 16 | 0.2666666667 |
| Capacidad para ser auditado | 5 | 5 | 2 | 5 | 17 | 0.2833333333 |

---

### 🧾 Hoja: `3. Escenarios de calidad`
<a name="driversarquitectónicos-3.-escenarios-de-calidad"></a>

| Atributo Calidad | Característica | Escenario calidad | Unnamed: 3 | Unnamed: 4 | Unnamed: 5 | Unnamed: 6 | Unnamed: 7 | Unnamed: 8 | Unnamed: 9 | Unnamed: 10 | Unnamed: 11 | Unnamed: 12 | Unnamed: 13 | Unnamed: 14 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Atributo Calidad | Característica | Identificador | Nombre | Tipo | Objetivo | Descripción | Criterio éxito | Fuente del estímulo | Estímulo | Ambiente | Artefacto | Respuesta | Medida de la respuesta | ¿Cumplió? |
| Seguridad | Autenticación con usuario y contraseña | ESC-CAL-Seguridad-0001 | Ingreso exitoso con credenciales válidas | Flujo básico | Permitir acceso solo a usuarios válidos | El usuario ingresa usuario y contraseña correctos y accede al sistema. | Se muestra la pantalla principal según su rol. | Usuario | Ingreso de credenciales válidas | Operación normal | Módulo de autenticación | Redirigir a página principal. | Usuario ingresa exitosamente. | No |
| Seguridad | Autenticación con usuario y contraseña | ESC-CAL-Seguridad-0002 | Ingreso fallido por credenciales incorrectas | Flujo alterno | Evitar acceso no autorizado | Usuario ingresa datos erróneos y sistema rechaza acceso. | Mensaje de error mostrado y sin acceso. | Usuario | Ingreso de credenciales incorrectas | Operación normal | Módulo de autenticación | Mostrar mensaje y bloquear acceso. | Intento fallido registrado y sin ingreso. | No |
| Seguridad | Autenticación con usuario y contraseña | ESC-CAL-Seguridad-0003 | Ingreso fallido por usuario inactivo | Flujo alterno | Evitar acceso de cuentas deshabilitadas | Usuario inactivo intenta ingresar. | Mensaje indica cuenta inactiva. | Usuario | Ingreso de credenciales válidas pero usuario inactivo | Operación normal | Módulo de autenticación | Bloquear acceso y mostrar mensaje. | Intento registrado y sin ingreso. | No |
| Seguridad | Reglas de contraseñas | ESC-CAL-Seguridad-0004 | Creación de contraseña válida | Flujo básico | Garantizar contraseñas seguras | Usuario define contraseña cumpliendo longitud y requisitos. | Sistema permite registro. | Usuario | Registro o cambio de contraseña | Operación normal | Módulo de autenticación | Validar contraseña y guardar. | Contraseña aceptada y registrada. | No |

---

### 🧾 Hoja: `3. 30% Escenarios`
<a name="driversarquitectónicos-3.-30%-escenarios"></a>

| Atributo Calidad | Característica | Escenario calidad | Unnamed: 3 | Unnamed: 4 | Unnamed: 5 | Unnamed: 6 | Unnamed: 7 | Unnamed: 8 | Unnamed: 9 | Unnamed: 10 | Unnamed: 11 | Unnamed: 12 | Unnamed: 13 | Unnamed: 14 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Atributo Calidad | Característica | Identificador | Nombre | Tipo | Objetivo | Descripción | Criterio éxito | Fuente del estímulo | Estímulo | Ambiente | Artefacto | Respuesta | Medida de la respuesta | ¿Cumplió? |
| Seguridad | Acceso a la aplicación mediante usuario y contraseña, con control de validez y estado de la cuenta. | ESC-CAL-Seguridad-0001 | Ingreso exitoso con credenciales válidas | Flujo básico | Permitir acceso solo a usuarios válidos | El usuario ingresa usuario y contraseña correctos y accede al sistema. | Se muestra la pantalla principal según su rol. | Usuario | Ingreso de credenciales válidas | Operación normal | Módulo de autenticación | Redirigir a página principal. | Usuario ingresa exitosamente. | No |
| Seguridad | Acceso a la aplicación mediante usuario y contraseña, con control de validez y estado de la cuenta. | ESC-CAL-Seguridad-0002 | Ingreso fallido por credenciales incorrectas | Flujo alterno | Evitar acceso no autorizado | Usuario ingresa datos erróneos y sistema rechaza acceso. | Mensaje de error mostrado y sin acceso. | Usuario | Ingreso de credenciales incorrectas | Operación normal | Módulo de autenticación | Mostrar mensaje y bloquear acceso. | Intento fallido registrado y sin ingreso. | No |
| Seguridad | Acceso a la aplicación mediante usuario y contraseña, con control de validez y estado de la cuenta. | ESC-CAL-Seguridad-0003 | Ingreso fallido por usuario inactivo | Flujo alterno | Evitar acceso de cuentas deshabilitadas | Usuario inactivo intenta ingresar. | Mensaje indica cuenta inactiva. | Usuario | Ingreso de credenciales válidas pero usuario inactivo | Operación normal | Módulo de autenticación | Bloquear acceso y mostrar mensaje. | Intento registrado y sin ingreso. | No |
| Seguridad | Definición de contraseñas durante registro o actualización, considerando políticas de longitud y seguridad. | ESC-CAL-Seguridad-0004 | Creación de contraseña válida | Flujo básico | Garantizar contraseñas seguras | Usuario define contraseña cumpliendo longitud y requisitos. | Sistema permite registro. | Usuario | Registro o cambio de contraseña | Operación normal | Módulo de autenticación | Validar contraseña y guardar. | Contraseña aceptada y registrada. | No |

---

### 🧾 Hoja: `4. Restricciones funcionales`
<a name="driversarquitectónicos-4.-restricciones-funcionales"></a>

| Identificador | Tipo de funcionalidad crítica | Tipo especificación funcionalidad crítica | Descripción | Táctica/Estrategia | Unnamed: 5 |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  | Nombre táctica | Descripción estrategia |
| RES-FUN-0001  | Impacto Negocio | Requerimiento funcional | El sistema debe permitir al Administrador crear, editar, eliminar usuarios. | CRUD de usuarios | Pantalla de administración con opciones de crear, editar y eliminar. |
| RES-FUN-0002  | Impacto Negocio | Requerimiento funcional | El sistema debe permitir al Administrador asignar roles (Administrador, Solicitante, Líder de equipo, Miembro de equipo). | Gestión de roles | Asignar roles predefinidos desde interfaz de administración. |
| RES-FUN-0003  | Impacto Negocio | Requerimiento funcional | El sistema debe autenticar usuarios mediante nombre de usuario y contraseña. | Login básico | Autenticación con usuario y contraseña en base de datos. |
| RES-FUN-0004  | Reto técnico | Requerimiento funcional | El sistema debe validar que las contraseñas cumplan con los requisitos mínimos (longitud, mayúsculas, números y símbolos). | Validación de contraseñas | Reglas mínimas en frontend y backend (largo, mayúsculas, números, símbolos). |

---

### 🧾 Hoja: `5. Restricciones técnicas Impue`
<a name="driversarquitectónicos-5.-restricciones-técnicas-impue"></a>

| Tipo | Restricción | Justificación |
| --- | --- | --- |
| Lineamientos metodológicos | Se debe utilizar como metodología de desarrollo Scrum. | Es la metodología ágil utilizada en mi equipo de trabajo, que asegura una buena trazabilidad y asignación de trabajo por medio de HU's |
| Lineamientos tecnológicos | El programa para desarrollar el backend deberá ser Python | En la organización se cuentan con sistemas y plantillas de Orquestación validadas por el equipo de TI para desarrollos que se deberán hacer en Python. |
| Lineamientos tecnológicos | La base de datos relacional que debe ser utilizada dentro de la organización deberá ser PostgreSQL | La base de datos relacional, permite realizar CRUDS y modificaciones fácilmente, adicional es la única permitida por la organización junto a Impala, pero esta no se presta para eso sino para almacenar grandes volúmenes de datos. |
| Lineamientos tecnológicos | El framework de desarrollo de Front End de aplicaciones web deberá ser Streamlit. | El framework de desarrollo del Front End de aplicaciones web será Streamlit.
Esta librería ha sido autorizada oficialmente por el banco para la construcción de interfaces web, garantizando cumplimiento con los lineamientos tecnológicos institucionales. |
| Lineamientos metodológicos | Se deberá adoptar un estilo arquitectónico basado en arquitecturas limpias (Clean Architecture) | El uso del Orquestador 2.0 permitirá implementar esta arquitectura de manera estandarizada dentro de la organización, siendo además un requisito obligatorio para el proceso de despliegue. |

---

### 🧾 Hoja: `6. Restricciones técnicas adopt`
<a name="driversarquitectónicos-6.-restricciones-técnicas-adopt"></a>

| Tipo | Restricción | Justificación |
| --- | --- | --- |
| Diseño | Se deberá aplicar Clean Architecture para estructurar el sistema. | Permite construir un sistema más mantenible, flexible y con separación clara de responsabilidades, lo que reduce costos de evolución futura para el cliente. |
| Implementación | Se deberá aplicar Clean Code en el desarrollo. | Facilita la lectura y comprensión del código por cualquier miembro del equipo, asegurando continuidad del proyecto sin depender de individuos específicos. |
| Implementación | Se deberá implementar pruebas automatizadas (unitarias e integración) con cobertura mínima del 80%. | Reduce riesgos de fallas en producción y garantiza entregas de mayor calidad para el cliente. |
| Implementación | Se deberán aplicar prácticas de DevOps (CI/CD). | Permite entregas más rápidas y confiables, evitando retrasos por problemas en despliegues. |
| Seguridad | Se deberá aplicar hashing seguro de contraseñas (bcrypt/argon2). | Protege la información sensible de los usuarios, garantizando el cumplimiento de normativas de seguridad. |

---

### 🧾 Hoja: `Componentes`
<a name="driversarquitectónicos-componentes"></a>

| Componente | Tipo componente | Descripción | Justificación | ¿Es un bloque de construcción? | Tipo Componente Construcción |
| --- | --- | --- | --- | --- | --- |
| ZBank | Desarrollo propio | Componente que contiene toda la lógica de negocio necesaria para la aplicación ZBank | Este componente es vital, ya que incluye toda la funcionalidad para el registro financiero, metas, logros, edición y eliminación de registros, así como la generación de reportes. | SI | Core |
| Base de datos | Componente adoptado | Componente que permite realizar la gestión de toda la información que requiere la aplicación ZBank . | Gestiona de forma centralizada los registros financieros, metas, logros, configuraciones de usuario y otros datos esenciales. Asegura la disponibilidad, consistencia y seguridad de los datos almacenados para su consulta, edición, y eliminación en tiempo real. Cumple con las restricciones de diseño de seguridad, alta disponibilidad y protección de datos. | SI | Genérico |
| Provedor de identidades | Componente adoptado | Componente que gestiona la autenticación y autorización de los usuarios en ZBank. | Asegura que solo los usuarios registrados puedan acceder a sus registros financieros y funcionalidades personales. Proporciona un inicio de sesión seguro y efectivo. | SI | Soporte |
| API Gateway | Componente adoptado | Componente que centraliza y administra todas las peticiones de las APIs de ZBank. | Facilita la comunicación entre el frontend y backend, garantizando conexiones seguras y rápidas para todas las funciones de la aplicación, desde la gestión de usuarios hasta la creación de registros financieros. | SI | Soporte |
| Componentes de logging | Componente adoptado | Componente que registra todas las actividades de la aplicación. | Es esencial para el monitoreo de eventos, especialmente para la auditoría de los registros financieros, la creación y edición de metas, y la detección de posibles errores o acciones inusuales. | SI | Soporte |

---

### 🧾 Hoja: `7. Restricciones de negocio`
<a name="driversarquitectónicos-7.-restricciones-de-negocio"></a>

| Tipo | Restricción | Importancia para el proyecto | Riesgo | Plan Acción | I |
| --- | --- | --- | --- | --- | --- |
| Humano | Los usuarios expertos de negocio tienen baja disponibilidad para participar en sesiones clave de definición y validación. | Alta | Retraso del proyecto, Reprocesos | Agendar sesiones con antelación, habilitar validaciones asincrónicas y designar suplentes. |  |
|  |  |  | Retraso del proyecto, Fracaso del proyecto, Reprocesos | Escalar a comité directivo para garantizar mayor disponibilidad o definir un PO alterno. |  |
| Humano | No existe un suplente formal del Product Owner en caso de ausencia o incapacidad. | Alta | Retraso del proyecto, Fracaso del proyecto | Nombrar un backup oficial con capacidad de decisión en el proyecto. |  |
|  |  |  | Riesgo reputacional, pérdida de mercado | Liberar un MVP inicial con funcionalidades críticas y plan de entregas incrementales. |  |
| Tiempo | Por normativa, el banco debe cumplir con lineamientos de la Superfinanciera y Habeas Data antes de mayo de 2026. | Crítica | Riesgo legal, sanciones regulatorias | Involucrar al área de cumplimiento desde el inicio y validar normativas en cada hito. |  |

---

---

