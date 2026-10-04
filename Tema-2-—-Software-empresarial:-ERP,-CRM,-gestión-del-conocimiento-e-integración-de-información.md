# IF6201 · Informática Aplicada a los Negocios
## Tema 2 — Software empresarial: ERP, CRM, gestión del conocimiento e integración de información

> **Fuentes de este resumen:** 4 presentaciones de clase (Repaso de actividades asincrónicas · Tema 1.2 Software empresarial · ERP · CRM aplicado a los negocios) y 5 lecturas de la revista *Byte TI* (2019 y 2025).

> **Idea central del tema:** el software empresarial no se elige por sus funciones, sino por el **problema de negocio** que resuelve. Su valor aparece cuando **integra** procesos e información entre áreas. *"La tecnología por sí sola no transforma una empresa; transforma cuando cambia la forma en que la organización trabaja y decide."*

---

## 0. Mapa del tema

```mermaid
graph TD
    A[Datos y privacidad<br/>repaso documentales] --> B[Software empresarial]
    B --> C[ERP<br/>mira hacia adentro]
    B --> D[CRM<br/>mira hacia el cliente]
    B --> E[KM<br/>conocimiento organizacional]
    B --> F[Otras: SCM, BI, HCM,<br/>ECM, BPM, e-commerce, IA]
    C & D & E & F --> G((INTEGRACIÓN))
    G --> H[Mejores procesos<br/>y mejores decisiones]
```

---

## 1. Repaso: datos, privacidad y decisiones de negocio

A partir de los documentales *"El dilema de las redes sociales"* y *"Nada es privado"*, se rescatan cuatro ideas:

| Idea | Qué significa |
|---|---|
| **Recolección masiva** | Los datos se obtienen de interacciones, comportamiento, ubicación, clics y relaciones. |
| **Perfilamiento** | Las empresas segmentan, predicen intereses y anticipan decisiones. |
| **Influencia** | Los modelos no solo **describen** comportamientos: también pueden **moldearlos**. |
| **Riesgo ético** | Privacidad, transparencia, sesgos y uso secundario de la información. |

### Cadena de valor de los datos

```mermaid
graph LR
    R[Recolectar<br/>clics, ventas, uso, ubicación] --> O[Organizar<br/>bases de datos, perfiles, segmentos]
    O --> A[Analizar<br/>modelos, métricas, patrones]
    A --> D[Decidir<br/>precio, oferta, riesgo, campaña]
    D --> I[Impactar<br/>clientes, procesos, mercado]
```

**Punto central:** los datos tienen valor cuando se convierten en **decisiones**.
**Pregunta abierta:** ¿en qué momento el uso de datos deja de ser una ventaja competitiva y se convierte en un problema ético?

---

## 2. Panorama del software empresarial

### 2.1 ¿Qué es software empresarial?

Sistemas diseñados para apoyar **procesos, información y decisiones** de una organización. Se evalúa en cuatro dimensiones:

| Dimensión | Qué hace |
|---|---|
| **Proceso** | Coordina actividades, roles, reglas, eventos y resultados. |
| **Información** | Registra datos de clientes, productos, ventas, operaciones o conocimiento. |
| **Integración** | Reduce silos y permite que los datos fluyan entre áreas. |
| **Decisión** | Convierte datos en indicadores, alertas, análisis y acciones. |

### 2.2 El problema: sistemas aislados ("cada área tiene su propia verdad")

| Sistemas aislados | Sistemas integrados |
|---|---|
| Datos duplicados o contradictorios | Información compartida |
| Muchas tareas manuales | Coordinación entre áreas |
| Poca trazabilidad | Indicadores confiables |
| Dificultad para medir resultados | Decisiones oportunas |
| Errores, demoras y retrabajos | Procesos consistentes |

> ⚠️ Una organización puede tener **mucha tecnología** y aun así **operar mal** si la información no fluye.

### 2.3 Principales categorías

| Sigla | Nombre | Se enfoca en |
|---|---|---|
| **ERP** | Enterprise Resource Planning | Recursos y procesos internos |
| **CRM** | Customer Relationship Management | Clientes y ciclo comercial |
| **KM** | Knowledge Management | Conocimiento organizacional |
| **BI** | Business Intelligence | Indicadores, tableros y decisiones |
| **SCM** | Supply Chain Management | Cadena de suministro, logística, proveedores |
| **HCM / HRIS** | Human Capital Management | Talento: planilla, desempeño, capacitación |
| **ECM** | Enterprise Content Management | Documentos, expedientes, contratos y contenido |
| **BPM / BPMS** | Business Process Management | Modelar, ejecutar, monitorear y mejorar procesos |
| **E-commerce** | Comercio electrónico | Canales digitales de venta y autoservicio |
| **Colaboración** | — | Trabajo en equipo, comunicación, coordinación |
| **Analytics / IA** | — | Predicción, recomendación, clasificación, automatización inteligente |

> Las empresas modernas operan con un **ecosistema**, no con un solo sistema. *No se trata de memorizar siglas: se trata de elegir la herramienta según el problema empresarial.*

### 2.4 Principio central: integración

```mermaid
graph LR
    C[Cliente] --> V[Venta] --> I[Inventario] --> E[Entrega] --> F[Factura] --> S[Servicio]
```

**Cuando el proceso cruza áreas, la información también debe cruzar áreas.**

---

## 3. ERP — la columna operativa

### 3.1 Definición

Un **ERP** es un sistema de información que **integra y gestiona los procesos de negocio en una única plataforma**, con datos en tiempo real para la toma de decisiones (finanzas, ventas, compras, inventario, RR. HH., producción…).

| Idea clave | Qué ordena | Qué produce |
|---|---|---|
| Integra procesos internos y datos **transaccionales** de varias áreas en una plataforma común | Compras, inventario, producción, finanzas, facturación, activos, proyectos y recursos | Trazabilidad, consistencia de datos, control operativo e información para decidir |

- Su objetivo **no es "automatizar por automatizar"**: busca que las áreas trabajen con datos compartidos y procesos consistentes.
- **Requiere** parametrización, rediseño de procesos y gestión del cambio.
- La revista *Byte TI* lo describe como la **"espina dorsal"** o **"eje vertebrador"** de la empresa.

### 3.2 Objetivos del ERP

1. Asegurar un flujo de información **confiable y en tiempo real**.
2. Reducir la **duplicación** de datos y los errores.
3. Mejorar la **eficiencia operativa** y la **planificación estratégica**.
4. Servir de **soporte al crecimiento** empresarial.

### 3.3 Módulos habituales

| Módulo | Contenido típico |
|---|---|
| Finanzas | Contabilidad, presupuesto, pagos |
| Compras | Proveedores, órdenes, recepción |
| Inventario | Existencias, bodegas, movimientos |
| Producción | Órdenes, capacidad, materiales |
| Ventas | Pedidos, facturación, cuentas |
| RR. HH. | Planilla, puestos, tiempos |
| Activos | Mantenimiento, depreciación |
| Proyectos | Costos, avance, recursos |

> No todas las empresas usan los mismos módulos. **El valor surge cuando una transacción impacta varias áreas al mismo tiempo.**
> La **modularidad** favorece la escalabilidad: se agregan módulos a medida que la empresa crece.

### 3.4 Ejemplo de integración: un pedido de cliente

```mermaid
graph LR
    P[Pedido] --> VI[Verifica inventario] --> R[Reserva producto] --> D[Despacha] --> F[Factura] --> C[Cobra / registra]
```

| Sin ERP | Con ERP | Para la gerencia |
|---|---|---|
| Correos, Excel, duplicidad, confirmaciones manuales, errores y retrasos | Transacción única, trazabilidad, reglas de negocio, saldos actualizados | Visualiza ventas, inventario, margen y cuentas por cobrar |

**Ejemplo clásico de una empresa sin ERP:** *Ventas promete un producto que no está en inventario.*

### 3.5 Beneficios y retos

| ✅ Beneficios potenciales | ⚠️ Retos frecuentes |
|---|---|
| Datos consistentes y trazables | Alto esfuerzo de implementación |
| Mejor control operativo | Parametrización y migración de datos |
| Menos duplicidad | Resistencia al cambio |
| Procesos estandarizados | Ajuste entre procesos reales y sistema |
| Indicadores financieros y operativos | Dependencia del proveedor |
| Soporte al crecimiento | Costos de licencias, consultoría y soporte |
| Reducción de costos y mejor servicio al cliente | |

> Una implementación exitosa combina **tecnología + procesos + personas**.

### 3.6 Plataformas ERP y criterios de selección

| Plataforma | Perfil |
|---|---|
| **SAP S/4HANA** | Organizaciones grandes, procesos complejos, alta integración (ej.: BMW, Nestlé) |
| **Oracle ERP Cloud / NetSuite** | Finanzas, compras, proyectos y operaciones en nube; multinacionales y medianas |
| **Microsoft Dynamics 365** | ERP + CRM integrado con el ecosistema Microsoft |
| **Odoo** | Módulos flexibles; versión *community* y *enterprise* |

**Criterios de selección:** tamaño de la empresa, procesos críticos, presupuesto, integración, soporte, regulación, nube/on-premise y madurez del equipo.

**Pregunta clave:** *¿la empresa está dispuesta a adaptar procesos y datos para aprovechar el sistema?*

### 3.7 Tendencias modernas en ERP

| Tendencia | Aporte |
|---|---|
| **ERP en la nube (SaaS)** | Bajo costo de infraestructura, pago por uso, actualizaciones automáticas |
| **ERP móvil** | Acceso desde cualquier lugar |
| **Integración con IA** | Predicción de demanda y optimización |
| **Microservicios y APIs** | ERP flexibles e interconectados con otras herramientas |

> Frase de cierre de la presentación: *"La información integrada es la ventaja competitiva del siglo XXI."*

---

## 4. CRM — la relación con el cliente

### 4.1 Definición

Un **CRM** centraliza la información e interacciones con **clientes actuales y potenciales**, integrando **ventas, marketing y servicio al cliente**.

> 💡 **Metáfora del curso:** el CRM es como **la memoria de la empresa**: sabe qué compró el cliente, cuándo, qué necesita y cómo prefiere comunicarse.

> **ERP mira hacia adentro** de la empresa; **CRM mira hacia la relación con el cliente.**

| Qué administra | Qué busca |
|---|---|
| Prospectos, contactos, oportunidades, historial, campañas, solicitudes, reclamos y satisfacción | Mejorar ventas, retención, servicio, personalización y experiencia del cliente |

### 4.2 El cliente como centro del negocio

Una empresa sin clientes no existe: ellos generan **ingresos, reputación y crecimiento**. Si no se prioriza al cliente aparecen quejas no atendidas, pérdida de clientes leales, mala experiencia y la competencia gana terreno.

### 4.3 Ciclo del cliente en un CRM

```mermaid
graph LR
    A[Atracción<br/>campañas, leads] --> C[Conversión<br/>oportunidades, ventas]
    C --> S[Servicio<br/>casos, soporte]
    S --> F[Fidelización<br/>seguimiento, valor]
    F -.-> A
```

Cada interacción deja datos que pueden convertirse en decisiones; el CRM permite **segmentar, priorizar y dar seguimiento**.

### 4.4 ¿Qué datos gestiona un CRM?

| Tipo | Ejemplos |
|---|---|
| **Identidad** | Nombre, contacto, organización, rol |
| **Interacción** | Llamadas, correos, reuniones, solicitudes |
| **Comportamiento** | Compras, navegación, preferencias, respuesta a campañas |
| **Valor** | Historial, recurrencia, potencial, riesgo de abandono |

- **Potencial:** personalización, segmentación, mejores campañas, retención y servicio.
- **Riesgo:** privacidad, sesgos, uso indebido, perfilamiento y mala calidad de datos. *(conexión directa con el repaso de los documentales)*

### 4.5 Organización sin CRM vs. con CRM

| Sin CRM | Con CRM |
|---|---|
| Datos en Excel desordenados | Información del cliente en un solo lugar |
| Información duplicada o perdida | Mejor servicio y personalización |
| Falta de comunicación entre áreas | Procesos automatizados |
| Clientes frustrados | Menos errores y duplicaciones |
| Oportunidades de venta perdidas | Mejores decisiones con datos |

**Ventajas que se pierden sin CRM:** fidelización, eficiencia operativa, marketing personalizado, seguimiento de ventas y reportes estratégicos.

### 4.6 Ejemplos reales

- **Amazon:** recomendaciones basadas en compras.
- **Netflix:** personalización de contenido.
- **Bancos locales (BCR, BAC, Davivienda):** segmentan clientes según su historial financiero y envían ofertas personalizadas (tarjetas, créditos).

### 4.7 El riesgo del exceso de contacto

> *"Un CRM no es para bombardear al cliente, es para hablarle en el momento justo, con el mensaje correcto, por el canal adecuado."*

| Problema | Qué ocurre |
|---|---|
| **Saturación** | El cliente percibe a la empresa como invasiva |
| **Desconfianza** | Mensajes irrelevantes → "la empresa no me conoce" |
| **Daño a la marca** | Críticas en redes y malas reseñas |
| **Baja efectividad** | Los correos van a spam; se bloquean llamadas |
| **Abandono** | El cliente se cambia a la competencia |

**Cómo lo evita un CRM:** segmenta, personaliza, define la **frecuencia adecuada**, **integra canales** (correo, WhatsApp, llamadas) para no duplicar mensajes y **mide la respuesta** para ajustar la estrategia.

### 4.8 Plataformas CRM

| Plataforma | Enfoque |
|---|---|
| **Salesforce** | Ecosistema amplio: ventas, servicio, marketing y analítica |
| **HubSpot** | CRM comercial + marketing automation, adopción rápida |
| **Zoho CRM** | Flexible para ventas, automatización y seguimiento |
| **Dynamics 365** | Integrado con herramientas Microsoft y módulos empresariales |

- **Para elegir:** volumen de clientes, canales de atención, madurez comercial, integración con ERP y capacidad de análisis.
- **Para implementar:** datos limpios, procesos de atención claros, roles definidos y reglas de seguimiento.

---

## 5. ERP vs. CRM (tabla clave para el examen)

| Aspecto | ERP | CRM |
|---|---|---|
| **Foco principal** | Procesos internos y recursos | Clientes e interacciones |
| **Áreas típicas** | Finanzas, compras, inventario, producción | Ventas, mercadeo, servicio, atención |
| **Dato clave** | Transacciones operativas | Historial y comportamiento del cliente |
| **Pregunta guía** | ¿Cómo **opera** la empresa? | ¿Cómo se **relaciona** con el cliente? |
| **Integración** | Entrega, facturación, inventario | Pedidos, seguimiento, satisfacción |
| **Oficina** | *Back office* | *Front office* |

> Dos focos distintos, **una empresa integrada**. Según la lectura de 2019, la tendencia no es fusionar ambos en un solo programa, sino que **trabajen juntos con datos integrados** para lograr una **visión 360° del cliente y del negocio**.

---

## 6. Gestión del conocimiento (KM)

**Propósito:** convertir experiencia dispersa en **capacidad organizacional**. El conocimiento que no se captura, organiza y comparte **se pierde** cuando las personas cambian de puesto, se van o no están disponibles.

### Ciclo de la gestión del conocimiento

```mermaid
graph LR
    C1[Crear] --> C2[Capturar] --> O[Organizar] --> Co[Compartir] --> A[Aplicar]
    A -.-> C1
```

| Acción | Descripción |
|---|---|
| **Capturar** | Documentar experiencias, procedimientos, lecciones aprendidas y buenas prácticas |
| **Organizar** | Clasificar, etiquetar, versionar y hacer **encontrable** la información |
| **Transferir / Compartir** | Entre equipos, áreas, generaciones y proyectos |
| **Reutilizar / Aplicar** | Evitar reinventar soluciones y acelerar decisiones |

- **Ejemplos:** wikis internas, bases de conocimiento, manuales, lecciones aprendidas, FAQs.
- **Herramientas:** SharePoint, Confluence, Notion, Google Workspace, sistemas documentales.
- **Reto principal:** la **cultura** — que las personas documenten, compartan y actualicen.

---

## 7. ¿Cómo decidir qué solución necesita una empresa?

> Una buena decisión de TI no empieza preguntando **"¿qué herramienta compro?"**, sino **"¿qué problema de negocio necesito resolver?"**

1. ¿Qué **proceso o decisión** se quiere mejorar?
2. ¿Qué **áreas** participan y qué información necesitan compartir?
3. ¿Dónde se generan **errores, demoras, retrabajos** o pérdida de conocimiento?
4. ¿Qué **datos existen** y cuáles faltan?
5. ¿Qué solución agrega **más valor sin crear complejidad innecesaria**?

### Matriz de análisis (herramienta de clase)

| Necesidad / problema | Solución | Información clave | Integración | Riesgo |
|---|---|---|---|---|
| *Ej.: quiebres de inventario* | *ERP / SCM* | *Stock, ventas, compras* | *Ventas, bodega, finanzas* | *Datos iniciales incorrectos* |

### Síntesis del tema (las 4 ideas del profesor)

1. **El software empresarial responde a problemas de negocio.** ERP, CRM y KM no son sinónimos.
2. **La integración es parte del valor.** La empresa gana cuando la información fluye.
3. **La tecnología exige cambios organizacionales:** procesos, roles, datos, cultura y capacitación.
4. **La calidad de datos condiciona la calidad de decisiones.** Sin datos confiables, *los sistemas solo aceleran errores*.

---

## 8. Lecturas complementarias (Byte TI)

### 8.1 "CRM y ERP ante la nueva digitalización" (Febrero 2019)

- **Herramientas maduras pero en evolución.** ERP y CRM son "veteranos", pero la **nube** los modernizó.
- **Adopción en España:** el ERP está más extendido que el CRM (47 % vs. 38 % de empresas con más de 10 empleados).
- **La nube como acelerador:** el **pago por uso** permitió que empresas que antes no podían costear estos sistemas ahora los tengan. Aporta movilidad, datos en tiempo real, escalabilidad, costos previsibles y actualización rápida.
- **Seguridad:** un argumento citado es que los grandes proveedores de nube tienen más recursos de seguridad que una empresa individual.
- **Transición gradual:** migrar primero lo que más valor aporta (las aplicaciones de experiencia del cliente iban a la cabeza).
- **Advertencia clave (Wolters Kluwer):** llevar a la nube los sistemas actuales **sin transformar los procesos no aporta valor suficiente**.
- **On-premise:** sigue siendo posible, pero los fabricantes priorizarán a los clientes en nube (actualizaciones más espaciadas). Otra voz recuerda que no hay recetas mágicas: la decisión debe responder a la **estrategia** de la empresa y considerar costos totales y costos de oportunidad.
- **Integración ERP–CRM:** la información debe fluir entre **front office** y **back office**, incluso entre aplicaciones de distintos proveedores.
- **Pilares del negocio conectado (Oracle):** CRM (experiencia del cliente) + ERP (finanzas) + HCM (talento), superando los silos.
- **IA y machine learning:** automatizan procesos, anticipan problemas y apoyan decisiones; los empleados intervienen solo ante anomalías o excepciones. La IA **apoya, no reemplaza** a las personas.
- **Big Data:** recolectar no basta; el valor está en el **análisis y las decisiones**. Si el dato no es bueno, las conclusiones tampoco lo serán → se necesita una **estrategia del dato**.

### 8.2 "¿Cómo implantamos un ERP?" (Javier Boza, ekon, 2019)

- Quienes enfrentan una implantación **suelen tener poca experiencia** y deben combinarla con la operación diaria.
- **Tan importante como el producto es el equipo que lo implanta.** Un ERP no es "un antivirus en una caja". Se recomienda que el implantador tenga **certificación del fabricante**.
- Rol central del **Jefe de Proyecto:** interlocutor con el cliente, define calendario e hitos para afectar lo menos posible a la operación.
- **Triple restricción:** **alcance, tiempo y costos**. Si cambia uno, se afectan los otros (y la calidad depende de ese equilibrio).
- **Gestión de riesgos en 4 procesos:** identificación → análisis → planificación de la respuesta → supervisión y control.
- Valores de la implantación: transparencia, trabajo en equipo, **formación para que el cliente sea autosuficiente**, confidencialidad y responsabilidad.

### 8.3 "Gestionar el ERP y el CRM: claves para afrontar el cambio" (Mayo 2025)

- **Tendencias del mercado:** globalización, **enfoque absoluto en el cliente** y adaptación a cambios legislativos. La calidad ya no diferencia; **la experiencia del cliente sí**.
- **Especialización sectorial:** las empresas buscan soluciones que "hablen su idioma" y entiendan sus procesos.
- **Nube = estándar:** movilidad, seguridad, escalabilidad, inversión fraccionada, actualizaciones automáticas y menos personal técnico interno.
- **Por qué algunas dudan:** políticas de seguridad, criticidad de los datos y regulaciones de protección de datos → prefieren **on-premise**.
- **Retos de implantación (4 claves):** gestionar el **cambio cultural**, definir claramente el **alcance**, planificar el **tiempo de dedicación de los usuarios** y dar **formación exhaustiva**.
- **Dato de alerta:** **40 %** de las empresas que implantan un ERP **no alcanzan sus objetivos** y **50 %** cambian de ERP en los primeros 3 años → el antídoto es un buen **análisis previo de necesidades y procesos**.
- **Personas:** un empleado bien formado garantiza el éxito; los cambios internos no deben perjudicar al cliente. Hay sectores más reticentes al cambio.
- **ERP modular:** permite **crecer ordenadamente**, implementando solo los módulos necesarios en cada fase (evita sobredimensionar).
- **IA:** apenas empieza; permitirá prever demanda, anticipar tendencias y liberar a las personas de tareas repetitivas.
- **Éxito compartido:** responsabilidad del cliente **y** del proveedor/partner, que debe acompañar la transformación.

### 8.4 "ERP: la necesaria renovación del departamento de contabilidad" (Mayo 2025)

Estructura del artículo y sus ideas principales:

| Sección | Ideas clave |
|---|---|
| **Evolución** | Más del 60 % de las organizaciones migra a la nube (Gartner). Se suman IA, machine learning y **RPA** (automatización robótica de procesos). El ERP es el eje de la gestión, pero alcanza su potencial al **complementarse con soluciones especializadas**. Ya se pueden hacer pedidos por voz, detectar incongruencias y automatizar conciliaciones bancarias. |
| **Cómo escoger e integrar** | Decisión **estratégica**. Los financieros priorizan automatizar asientos, conciliación bancaria en tiempo real y análisis predictivo. Mayor reto: **integrarse con lo ya existente** → se requieren **APIs**, conectores o plataformas iPaaS. Modelo recomendado: **núcleo ERP sólido + soluciones especializadas**. |
| **Transformar los datos** | El dato contable deja de servir solo para cumplir con Hacienda: se vuelve **activo estratégico** (planificación, control de costos, escenarios). 74 % de quienes añadieron analítica a su ERP mejoraron sus decisiones (Deloitte). Integración con **BI** (ej.: Power BI) y cuadros de mando en tiempo real, sin exportar a Excel. |
| **Medir el ROI** | Indicadores cuantitativos: **reducción de tiempos operativos, menos errores contables, ahorro en auditoría, mejor cumplimiento normativo**. Cualitativos: experiencia del usuario y liberar al equipo de tareas repetitivas. También el **costo de oportunidad evitado**. |
| **Privacidad y seguridad** | La seguridad "ya no es un extra, es un requisito". Enfoque **multicapa**: cifrado, autenticación reforzada, accesos granulares, detección de anomalías, auditorías, anonimización. El cumplimiento depende también de **cómo se configure** internamente (roles y permisos). |
| **Adaptación del personal** | **70 %** de las implantaciones fracasan parcialmente por falta de alineación con los usuarios (McKinsey). Claves: implantación **progresiva con quick wins**, entornos de prueba, comunicación de beneficios, **respaldo de la dirección** y formación constante. |
| **Tendencias futuras** | Inteligencia aumentada, **hiperautomatización**, conectividad total, factura electrónica obligatoria, movilidad, agentes de IA generativa. El futuro: **ecosistemas integrados**, no sistemas monolíticos. |

### 8.5 "5 ERPs a examen" (Septiembre 2025)

**Características comunes de un ERP moderno:** plataforma única, visión transversal, repositorio común en tiempo real, **módulos** conectados, escalabilidad, tres modalidades de instalación (**nube/SaaS, on-premise, híbrido**) y uso de IA, IoT y big data.

**Dato:** 82 % de las industriales españolas renovó su ERP en la última década; 39 % usa sistemas híbridos y 29 % migró totalmente a la nube.

| ERP | Perfil / fortaleza principal | Rasgos para recordar |
|---|---|---|
| **Microsoft Dynamics 365** | Plataforma modular integrada con Microsoft 365, Power Platform (low-code) y Copilot (IA) | Finance · Supply Chain Mgmt · **Business Central (pymes)** · Project Operations · Commerce (retail/omnicanal) |
| **Sage X3** | Se adapta a **distintos países y legislaciones** | Nube, local o alojado; +400 informes estándar; acceso por **roles** |
| **SAP Cloud ERP** ⭐ | Edición **pública y privada**; soluciones para **25 sectores** | IA, análisis predictivo, BI, actualizaciones automáticas, 99,7 % disponibilidad |
| **Solmicro ERP** | Medianas y grandes; **10 versiones verticales** (industria, construcción, agro…) | Personalización sin tocar el código estándar; BI integrado (Solmicro BI) |
| **Wolters Kluwer a3innuva** ⭐ | **Pequeñas empresas**; contabilidad y facturación **100 % nube** | Marketplace de apps, conexión bancaria en línea, adaptado a normativa de facturación |

⭐ = destacados por la revista. **Conclusión de la comparativa:** todos son sólidos, pero **la decisión depende de las necesidades concretas y los recursos** de cada organización (¡exactamente la idea del Tema 1!).

### 8.6 Cifras para citar en exámenes y ensayos

| Cifra | Fuente citada en la lectura |
|---|---|
| 40 % de empresas no alcanza objetivos con su ERP; 50 % lo cambia en 3 años | Byte TI, mayo 2025 (webinar) |
| 70 % de implantaciones fracasan parcialmente por falta de alineación con usuarios | McKinsey, citado en Byte TI mayo 2025 |
| 74 % mejoró sus decisiones al añadir analítica al ERP | Deloitte, citado en Byte TI mayo 2025 |
| >60 % de organizaciones migrando su ERP a la nube | Gartner, citado en Byte TI mayo 2025 |
| 85 % reforzó políticas de seguridad al adoptar ERP en nube | KPMG, citado en Byte TI mayo 2025 |
| 82 % de industriales españolas renovó su ERP en 10 años | Forterro/OnePoll, Byte TI sept. 2025 |
| 47 % usa ERP vs. 38 % CRM (empresas >10 empleados, España) | Byte TI, febrero 2019 |

---

## 9. Conexión con el Tema 1

| Concepto del Tema 1 | Cómo aparece en el Tema 2 |
|---|---|
| *"Toda decisión tecnológica debe responder a una necesidad del negocio"* | "Primero se entiende el problema; después se selecciona la tecnología" |
| Área de decisión **"Sistema empresarial"** (¿ERP, CRM, especializada o propia?) | Todo este tema desarrolla esa decisión |
| Área de decisión **"Infraestructura"** (on-premise, nube, híbrido) | Debate nube vs. on-premise en las lecturas |
| Preguntas guía **P-D-D-R** (Proceso, Datos, Decisión, Riesgo) | Matriz problema → solución → información → integración → **riesgo** |
| Cadena **Misión → … → TI → Métricas** | Medición del **ROI** del ERP; un ERP "excelente" que no responde al objetivo forma parte del 40 % que fracasa |
| *"Una herramienta excelente puede no ser conveniente"* | Conclusión de "5 ERPs a examen": depende de necesidades y recursos |
| Los datos generan riesgos | Datos sensibles del CRM, perfilamiento, exceso de contacto, seguridad del ERP en nube |

---

## 10. Glosario

| Término | Significado |
|---|---|
| **Silo de información** | Datos encerrados en un área o sistema que no se comparten con el resto |
| **Dato transaccional** | Registro de una operación (venta, compra, pago, movimiento de inventario) |
| **Trazabilidad** | Capacidad de seguir el rastro de una operación de principio a fin |
| **Parametrización** | Configurar el sistema (reglas, catálogos, flujos) para que se ajuste a la empresa |
| **Migración de datos** | Trasladar datos de sistemas antiguos al nuevo, limpiándolos y validándolos |
| **Lead / prospecto** | Cliente potencial que mostró interés |
| **Oportunidad** | Posible venta concreta en seguimiento |
| **Fidelización / retención** | Lograr que el cliente siga comprando y no se vaya a la competencia |
| **Front office / Back office** | Áreas de contacto con el cliente (CRM) / áreas de operación interna (ERP) |
| **Visión 360°** | Vista completa del cliente o del negocio integrando todas las fuentes |
| **SaaS** | *Software as a Service*: software en la nube pagado por suscripción |
| **API** | Interfaz que permite que dos sistemas se comuniquen e intercambien datos |
| **iPaaS** | Plataforma en la nube para integrar aplicaciones |
| **RPA** | Automatización robótica de procesos: "robots" de software que ejecutan tareas repetitivas |
| **Low-code** | Plataformas para crear aplicaciones con poca programación |
| **ROI** | Retorno sobre la inversión |
| **Quick wins** | Victorias tempranas: resultados rápidos que generan confianza en el proyecto |
| **Triple restricción** | Equilibrio entre alcance, tiempo y costos de un proyecto |
| **Vertical (ERP vertical)** | Versión diseñada para un sector específico |

---

## 11. Errores comunes

| ❌ Error | ✅ Forma correcta |
|---|---|
| "ERP y CRM son lo mismo" | ERP = procesos internos (¿cómo opera?); CRM = relación con el cliente (¿cómo se relaciona?) |
| "Con comprar el ERP se resuelven los problemas" | Requiere parametrización, rediseño de procesos, migración de datos y gestión del cambio |
| "Lo importante es el software, no quién lo implanta" | El equipo implantador es tan importante como el producto |
| "Más módulos = mejor" | Un ERP modular permite crecer por fases según la necesidad real |
| "El CRM sirve para enviar más publicidad" | Sirve para comunicar en el momento, mensaje y canal adecuados |
| "Pasar a la nube ya es transformación digital" | Mover sistemas a la nube sin cambiar procesos no aporta valor suficiente |
| "Un ERP integra datos, así que los datos serán buenos" | Datos iniciales malos → el sistema acelera errores |
| "KM es simplemente guardar documentos" | Es un ciclo (crear, capturar, organizar, compartir, aplicar) y su principal reto es cultural |

---

## 12. Quiz de selección única

> Seleccione la opción correcta. Las respuestas están al final.

**1. ¿Qué diferencia mejor el foco de un ERP del de un CRM?**
- A) El ERP es para grandes empresas y el CRM para pymes.
- B) El ERP mira los procesos internos y el CRM la relación con clientes.
- C) El ERP gestiona documentos y el CRM gestiona el talento humano.
- D) El ERP funciona on-premise y el CRM funciona en la nube.

**2. Según la lectura "Gestionar el ERP y el CRM", ¿qué porcentaje de empresas que implantan un ERP no alcanza sus objetivos?**
- A) 10 %
- B) 25 %
- C) 70 %
- D) 40 %

**3. ¿Qué categoría de software se enfoca en proveedores, logística y cadena de abastecimiento?**
- A) SCM
- B) HCM
- C) ECM
- D) KM

**4. ¿Cuál es el orden correcto del ciclo del cliente en un CRM?**
- A) Conversión → Atracción → Fidelización → Servicio
- B) Servicio → Atracción → Conversión → Fidelización
- C) Atracción → Conversión → Servicio → Fidelización
- D) Atracción → Servicio → Conversión → Fidelización

**5. En la lectura "¿Cómo implantamos un ERP?", la "triple restricción" de un proyecto está formada por:**
- A) Alcance, tiempo y costos.
- B) Calidad, riesgo y alcance.
- C) Personas, procesos y tecnología.
- D) Costos, calidad y usuarios.

**6. ¿Cuál es el orden del ciclo de gestión del conocimiento visto en clase?**
- A) Capturar → Crear → Compartir → Organizar → Aplicar
- B) Crear → Organizar → Capturar → Aplicar → Compartir
- C) Crear → Capturar → Organizar → Compartir → Aplicar
- D) Organizar → Crear → Capturar → Compartir → Aplicar

**7. Según la síntesis del tema, ¿qué ocurre cuando un sistema trabaja sin datos confiables?**
- A) La inteligencia artificial compensa los errores.
- B) La integración corrige los datos automáticamente.
- C) Los indicadores siguen siendo igual de útiles.
- D) El sistema solo acelera los errores.

**8. ¿Cuál es el ejemplo clásico, visto en clase, de una empresa que opera sin ERP?**
- A) Mercadeo envía la misma campaña varias veces.
- B) Ventas promete un producto que no hay en inventario.
- C) Recursos Humanos pierde expedientes del personal.
- D) La gerencia contrata un proveedor de nube costoso.

**9. Un cliente empieza a enviar a spam los correos de una empresa por exceso de mensajes. ¿Qué problema describe?**
- A) Saturación de marca.
- B) Daño reputacional.
- C) Desconfianza del cliente.
- D) Baja efectividad.

**10. ¿Cuáles son los cuatro procesos de la gestión de riesgos descritos por Javier Boza?**
- A) Identificación, análisis, planificación de la respuesta, supervisión y control.
- B) Diagnóstico, compra, instalación y capacitación del personal.
- C) Planificación, ejecución, auditoría externa y cierre contable.
- D) Detección, eliminación, documentación y reporte a gerencia.

**11. En "5 ERPs a examen", ¿qué solución destaca para pequeñas empresas por ser 100 % nube y centrada en contabilidad y facturación?**
- A) SAP Cloud ERP
- B) Wolters Kluwer a3innuva ERP
- C) Sage X3
- D) Solmicro ERP

**12. Según la lectura de 2019, ¿qué pasa si una empresa lleva sus sistemas a la nube sin cambiar ni adaptar sus procesos?**
- A) Obtiene el mayor ahorro posible de la migración.
- B) Sigue la estrategia que recomiendan los fabricantes.
- C) No obtiene un valor suficiente de la migración.
- D) Elimina por completo la resistencia al cambio.

**13. ¿Qué ventaja principal tiene un ERP modular según la lectura de 2025?**
- A) Instalar todos los módulos desde el inicio para evitar migraciones.
- B) Combinar módulos de varios proveedores sin integrarlos.
- C) Crecer por fases, implementando solo los módulos necesarios.
- D) Sustituir el CRM por un módulo de contabilidad avanzada.

**14. En la cadena de valor de los datos del repaso, ¿qué etapa viene inmediatamente después de "Analizar"?**
- A) Decidir
- B) Organizar
- C) Impactar
- D) Recolectar

**15. ¿Para qué usan el CRM los bancos locales (BCR, BAC, Davivienda) según la clase?**
- A) Para calcular la planilla de sus colaboradores.
- B) Para controlar el inventario de sus sucursales.
- C) Para depreciar los activos de cada agencia.
- D) Para segmentar clientes y personalizar ofertas.

**16. En el caso Comercial Sol Norte, "los procedimientos dependen de personas específicas". ¿Qué solución atiende directamente ese problema?**
- A) CRM
- B) Gestión del conocimiento
- C) SCM
- D) ECM

<details>
<summary><b>🔑 Ver respuestas y explicación</b></summary>

| # | Resp. | Explicación |
|---|---|---|
| 1 | **B** | ERP: ¿cómo opera la empresa? CRM: ¿cómo se relaciona con el cliente? Ambos pueden ser nube u on-premise y para cualquier tamaño. |
| 2 | **D** | 40 % no alcanza objetivos y 50 % cambia de ERP en 3 años. El 70 % es el dato de McKinsey sobre fracasos parciales por falta de alineación con usuarios. |
| 3 | **A** | SCM = Supply Chain Management. HCM es talento, ECM documentos, KM conocimiento. |
| 4 | **C** | Primero se atrae (leads), se convierte (venta), se atiende (servicio) y se fideliza. |
| 5 | **A** | Si cambia uno de los tres, afecta a los otros; la calidad depende de su equilibrio. |
| 6 | **C** | Crear, Capturar, Organizar, Compartir, Aplicar (y el ciclo se reinicia). |
| 7 | **D** | "La calidad de datos condiciona la calidad de decisiones." |
| 8 | **B** | Sin integración, Ventas no ve el inventario real. |
| 9 | **D** | Baja efectividad: el cliente ignora, manda a spam o bloquea. La saturación describe la molestia o la percepción de empresa invasiva. |
| 10 | **A** | Protocolizar esos 4 procesos hace al proyecto más predecible. |
| 11 | **B** | SAP destaca por cubrir 25 sectores; Sage X3 por adaptarse a varios países; Solmicro por sus 10 verticales. |
| 12 | **C** | La nube aporta valor cuando forma parte de una transformación global de la empresa. |
| 13 | **C** | Evita sobredimensionar el sistema y adapta la herramienta a la necesidad real. |
| 14 | **A** | Recolectar → Organizar → Analizar → **Decidir** → Impactar. |
| 15 | **D** | Segmentan según el historial financiero y ofrecen tarjetas o créditos personalizados. |
| 16 | **B** | El conocimiento que no se documenta se pierde cuando la persona no está. |

**Distribución:** A = 4 · B = 4 · C = 4 · D = 4

</details>

---

## 13. Preguntas de análisis

### Análisis 1 — Comercial Sol Norte: ¿por dónde empezar? *(integra Tema 1 + Tema 2)*

**Contexto:** Comercial Sol Norte tiene 6 tiendas, vende por WhatsApp, tiene una página web básica y una bodega central. Vende electrodomésticos, artículos del hogar y repuestos. Cada tienda maneja su inventario en hojas de cálculo y los vendedores registran clientes en archivos separados. La gerencia no sabe qué productos rotan por zona, hay quiebres de inventario, los clientes reclaman falta de seguimiento, los vendedores pierden el historial de conversaciones y los procedimientos dependen de personas específicas.

a) Construya la **matriz** problema → solución → información clave → integración → riesgo para **al menos 5 problemas**.
b) La empresa solo puede financiar **un** proyecto este año. Usando la **cadena de alineamiento del Tema 1** (misión → visión → objetivos → estrategia → TI → métricas), justifique cuál implementaría primero.
c) Aplique las preguntas **P-D-D-R** (Proceso, Datos, Decisión, Riesgo) a la solución elegida.
d) Considerando que el **40 %** de las implantaciones de ERP no logra sus objetivos, proponga **dos acciones concretas** para no formar parte de esa estadística.

<details>
<summary><b>🧭 Pistas</b></summary>

- Varios problemas comparten una raíz: **inventario y clientes en archivos aislados** ("cada tienda tiene su propia verdad").
- Un **BI** para saber qué rota por zona no sirve si los datos de inventario no son confiables → la base suele ser ERP (inventario + ventas) o un CRM, según el objetivo estratégico que usted plantee.
- Si su objetivo es **retener clientes** (reclamos, historial perdido), el CRM gana fuerza; si es **reducir quiebres y controlar costos**, el ERP. Lo que se evalúa es la **coherencia** entre objetivo, decisión e indicador.
- Indicadores posibles: % de quiebres de stock, rotación por zona, tiempo de respuesta al cliente, % de clientes recurrentes.
- Acciones contra el fracaso: análisis previo de procesos, ERP modular por fases, quick wins, formación, respaldo de la gerencia, implantador certificado, limpieza de datos antes de migrar.

</details>

### Análisis 2 — Nube, on-premise o híbrido *(Tema 1: decisión de infraestructura + lecturas)*

Una cooperativa de ahorro y crédito costarricense con 12 sucursales quiere renovar su ERP (que tiene 15 años) e incorporar un CRM. El gerente de TI defiende mantener todo **on-premise** por la sensibilidad de los datos financieros de los asociados (en Costa Rica rige la Ley 8968 de protección de datos personales). La gerencia financiera prefiere la **nube** por costos y rapidez.

a) Presente **tres argumentos** de cada posición usando las lecturas de *Byte TI* (2019 y 2025).
b) ¿Qué opina de la afirmación *"la nube es segura por defecto"*? Justifique con lo que dicen las lecturas sobre seguridad multicapa y configuración interna de roles y permisos.
c) Proponga una decisión (nube, on-premise o **híbrido**) y explique cómo se alinea con un objetivo estratégico de la cooperativa.
d) ¿Qué **riesgo ético** asociado al CRM (repaso de los documentales) debería gestionar la cooperativa y cómo?

<details>
<summary><b>🧭 Pistas</b></summary>

- **A favor de la nube:** pago por uso, inversión fraccionada, escalabilidad, actualizaciones automáticas, movilidad, proveedores con más recursos de seguridad, y los fabricantes priorizan la nube.
- **A favor de on-premise:** criticidad de los datos, políticas internas de seguridad y regulaciones de protección de datos (argumento citado en la lectura de 2025).
- La lectura de 2025 advierte que **el cumplimiento depende también de cómo se configure** el sistema; la carta del director de ese número plantea justamente que la nube **no** es segura por defecto.
- El modelo **híbrido** es una opción que la comparativa de 2025 muestra como frecuente (39 % de industriales españolas).
- Riesgo ético: perfilamiento financiero, uso secundario de datos, exceso de contacto (ofertas de crédito invasivas), sesgos en la segmentación.

</details>

### Análisis 3 — ¿Cómo sabremos que el ERP funcionó? *(Tema 1: métricas + Tema 2: ROI y personas)*

Una distribuidora de repuestos implantó un ERP hace 8 meses. La gerencia está molesta: "gastamos mucho y nadie lo usa bien; los contadores siguen trabajando en Excel".

a) Usando la lectura sobre el departamento de contabilidad, identifique **qué pudo haber fallado** (mínimo tres causas).
b) Diseñe un **tablero de 5 indicadores** para medir el ROI: al menos 3 cuantitativos y 1 cualitativo.
c) Explique la idea de las **"hojas de cálculo satélite"** que orbitan alrededor del ERP (lectura de 2019) y qué revelan sobre la adecuación del sistema.
d) Proponga un plan de rescate basado en **quick wins** y en la **gestión del cambio**.

<details>
<summary><b>🧭 Pistas</b></summary>

- Causas probables: falta de alineación con usuarios finales (dato del 70 % de McKinsey), formación insuficiente, poco respaldo de la dirección, procesos no rediseñados, alcance mal definido, mala migración de datos, ERP que no cubre necesidades reales.
- Indicadores: tiempo de cierre contable, errores contables, costo por factura procesada, horas en tareas manuales, ahorro en auditoría; cualitativos: satisfacción del usuario, % de tareas repetitivas eliminadas.
- Hojas satélite = síntoma de que el ERP **no soporta** procesos que la empresa necesita, o de que los usuarios **no confían** en él o no saben usarlo.
- Plan: entornos de prueba, comunicar beneficios, empezar por la tarea más tediosa que el ERP pueda eliminar, soporte continuo del proveedor.

</details>

### Análisis 4 — CRM: ¿personalización o invasión? *(repaso documentales + CRM)*

Un banco usa su CRM para detectar que un cliente acaba de recibir un aumento salarial (por los depósitos de planilla) y en una semana le envía 9 ofertas de crédito por correo, WhatsApp y llamadas.

a) Identifique qué problemas del **exceso de contacto** se pueden presentar.
b) ¿En qué punto de la cadena *recolectar → organizar → analizar → decidir → impactar* se produjo la mala decisión?
c) Rediseñe la estrategia aplicando lo que **sí debería hacer un CRM** (segmentación, frecuencia, integración de canales, medición).
d) ¿Dónde está el límite entre **ventaja competitiva** y **problema ético** en este caso?

---

## 14. Material pedagógico adicional

### 14.1 Ejercicio de clasificación rápida

¿Qué tipo de sistema atiende cada necesidad? (ERP, CRM, KM, BI, SCM, HCM, ECM, BPM)

1. Controlar contratos firmados y expedientes con su historial de versiones.
2. Saber qué clientes tienen riesgo de abandonar.
3. Pagar la planilla y registrar evaluaciones de desempeño.
4. Ver un tablero con ventas, margen y metas por región.
5. Registrar la orden de compra, la recepción en bodega y el pago al proveedor en una sola transacción.
6. Documentar cómo resolver las 20 fallas técnicas más comunes.
7. Coordinar con proveedores los tiempos de entrega y la logística.
8. Modelar y automatizar el flujo de aprobación de solicitudes de crédito.

<details>
<summary>Ver respuestas</summary>

1 → ECM · 2 → CRM · 3 → HCM · 4 → BI · 5 → ERP · 6 → KM · 7 → SCM · 8 → BPM

</details>

### 14.2 Trucos para memorizar

- **ERP = "Empresa por dentro: Recursos y Procesos"** → integra la operación interna.
- **CRM = "Cliente, Relación, Memoria"** → la memoria de la empresa sobre sus clientes.
- **Ciclo CRM — "A-C-S-F":** Atraer, Convertir, Servir, Fidelizar.
- **Ciclo KM — "Cr-Ca-O-Co-A":** Crear, Capturar, Organizar, Compartir, Aplicar.
- **Triple restricción — "ATC":** Alcance, Tiempo, Costo.
- **Implantación según la lectura de 2025 — "C-A-T-F":** Cambio cultural, Alcance, Tiempo de usuarios, Formación.

### 14.3 Flashcards

| Frente | Reverso |
|---|---|
| 4 dimensiones del software empresarial | Proceso · Información · Integración · Decisión |
| 4 objetivos del ERP | Información confiable en tiempo real · menos duplicidad · eficiencia y planificación · soporte al crecimiento |
| 4 tendencias del ERP (presentación) | Nube/SaaS · móvil · IA · microservicios y APIs |
| 4 tipos de datos del CRM | Identidad · Interacción · Comportamiento · Valor |
| 5 problemas del exceso de contacto | Saturación · desconfianza · daño a la marca · baja efectividad · abandono |
| Las 3 modalidades de instalación | Nube (SaaS) · on-premise · híbrido |
| Indicadores cuantitativos de ROI del ERP | Tiempos operativos · errores contables · costos de auditoría · cumplimiento normativo |
| Pilares del negocio conectado (Oracle) | CRM (cliente) · ERP (finanzas) · HCM (talento) |
| Pregunta clave para elegir un ERP | ¿Está la empresa dispuesta a adaptar procesos y datos? |
| Primera pregunta de una buena decisión de TI | ¿Qué problema de negocio necesito resolver? |

### 14.4 Próximo paso

El repaso cerró con la pregunta: **¿qué proceso de negocio vale la pena modelar y mejorar primero?** → todo indica que el siguiente tema será **BPM / modelado de procesos**.
