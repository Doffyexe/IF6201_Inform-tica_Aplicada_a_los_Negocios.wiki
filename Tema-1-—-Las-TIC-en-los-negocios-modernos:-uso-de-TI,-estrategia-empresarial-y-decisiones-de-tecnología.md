# IF6201 · Informática Aplicada a los Negocios
## Tema 1 — Las TIC en los negocios modernos: uso de TI, estrategia empresarial y decisiones de tecnología

> **Idea central del tema:** la tecnología no se estudia como un fin en sí misma, sino como un **medio** para mejorar procesos, tomar decisiones y apoyar la estrategia de una organización. **Toda decisión tecnológica debe responder a una necesidad del negocio.**

---

## 1. Resumen de la materia

### 1.1 Propósito de la sesión: Diagnosticar → Conectar → Alinear

La clase sigue un hilo conductor de tres pasos:

| Paso | ¿Qué significa? |
|---|---|
| **1. Diagnosticar** | Reconocer cómo entendemos hoy el uso de TI en las organizaciones (nuestros supuestos de partida). |
| **2. Conectar** | Relacionar las TIC con **procesos, clientes, datos y decisiones**. |
| **3. Alinear** | Vincular **misión, visión, objetivos y estrategia** con las decisiones de TI. |

El diagnóstico no es un examen: sirve para saber desde dónde parte el grupo.

### 1.2 Las cuatro preguntas guía (plantilla mental para todo el curso)

Cada vez que analice una tecnología en una empresa, hágase estas cuatro preguntas. Volverán a aparecer cuando se estudien ERP, CRM, BPM, minería de procesos, IA y transformación digital.

| # | Pregunta | Ejemplos |
|---|---|---|
| 1 | **¿Qué proceso mejora?** | Ventas, compras, atención, inventario, finanzas, producción |
| 2 | **¿Qué datos genera?** | Clientes, transacciones, tiempos, reclamos, hábitos, ubicaciones |
| 3 | **¿Qué decisión apoya?** | Invertir, priorizar, automatizar, recomendar, controlar, rediseñar |
| 4 | **¿Qué riesgo introduce?** | Privacidad, dependencia, errores, sesgos, costos, resistencia al cambio |

> 💡 **Truco para recordarlas — "P-D-D-R":** **P**roceso · **D**atos · **D**ecisión · **R**iesgo.

### 1.3 Evolución del papel de las TIC: de soporte operativo a motor de negocio

Las TIC ya no solo "mantienen sistemas": **conectan personas, procesos, datos, clientes y decisiones.**

| Momento | Papel de TI | Visión típica |
|---|---|---|
| **Antes** | Automatizar tareas y registrar información | "El departamento que arregla computadoras" |
| **Ahora** | Crear capacidades para competir y adaptarse | Capacidad estratégica que habilita nuevos modelos de operación y servicio |
| **Reto** | Alinear tecnología con objetivos de negocio | El desafío permanente de la gestión de TI |

### 1.4 ¿Dónde impactan las TIC en una organización?

Las TIC **habilitan** seis ámbitos, y **un mismo sistema puede tocar varios a la vez**:

```mermaid
graph TD
    TIC((TIC<br/>habilitan))
    TIC --> D[📊 Datos]
    TIC --> P[⚙️ Procesos]
    TIC --> C[🤝 Clientes]
    TIC --> PE[👥 Personas]
    TIC --> E[🧭 Estrategia]
    TIC --> DE[🎯 Decisiones]
```

¿Cuál ámbito es el más importante? **No hay una única respuesta: depende de la situación de negocio.**

### 1.5 Decisiones de TI con impacto de negocio

Hay decisiones que **parecen técnicas pero cambian la operación y la estrategia**:

| Área de decisión | Pregunta clave |
|---|---|
| **Sistema empresarial** | ¿ERP, CRM, herramienta especializada o desarrollo propio? |
| **Datos** | ¿Qué información recolectar, cómo integrarla y quién puede usarla? |
| **Infraestructura** | ¿On-premise, nube o híbrido? ¿Seguridad, continuidad y costos? |
| **Automatización** | ¿Qué proceso automatizar y qué trabajo humano debe mantenerse? |
| **Experiencia del cliente** | ¿Canales digitales, autoservicio, personalización o atención humana? |

Todas convergen en una sola pregunta: **¿qué objetivo empresarial estamos tratando de lograr?**

> ⚠️ Una herramienta puede ser **excelente** y aun así **no ser conveniente** para una empresa si no responde a un objetivo, presupuesto, capacidad o proceso concreto.

### 1.6 Misión, visión, objetivos y estrategia

Antes de decidir tecnología, hay que saber **hacia dónde va la organización**.

| Concepto | Definición | Pregunta que responde |
|---|---|---|
| **Misión** | Razón de ser: qué hace la organización, para quién y con qué propósito | ¿Para qué existimos? *(presente)* |
| **Visión** | Aspiración futura: hacia dónde quiere llegar | ¿A dónde queremos llegar? *(futuro)* |
| **Objetivos** | Resultados concretos, **medibles** y alcanzables que guían la acción | ¿Qué resultados buscamos? |
| **Estrategia** | Decisiones y caminos para lograr los objetivos **con recursos limitados** | ¿Cómo competiremos? |

### 1.7 La cadena de alineamiento: de la estrategia a las decisiones de TI

La tecnología debe **traducir objetivos en capacidades concretas**. Si falta un eslabón, la decisión de TI pierde sentido o es difícil de justificar.

```mermaid
graph LR
    M[Misión<br/>¿Para qué existimos?] --> V[Visión<br/>¿A dónde queremos llegar?]
    V --> O[Objetivos<br/>¿Qué resultados buscamos?]
    O --> E[Estrategia<br/>¿Cómo competiremos?]
    E --> T[TI<br/>¿Qué capacidades necesitamos?]
    T --> MT[Métricas<br/>¿Cómo sabremos que funcionó?]
```

**Ejemplo del curso:** objetivo *"reducir tiempos de atención"* → decisión de TI *"automatizar el seguimiento y medir tiempos por etapa"*.

> Observe que la cadena **termina en métricas**: una decisión de TI sin indicador no permite demostrar su impacto.

### 1.8 Mini-caso: empresa de entregas locales

La empresa quiere **crecer sin perder control operativo**.

| Situación actual | Decisiones posibles |
|---|---|
| Pedidos por WhatsApp | CRM para seguimiento |
| Inventario manual | ERP o módulo de inventario |
| Retrasos frecuentes | Tablero de indicadores |
| Clientes preguntan por el estado del pedido | Automatización de notificaciones |
| Poca información para decidir | App o portal de clientes |

**Pregunta de discusión:** ¿cuál sería la **primera** decisión de TI y cómo se justifica desde la estrategia? No basta con decir "comprar un sistema": hay que explicar **qué problema resuelve** y **cómo se medirá** si funcionó.

### 1.9 Ideas de cierre

1. Las TIC tienen valor cuando **resuelven problemas reales** del negocio.
2. Los datos permiten **observar, decidir y mejorar**, pero también **generan riesgos**.
3. Misión, visión, objetivos y estrategia **orientan** las decisiones de TI.

**Próximo tema:** software empresarial, ERP y CRM. Pregunta que queda abierta: *¿qué sistema necesita la empresa para convertir datos y procesos en capacidades?*

---

## 2. Glosario rápido

| Término | Significado en el contexto del curso |
|---|---|
| **TIC** | Tecnologías de la Información y la Comunicación: herramientas para capturar, procesar, almacenar y transmitir información. |
| **ERP** | *Enterprise Resource Planning*: sistema que integra procesos internos (finanzas, inventario, compras, producción). |
| **CRM** | *Customer Relationship Management*: sistema para gestionar la relación y el seguimiento de clientes. |
| **On-premise** | Infraestructura instalada y administrada en las propias instalaciones de la empresa. |
| **Nube** | Infraestructura o servicios ofrecidos por un proveedor externo a través de internet. |
| **Híbrido** | Combinación de infraestructura propia y en la nube. |
| **Alineamiento estratégico** | Coherencia entre las decisiones de TI y los objetivos del negocio. |
| **Indicador / métrica** | Dato que permite medir si una decisión logró el resultado esperado. |
| **Capacidad** | Algo que la organización puede hacer gracias a la combinación de personas, procesos y tecnología. |

---

## 3. Errores comunes que debe evitar en el examen

| ❌ Error frecuente | ✅ Forma correcta de pensarlo |
|---|---|
| "La empresa debe comprar el mejor sistema del mercado." | El mejor sistema es el que responde a un objetivo, presupuesto, capacidad y proceso concretos. |
| Confundir misión con visión. | Misión = razón de ser (**hoy**). Visión = aspiración (**futuro**). |
| Plantear objetivos vagos ("mejorar el servicio"). | Los objetivos deben ser medibles: "reducir el tiempo de entrega de 3 a 2 días en 6 meses". |
| Proponer tecnología sin indicador. | Toda propuesta debe indicar **cómo se sabrá que funcionó**. |
| Ver solo los beneficios de una tecnología. | Siempre considerar el **riesgo**: privacidad, dependencia, errores, sesgos, costos, resistencia. |
| Pensar que TI solo da soporte técnico. | Hoy TI es un **motor de negocio** que crea capacidades para competir. |

---

## 4. Quiz de selección única

> Instrucciones: seleccione la opción correcta. Las respuestas están al final de la sección.

**1. ¿Cuál es la idea central que guía el estudio de las TIC en este curso?**
- A) Las TIC deben adoptarse en cuanto aparecen en el mercado.
- B) Las TIC son responsabilidad exclusiva del departamento técnico.
- C) Las TIC son un medio para apoyar procesos, decisiones y estrategia.
- D) Las TIC valen por su sofisticación y su nivel de innovación.

**2. ¿Cuál de las siguientes NO forma parte de las cuatro preguntas guía?**
- A) ¿Qué marca de proveedor es la más reconocida?
- B) ¿Qué datos genera la tecnología?
- C) ¿Qué riesgo introduce la tecnología?
- D) ¿Qué decisión apoya la tecnología?

**3. "Ser la plataforma de entregas preferida de Centroamérica en 2030" corresponde a:**
- A) La misión de la empresa.
- B) Un objetivo medible.
- C) Una métrica de desempeño.
- D) La visión de la empresa.

**4. Según la sesión, ¿qué caracteriza el papel actual de las TIC en las organizaciones?**
- A) Registrar transacciones y reparar equipos.
- B) Crear capacidades para competir y adaptarse.
- C) Reducir el número de empleados.
- D) Sustituir la estrategia empresarial.

**5. En la cadena de alineamiento, ¿qué eslabón responde a "¿Cómo sabremos que funcionó?"**
- A) Métricas.
- B) Objetivos.
- C) Estrategia.
- D) Visión.

**6. ¿Qué define mejor a la estrategia?**
- A) Una frase que describe la aspiración futura de la empresa.
- B) La razón de ser de la organización y su público.
- C) Un resultado numérico que se espera alcanzar.
- D) Caminos para lograr objetivos con recursos limitados.

**7. Elegir entre "on-premise, nube o híbrido" es una decisión del área de:**
- A) Experiencia del cliente.
- B) Infraestructura.
- C) Automatización.
- D) Sistema empresarial.

**8. ¿Por qué una herramienta excelente podría NO convenirle a una empresa?**
- A) Porque las herramientas excelentes siempre son inseguras.
- B) Porque solo las empresas grandes pueden usarlas.
- C) Porque puede no responder a su objetivo, presupuesto o proceso.
- D) Porque la tecnología nunca tiene impacto en la estrategia.

**9. ¿Cuál de los siguientes es un riesgo que puede introducir una tecnología?**
- A) Mayor visibilidad de los procesos.
- B) Mejor seguimiento de clientes.
- C) Reducción de tiempos de atención.
- D) Dependencia de un proveedor.

**10. ¿Cuál de estos enunciados es un objetivo bien planteado?**
- A) Reducir en 20 % los reclamos por retraso durante el próximo semestre.
- B) Ser una empresa reconocida por su excelente servicio al cliente.
- C) Brindar soluciones de entrega a las familias de la zona.
- D) Usar tecnología moderna en todas las áreas de la empresa.

**11. En el mini-caso de entregas, los clientes preguntan constantemente por el estado de su pedido. ¿Qué decisión ataca directamente ese problema?**
- A) Un módulo de inventario.
- B) Un tablero interno de ventas.
- C) Automatización de notificaciones.
- D) Migrar los servidores a la nube.

**12. Un mismo sistema de TI puede impactar al mismo tiempo procesos, clientes, datos, personas y estrategia. Esto implica que:**
- A) Basta con analizar el impacto técnico del sistema.
- B) Su evaluación debe considerar varios ámbitos del negocio.
- C) Siempre conviene priorizar el ámbito de datos.
- D) Los sistemas deben limitarse a un único ámbito.

<details>
<summary><b>🔑 Ver respuestas y explicación</b></summary>

| # | Resp. | Explicación |
|---|---|---|
| 1 | **C** | La tecnología no es un fin en sí misma; es un medio al servicio del negocio. |
| 2 | **A** | Las cuatro preguntas son: proceso, datos, decisión y riesgo. La marca del proveedor no es una de ellas. |
| 3 | **D** | Expresa una aspiración futura (hacia dónde quiere llegar), lo cual define a la visión. |
| 4 | **B** | Se pasó de "automatizar y registrar" (antes) a "crear capacidades para competir y adaptarse" (ahora). |
| 5 | **A** | Las métricas cierran la cadena y permiten demostrar el impacto de la decisión de TI. |
| 6 | **D** | A = visión, B = misión, C = objetivo/meta. La estrategia es el *cómo* con recursos limitados. |
| 7 | **B** | Dónde y cómo se aloja la tecnología (incluye seguridad, continuidad y costos) es infraestructura. |
| 8 | **C** | La conveniencia depende del objetivo, presupuesto, capacidad y proceso concretos de cada empresa. |
| 9 | **D** | Las demás opciones son beneficios. Los riesgos citados: privacidad, dependencia, errores, sesgos, costos y resistencia. |
| 10 | **A** | Es concreto, medible (20 %) y tiene plazo. B se parece a una visión, C a una misión y D es un medio, no un resultado. |
| 11 | **C** | Las notificaciones automáticas informan al cliente sin que tenga que preguntar. |
| 12 | **B** | Por eso ningún ámbito es "el más importante" en abstracto: depende de la situación de negocio. |

**Distribución de respuestas:** A = 3 · B = 3 · C = 3 · D = 3

</details>

---

## 5. Preguntas de análisis

### Pregunta de análisis 1 — Priorizar con la cadena de alineamiento

La empresa de entregas locales del mini-caso tiene presupuesto **solo para una** de las cinco decisiones posibles (CRM, ERP/inventario, tablero de indicadores, notificaciones automáticas o app/portal).

a) Proponga una misión y un objetivo **medible** para la empresa.
b) Elija **una** decisión de TI y justifíquela recorriendo toda la cadena: misión → visión → objetivos → estrategia → TI → métricas.
c) Aplique las cuatro preguntas guía (P-D-D-R) a su decisión.
d) ¿Por qué descartó al menos otra de las opciones?

<details>
<summary><b>🧭 Pistas para construir una buena respuesta</b></summary>

- Observe que varios síntomas tienen una **causa común**: si los pedidos llegan desordenados por WhatsApp y no hay datos, es difícil saber de dónde vienen los retrasos.
- Una respuesta sólida suele reconocer que un **tablero de indicadores sin datos confiables** sirve de poco, por lo que conviene primero capturar bien la información (por ejemplo, con un CRM o un sistema de pedidos).
- No existe una única respuesta correcta: se evalúa la **coherencia de la justificación** y la presencia de un **indicador** concreto (ej.: % de entregas a tiempo, tiempo promedio por pedido, número de consultas de "¿dónde está mi pedido?").
- No olvide el riesgo: ¿resistencia del personal acostumbrado a WhatsApp? ¿costos de licencias? ¿privacidad de los datos de clientes?

</details>

### Pregunta de análisis 2 — ¿Herramienta excelente o herramienta conveniente?

Una cadena de restaurantes costarricense con 6 locales tiene como visión *"ser la opción favorita de comida casual en la GAM por su experiencia personalizada"*. El gerente quiere implementar un sistema de IA que recomiende platillos a cada cliente según su historial, el mismo que usa una cadena internacional con 2.000 locales.

a) Clasifique esta iniciativa dentro de las cinco áreas de decisión de TI (puede ser más de una) y explique por qué.
b) Desde el principio de que *"una herramienta puede ser excelente y aun así no ser conveniente"*, identifique al menos **tres condiciones** que la cadena debería verificar antes de invertir.
c) ¿Qué riesgos introduce esta tecnología? Considere especialmente los **datos** que necesita.
d) Proponga una alternativa más modesta que también esté alineada con la visión, junto con el indicador que usaría para medirla.

<details>
<summary><b>🧭 Pistas para construir una buena respuesta</b></summary>

- Áreas involucradas: **experiencia del cliente** (personalización) y **datos** (qué recolectar, cómo integrarlo, quién lo usa); posiblemente **infraestructura**.
- Condiciones a verificar: ¿existen datos históricos suficientes por cliente? ¿hay presupuesto y capacidad técnica? ¿los procesos actuales capturan quién compra qué? ¿la escala de 6 locales justifica la inversión?
- Riesgos: privacidad, dependencia del proveedor, sesgos en las recomendaciones, costos y resistencia del personal.
- Alternativas: programa de lealtad digital, registro de preferencias en el punto de venta, encuesta de satisfacción automatizada. Indicadores posibles: frecuencia de visita, ticket promedio, % de clientes recurrentes, NPS.

</details>

---

## 6. Material pedagógico adicional

### 6.1 Ejercicio de clasificación (autoevaluación rápida)

Indique si cada frase es **Misión (M)**, **Visión (V)**, **Objetivo (O)** o **Estrategia (E)**:

1. "Aumentar en 15 % las ventas en línea durante 2027."
2. "Ofrecer productos financieros accesibles a pequeños emprendedores."
3. "Competir por conveniencia mediante entregas en menos de 2 horas."
4. "Ser el banco digital líder para pymes en la región."

<details>
<summary>Ver respuestas</summary>

1 → **O** (medible y con plazo) · 2 → **M** (qué hace y para quién) · 3 → **E** (cómo competir) · 4 → **V** (aspiración futura)

</details>

### 6.2 Plantilla de trabajo (la que se pidió en clase)

Úsela para practicar con cualquier empresa real que conozca (Walmart, BAC, Uber, Automercado, la misma UCR…):

| Empresa | Misión (1 frase) | Objetivo medible | Decisión de TI | Dato / indicador | Riesgo a considerar |
|---|---|---|---|---|---|
| *Ejemplo: tienda en línea* | *Llevar productos de calidad a domicilio a todo el país* | *Reducir entregas tardías de 18 % a 8 % en 6 meses* | *Sistema de rastreo con notificaciones automáticas* | *% de entregas a tiempo* | *Dependencia del proveedor de rastreo* |
| | | | | | |

> 💡 Las mejores respuestas suelen destacar en el **indicador**, porque obliga a pensar cómo se medirá el impacto.

### 6.3 Tarjetas de repaso (flashcards)

| Frente | Reverso |
|---|---|
| Los 3 pasos de la sesión | Diagnosticar · Conectar · Alinear |
| Las 4 preguntas guía | Proceso · Datos · Decisión · Riesgo |
| Los 6 ámbitos que habilitan las TIC | Datos · Procesos · Clientes · Personas · Estrategia · Decisiones |
| Las 5 áreas de decisión de TI | Sistema empresarial · Datos · Infraestructura · Automatización · Experiencia del cliente |
| Los 6 eslabones del alineamiento | Misión → Visión → Objetivos → Estrategia → TI → Métricas |
| Papel de TI antes / ahora / reto | Automatizar y registrar / Crear capacidades / Alinear con objetivos |
| La pregunta que une todas las decisiones de TI | ¿Qué objetivo empresarial estamos tratando de lograr? |

### 6.4 Conexión con los temas que vienen

Las cuatro preguntas guía y la cadena de alineamiento se reutilizarán para evaluar **ERP, CRM, BPM, minería de procesos, IA y transformación digital**. Conviene memorizarlas ahora: serán la base para justificar cualquier decisión tecnológica en el resto del curso.
