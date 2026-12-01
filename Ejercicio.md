# PRÁCTICA OSINT

## Preguntas

- **¿Qué es OSINT?**
  OSINT (Open Source Intelligence) es la recopilación y análisis de información obtenida exclusivamente de fuentes de acceso público (redes sociales, medios, foros y registros abiertos) para transformarla en inteligencia útil.

- **¿Qué es Shodan?**
  Shodan es un motor de búsqueda que indexa dispositivos conectados a Internet (cámaras, servidores, sistemas IoT y controles industriales OT), permitiendo localizar puertos abiertos, vulnerabilidades, ubicaciones o software mediante direcciones IP y filtros de búsqueda.

- **¿Qué es Maltego?**
  Maltego es una aplicación de visualización gráfica de datos que automatiza la búsqueda de fuentes públicas para trazar y analizar relaciones complejas entre personas, empresas, dominios web, direcciones IP y documentos.

- **¿Qué es CVE?**
  CVE (Common Vulnerabilities and Exposures) es un catálogo público de referencia que asigna identificadores únicos y estandarizados a vulnerabilidades de seguridad conocidas en software comercial y público.

- **¿Qué es CWE?**
  CWE (Common Weakness Enumeration) es un sistema estandarizado de taxonomía y categorización de las causas raíz y tipos de debilidades en el código o diseño de hardware y software. Su objetivo es ayudar a los desarrolladores a identificar y eliminar fallos de seguridad antes de su despliegue.

- **¿Qué diferencias hay entre CVE y CWE?**
  CVE identifica una vulnerabilidad concreta y específica manifestada en una versión de un producto o software determinado.
  CWE clasifica el tipo o clase general de fallo. En lugar de decir simplemente que un programa "tiene un fallo", el CWE explica por qué ocurre.

- **¿Qué es Mitre?**
  The MITRE Corporation es una organización sin fines de lucro (que opera un centro de I+D financiado por el gobierno de EE. UU.) responsable de administrar y mantener los estándares de ciberseguridad CVE y CWE.

- **¿Qué es NVD?**
  NVD (National Vulnerability Database) es el repositorio oficial del gobierno de EE. UU., mantenido por el NIST, para datos estandarizados de gestión de vulnerabilidades. Utiliza la lista CVE como base y la enriquece con puntuaciones de gravedad CVSS, diccionarios de productos (CPE) y métricas de impacto.

- **¿Qué es CVSS? ¿Cuántas versiones existen? ¿Cuál es la versión más reciente?**
  CVSS (Common Vulnerability Scoring System) es un marco estandarizado internacional (gestionado por el FIRST) que asigna una puntuación de 0 a 10 para medir la gravedad de una vulnerabilidad.
  - **Versiones:** Existen 4 versiones principales: CVSS v1 (2005), CVSS v2 (2007), CVSS v3 (v3.0 en 2015 y v3.1 en 2019) y CVSS v4.0.
  - **Versión más reciente:** CVSS v4.0, publicada oficialmente en noviembre de 2023.

- **¿Qué es OWASP?**
  OWASP (Open Worldwide Application Security Project) es una fundación sin fines de lucro y comunidad global orientada a mejorar la seguridad del software, aplicaciones web e IoT mediante recursos abiertos, herramientas y guías.

- **¿Qué es OWASP Top Ten?**
  Es un informe de concienciación actualizado periódicamente por OWASP que lista los 10 riesgos de seguridad más críticos en aplicaciones web. Es reconocido globalmente como la primera referencia para implantar el desarrollo seguro en organizaciones.

- **¿Qué información aparece en una CVE?**
  - **Identificador CVE:** código único de la vulnerabilidad. Ejemplo: `CVE-2024-3094`.
  - **Descripción:** explica en qué consiste la vulnerabilidad y qué problema de seguridad provoca.
  - **Productos afectados:** programas, sistemas operativos o versiones que presentan la vulnerabilidad.
  - **Referencias:** enlaces a informes técnicos, avisos de seguridad y posibles soluciones.
  - **Fecha:** cuándo se publicó o actualizó la información de la vulnerabilidad.
  - **Gravedad (CVSS):** puntuación que indica el nivel de gravedad, de 0 a 10, cuando está disponible.
  - **Impacto:** posibles consecuencias, como robo de información, ejecución de código o denegación de servicio.
  - **Soluciones o mitigaciones:** actualizaciones, parches o medidas para reducir el riesgo, cuando se conocen.

- **¿Cómo se calcula la puntuación CVSS? ¿Qué métricas se tienen en cuenta y cuáles son sus posibles valores?**
  Se calcula mediante fórmulas matemáticas divididas en tres grupos de métricas:
  - **Métricas Base:** Evalúan cualidades intrínsecas del fallo. Incluyen el vector de ataque (AV: Network, Adjacent, Local, Physical), la complejidad del ataque (AC: Low, High), requisitos del ataque (AT: None, Present), privilegios requeridos (PR: None, Low, High), interacción del usuario (UI: None, Passive, Active) e impacto en confidencialidad, integridad y disponibilidad (VC, VI, VA / SC, SI, SA: None, Low, High).
  - **Métricas Temporales / Amenaza:** Evalúan el estado del riesgo en el tiempo (madurez del exploit: Unproven, PoC, Functional, High; nivel de remediación: Official Fix, Temporary Fix, Workaround, Unavailable; confianza del reporte: Unconfirmed, Reasonable, Confirmed).
  - **Métricas Ambientales:** Ajustan la puntuación según el entorno específico (requisitos de seguridad CR, IR, AR: Low, Medium, High y métricas base modificadas).

- **¿Qué formato se utiliza para almacenar la información de las vulnerabilidades?**
  La lista oficial de CVE se distribuye y almacena en el formato estructurado CVE JSON 5. Además, repositorios como NVD integran los datos utilizando el protocolo SCAP (Security Content Automation Protocol) y esquemas XML/JSON.

- **¿Existe en España algún organismo parecido que publique un inventario de vulnerabilidades software detectadas?**
  Sí, en España el INCIBE (Instituto Nacional de Ciberseguridad), a través de su centro INCIBE-CERT, gestiona la sección de Alerta Temprana y Vulnerabilidades, publicando avisos e inventarios de vulnerabilidades software y actuando además como autoridad numeradora de CVE (CNA) oficial.

## Análisis de una vulnerabilidad

Vamos a realizar el análisis de la vulnerabilidad `CVE-2024-3094`. Para ello, realiza las siguientes tareas:

- **Localiza la vulnerabilidad en la base de datos de CVE. Adjunta URL.**
  - <https://www.cve.org/CVERecord?id=CVE-2024-3094>

- **Localiza también la vulnerabilidad en la base de datos de NVD. Adjunta URL. ¿Qué diferencias encuentras con respecto a la página de CVE?**
  - <https://nvd.nist.gov/vuln/detail/cve-2024-3094>
  - Mientras que `cve.org` muestra principalmente la descripción oficial y las referencias de la autoridad numeradora (CNA), la página del NVD enriquece el registro con análisis técnicos propios: añade la puntuación y el vector CVSS, la debilidad asociada (CWE-506) y el listado estandarizado de productos y versiones afectadas (CPE).

- **¿Qué programa o librería está afectado por esa vulnerabilidad? ¿A qué versiones de dicho programa/librería afecta?**
  - **Programa / Librería:** El paquete XZ Utils y, específicamente, su biblioteca subyacente de compresión `liblzma`.
  - **Versiones afectadas:** Exclusivamente las versiones 5.6.0 y 5.6.1 de XZ Utils / `liblzma` (publicadas en febrero de 2024).

- **Describe en qué consiste esa vulnerabilidad y cómo puede afectar a las aplicaciones que la tengan.**
  - **¿En qué consiste?:** Se trata de un ataque a la cadena de suministro de software (*Software Supply Chain Attack*). Un contribuyente y mantenedor del proyecto (bajo el seudónimo Jia Tan) introdujo código malicioso ofuscado en los archivos de distribución (*tarballs*) del código fuente. Durante la compilación de `liblzma`, un script extrae un archivo objeto malicioso oculto dentro de archivos de prueba, el cual modifica funciones internas de la biblioteca mediante mecanismos de enlace (`IFUNC`).
  - **Impacto en las aplicaciones:** Cuando el servicio OpenSSH (`sshd`) se vincula con la biblioteca `liblzma` (situación común en distribuciones Linux donde `sshd` utiliza `systemd-notify`), la puerta trasera intercepta el proceso de autenticación SSH. Esto permite a un atacante que posea una clave privada Ed448 específica evadir la autenticación y ejecutar comandos de forma remota (*Remote Code Execution* / RCE) con privilegios de `root`/superusuario.

- **¿Qué CWEs están asociadas a esa vulnerabilidad? Indica la URL de la CWE asociada en la página de Mitre. Describe brevemente en qué consiste dicha CWE. ¿Cómo podrían minimizarse los problemas relacionados con esa CWE?**
  - **CWE asociada:** CWE-506: *Embedded Malicious Code* (Código malicioso embebido).
  - **URL en MITRE:** <https://cwe.mitre.org/data/definitions/506.html>
  - **Descripción de CWE-506:** Define aquella debilidad en la que un producto o componente contiene código insertado intencionadamente para realizar funciones dañinas o subvertir los mecanismos de seguridad (puertas traseras, troyanos, bombas de lógica).
  - **Mitigación de la CWE-506:**
    - *Seguridad en la cadena de suministro:* Implementar revisiones de código multilaterales (*peer code reviews*) y controles estrictos sobre los permisos de publicación de los mantenedores.
    - *Compilaciones reproducibles y marcos de integridad (SLSA):* Garantizar que los binarios generados coincidan exactamente con el código fuente auditado.
    - *Análisis de código (SAST/DAST) y de procedencia:* Utilizar herramientas capaces de detectar artefactos binarios u ofuscados dentro de repositorios de código fuente.
    - *Principio de mínimo privilegio y reducción de dependencias:* Evitar enlaces innecesarios entre servicios críticos (como SSH) y bibliotecas de terceros.

- **¿Qué puntuación CVSS tiene la vulnerabilidad?**
  Tiene una puntuación de **10.0** (Severidad Crítica / *Critical*), el valor máximo posible.

- **¿Cuál es el *Vector String* de CVSS de la vulnerabilidad? ¿Qué versión de CVSS utiliza? Analízalo de acuerdo con el sistema de puntuación CVSS.**
  - **Versión de CVSS utilizada:** CVSS v3.1
  - **Vector String:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H`
  - **Análisis del vector:**
    - `AV:N` (*Attack Vector: Network*): Explotable de forma remota a través de la red (Internet).
    - `AC:L` (*Attack Complexity: Low*): No requiere condiciones especiales ni preparación compleja del entorno para ejecutar el ataque.
    - `PR:N` (*Privileges Required: None*): El atacante no necesita estar autenticado ni tener privilegios previos en el sistema.
    - `UI:N` (*User Interaction: None*): No requiere ninguna acción por parte de un usuario legítimo.
    - `S:C` (*Scope: Changed*): La vulnerabilidad en un componente (`liblzma`) afecta a recursos fuera de su ámbito de seguridad (el servicio `sshd` y el sistema operativo completo).
    - `C:H` (*Confidentiality: High*): Compromiso total de la confidencialidad (lectura de cualquier archivo como `root`).
    - `I:H` (*Integrity: High*): Compromiso total de la integridad (modificación de cualquier archivo o configuración).
    - `A:H` (*Availability: High*): Compromiso total de la disponibilidad (posibilidad de detener servicios o dejar el sistema inoperativo).

- **Accede a la [calculadora CVSS](https://www.first.org/cvss/calculator/3.1) e introduce los valores del CVSS de la vulnerabilidad analizada. Haz una captura de pantalla del resultado.**
  - Captura de pantalla:

    ![Resultado puntuación CVSS](img/CVSS.png)