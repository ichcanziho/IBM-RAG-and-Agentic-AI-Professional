# Módulo 2
> **C1** · C1 Develop Generative AI Applications: Get Started

En este módulo, explorarás LangChain y sus características avanzas para construir aplicaciones de GenAI. Aprenderás sobre cada componente central de LangChain, cómo incorporarlos para crear flujos de trabajo complejos e introducir GenAI en tus aplicaciones.

Objetivos de Aprendizaje
Implementar conceptos centrales de LangChain, incluyendo modelos, prompts, agentes y herramientas
Personalizar componentes para optimizar interacciones con LLMs
Integrar LLMs con fuentes de datos externas utilizando el enfoque basado en módulos de LangChain para pruebas dinámicas y cambios mínimos de código
Experimentar con diferentes prompts y modelos de fundación para adaptar y refinar el desempeño de LLMs

**Objetivos de aprendizaje:**
- Implementar conceptos centrales de LangChain, incluyendo modelos, prompts, agentes y herramientas
- Personalizar componentes para optimizar las interacciones con LLMs
- Integrar LLMs con fuentes de datos externas utilizando el enfoque basado en módulos de LangChain para pruebas dinámicas y cambios de código mínimos
- Experimentar con diferentes prompts y modelos base para adaptar y refinar el desempeño de LLM

---

## Sección 1 · LangChain Core components and advance features

## [R] Recap Introduction to LangChain

**Puntos clave:**
- LangChain es un framework de código abierto diseñado para simplificar la creación y despliegue de aplicaciones de IA basadas en lenguaje
- Su diseño modular permite reutilizar componentes como bloques de construcción, fomentando innovación y flexibilidad
- Implementa procesamiento de "cadena de pensamiento" que divide tareas complejas en pasos manejables para mejorar la precisión
- Se integra fácilmente con bases de datos vectoriales para búsqueda semántica e recuperación de información eficiente
- Es extensible y adaptable a requisitos específicos de proyectos y tecnologías emergentes

**Resumen:**

LangChain es un framework de código abierto que revoluciona la forma en que los desarrolladores crean y despliegan aplicaciones de IA basadas en modelos de lenguaje grandes (LLMs). Su arquitectura modular permite a los usuarios ensamblar diferentes componentes de forma flexible, reduciendo significativamente el tiempo de desarrollo y fomentando la reutilización de código. El marco implementa un procesamiento de "cadena de pensamiento" que desglosa consultas complejas en pasos manejables, mejorando la comprensión del contexto y la precisión de las respuestas.

La integración con bases de datos vectoriales es una característica fundamental que posibilita búsquedas semánticas eficientes y recuperación inteligente de información de grandes volúmenes de datos. Esto abre posibilidades sin precedentes para gestión de conocimiento y descubrimiento de información relevante. Además, la extensibilidad de LangChain garantiza que las aplicaciones construidas sobre él puedan evolucionar junto con las tecnologías emergentes y las necesidades cambiantes del negocio.

**Aplicaciones prácticas** incluyen resumen automático de contenido, extracción de datos de textos no estructurados, sistemas sofisticados de preguntas y respuestas, y generación automatizada de contenido escrito. Estas capacidades democratizan el acceso a tecnologías avanzadas de IA, permitiendo que más usuarios y desarrolladores aprovechen el poder de los LLMs en sus proyectos.

**Términos importantes:**

| Término | Definición |
|---------|------------|
| **LangChain** | Framework de código abierto para crear y desplegar aplicaciones de IA basadas en lenguaje |
| **LLM (Large Language Model)** | Modelo de lenguaje grande entrenado en vastos volúmenes de datos textuales |
| **Modularidad** | Diseño que permite ensamblar componentes independientes como bloques de construcción |
| **Chain of Thought** | Procesamiento que divide tareas complejas en pasos lógicos y secuenciales |
| **Vector Database** | Base de datos que almacena y recupera datos basados en similitud semántica |
| **Búsqueda Semántica** | Búsqueda que entiende el significado y contexto, no solo coincidencias de palabras clave |
| **Extensibilidad** | Capacidad de agregar nuevas funcionalidades e integrarse con sistemas externos |

---


## [V] LangChain core concepts

![S1-L2-01-00m26s-introducción_a_langchain.jpg](frames%2FS1-L2-01-00m26s-introducción_a_langchain.jpg)

**Explicación:**
LangChain es una interfaz open-source diseñada para simplificar el proceso de desarrollo de aplicaciones utilizando Modelos de Lenguaje Grande (LLMs). Su propósito fundamental es facilitar una forma estructurada de integrar modelos de lenguaje en diversos casos de uso, incluyendo Procesamiento de Lenguaje Natural (NLP) y recuperación de datos.

La plataforma actúa como un puente entre los LLMs y las aplicaciones prácticas, permitiendo a los desarrolladores construir soluciones complejas de forma más eficiente y accesible. LangChain utiliza proveedores como IBM, OpenAI, Google y Meta como modelos de lenguaje primarios.

**¿Contiene código?** No

---

![S1-L2-02-00m38s-componentes_de_langchain.jpg](frames%2FS1-L2-02-00m38s-componentes_de_langchain.jpg)

**Explicación:**
LangChain está compuesto por varios componentes clave que trabajan conjuntamente para crear aplicaciones sofisticadas basadas en LLMs. Los seis componentes principales son: Documents (para gestionar datos de entrada), Agents (para ejecutar acciones automáticas), Chat Model (para conversaciones dinámicas), Chains (para encadenar operaciones), Language Model (para procesamiento de lenguaje), y Chat Message (para gestionar mensajes en diálogos).

Estos componentes forman una arquitectura integrada donde cada elemento juega un papel específico. Los Documents proporcionan la información de entrada, los Chains orquestan flujos de trabajo, los Agents toman decisiones autónomas, mientras que los Modelos (Language Model y Chat Model) procesan la información, y los Chat Messages estructuran la comunicación en conversaciones.

**¿Contiene código?** No

---

![S1-L2-03-04m06s-tipos_de_plantillas_de_promp.jpg](frames%2FS1-L2-03-04m06s-tipos_de_plantillas_de_promp.jpg)

**Explicación:**
Las plantillas de prompts en LangChain traducen las preguntas o mensajes del usuario en instrucciones claras que los modelos de lenguaje utilizan para generar respuestas apropiadas y coherentes. Existen varios tipos especializados de plantillas según el caso de uso específico.

Las plantillas principales incluyen StringPromptTemplate para formateo de cadenas simples, ChatPromptTemplate para listas de mensajes, MessagesPlaceholder para control completo sobre la representación de mensajes, y MessagePromptTemplate con sus subtipos (AIMessagePromptTemplate, SystemMessagePromptTemplate, HumanMessagePromptTemplate, ChatMessagePromptTemplate) que permiten asignación flexible de roles. Además, FewShotPromptTemplate proporciona ejemplos específicos para guiar mejor al LLM en la generación de salidas deseadas.

**¿Contiene código?** No

---

![S1-L2-04-04m16s-ejemplo_de_chatprompttemplat.jpg](frames%2FS1-L2-04-04m16s-ejemplo_de_chatprompttemplat.jpg)

**Explicación:**
ChatPromptTemplate es una plantilla especializada que permite estructurar mensajes con roles específicos (sistema, usuario, etc.) y parámetros dinámicos. Este enfoque es ideal para conversaciones donde necesitas configurar instrucciones de sistema y luego gestionar interacciones con el usuario de forma flexible.

El método `from_messages()` permite definir una secuencia de mensajes con roles y contenido que puede incluir placeholders (como `{topic}`) para personalización dinámica. Cuando invocas la plantilla con `invoke()`, los parámetros se rellenan automáticamente, generando prompts personalizados que mantienen la estructura conversacional intacta.

**¿Contiene código?** Sí

```python
prompt = ChatPromptTemplate.from_messages([
  ("system", "You are a helpful assistant"),
  ("user", "Tell me a joke about {topic}")
])

input_ = [{"topic": "cats"}]

prompt.invoke(input_)
```

---

![S1-L2-05-04m48s-example_selector_en_prompt_t.jpg](frames%2FS1-L2-05-04m48s-example_selector_en_prompt_t.jpg)

**Explicación:**
Los selectores de ejemplos en plantillas de prompts son componentes avanzados que automatizan el proceso de elegir los ejemplos más relevantes de una biblioteca de ejemplos para incluirlos en el prompt. Esta capacidad es crucial para optimizar FewShotPromptTemplate, donde los ejemplos guían al LLM hacia la generación de salidas deseadas.

LangChain ofrece múltiples estrategias de selección para diferentes necesidades: Semantic Similarity para encontrar ejemplos conceptualmente similares, Max Marginal Relevance para balancear relevancia con diversidad, Efficient Prompts para optimizar el uso de tokens, y N-Gram Overlap para detectar similitud textual basada en patrones de palabras. Estos selectores hacen que las plantillas few-shot sean adaptativas y eficientes.

**¿Contiene código?** No

---


## [V] LangChain chains and agents for building applications

![S1-L3-01-00m18s-objetivos_de_aprendizaje.jpg](frames%2FS1-L3-01-00m18s-objetivos_de_aprendizaje.jpg)

**Explicación:**
Esta sección establece los objetivos principales del módulo de aprendizaje. Se presentan dos conceptos clave que serán abordados: las cadenas de LangChain para la generación de respuestas y el almacenamiento de memoria en LangChain. Estos objetivos son fundamentales para entender cómo construir aplicaciones robustas utilizando LangChain que puedan mantener contexto y ejecutar procesos secuenciales complejos.

**¿Contiene código?** No

---

![S1-L3-02-00m42s-introducción_a_langchain.jpg](frames%2FS1-L3-02-00m42s-introducción_a_langchain.jpg)

**Explicación:**
LangChain es una plataforma integral diseñada para desarrolladores que desean construir aplicaciones con capacidades de procesamiento de lenguaje natural. La plataforma está equipada con APIs que permiten infundir en las aplicaciones funcionalidades avanzadas de lenguaje. LangChain utiliza herramientas específicas como documentos, cadenas y agentes para facilitar la creación de aplicaciones sofisticadas que puedan interactuar de manera natural con los usuarios.

**¿Contiene código?** No

---

![S1-L3-03-03m44s-relación_entre_memoria_y_cad.jpg](frames%2FS1-L3-03-03m44s-relación_entre_memoria_y_cad.jpg)

**Explicación:**
La memoria y las cadenas en LangChain tienen una relación simbiótica e interdependiente. El almacenamiento de memoria es crucial para leer y escribir datos históricos que permitan mantener el contexto de las interacciones. Las cadenas, por su parte, dependen de entradas específicas como la información del usuario y los datos almacenados en memoria. Esta relación bidireccional garantiza que los sistemas puedan mantener continuidad y preservar el contexto a través de múltiples interacciones.

**¿Contiene código?** No

---

![S1-L3-04-03m48s-flujo_de_lectura_en_memoria.jpg](frames%2FS1-L3-04-03m48s-flujo_de_lectura_en_memoria.jpg)

**Explicación:**
El flujo de lectura en memoria es un proceso fundamental donde las cadenas acceden a datos históricos antes de ejecutar su lógica principal. Cuando un usuario presenta una pregunta (representada como un objeto JSON con la clave "question"), la cadena realiza una operación de lectura (READ) desde el almacenamiento de memoria. Este paso es esencial para enriquecer la entrada del usuario con contexto previo, permitiendo que la cadena tome decisiones más informadas y proporcione respuestas más precisas y coherentes.

**¿Contiene código?** No

---

![S1-L3-05-04m34s-concepto_de_agentes.jpg](frames%2FS1-L3-05-04m34s-concepto_de_agentes.jpg)

**Explicación:**
Los agentes en LangChain representan sistemas dinámicos donde un modelo de lenguaje determina y secuencia acciones predefinidas de manera autónoma. A diferencia de las cadenas simples, los agentes pueden integrar herramientas externas como motores de búsqueda, bases de datos y sitios web para cumplir con las solicitudes de los usuarios. Los agentes utilizan el razonamiento del modelo de lenguaje para decidir qué acciones ejecutar y en qué orden, generando respuestas más complejas e inteligentes que van más allá de procesamiento secuencial simple. Esto permite crear aplicaciones que pueden adaptarse dinámicamente a diferentes tipos de solicitudes y resolver problemas que requieren acceso a información externa y toma de decisiones sofisticada.

**¿Contiene código?** No

---


## [V] LangChain LCEL chaining method

![frame_file](frames%2FS1-L4-01-00m04s-langchain_lcel_chaining_meth.jpg)

**Explicación:**
LangChain LCEL (LangChain Expression Language) es un patrón moderno para construir aplicaciones con LangChain que utiliza el operador pipe para conectar componentes de forma elegante y legible. Este enfoque representa una evolución significativa respecto al tradicional método LLM chain, ofreciendo mejor composabilidad, visualización clara del flujo de datos y mayor flexibilidad al construir cadenas complejas. El objetivo principal es permitir a los desarrolladores crear flujos de trabajo eficientes y reutilizables para aplicaciones de inteligencia artificial.

---

![frame_file](frames%2FS1-L4-02-00m30s-qué_es_lcel.jpg)

**Explicación:**
LCEL es el acrónimo de LangChain Expression Language, un patrón diseñado específicamente para construir aplicaciones LangChain que garantiza un flujo de datos limpio y legible desde la entrada hasta la salida. Este lenguaje de expresión proporciona una interfaz unificada para conectar diferentes componentes como modelos de lenguaje (LLM), recuperadores de información (retrievers) y herramientas. La principal ventaja de LCEL es que simplifica la composición de componentes complejos manteniendo el código legible y mantenible, lo que lo hace ideal para tanto aplicaciones simples como orquestaciones más sofisticadas.

**¿Contiene código?** No

---

![frame_file](frames%2FS1-L4-03-00m58s-crear_un_patrón_lcel.jpg)

**Explicación:**
Para crear un patrón LCEL típico, es necesario seguir cuatro pasos fundamentales. Primero, definir una plantilla con variables encerradas entre llaves. Segundo, crear una instancia de plantilla de prompt (PromptTemplate). Tercero, construir una cadena utilizando el operador pipe para conectar componentes de manera secuencial. Cuarto, invocar la cadena con los valores de entrada correspondientes. En LangChain, los "runnables" actúan como interfaz y bloques de construcción que conectan diferentes componentes en un pipeline. Existen dos primitivas principales: RunnableSequence, que encadena componentes secuencialmente pasando la salida de uno como entrada del siguiente, y RunnableParallel, que ejecuta múltiples componentes concurrentemente con la misma entrada. LCEL proporciona atajos sintácticos elegantes que hacen el código más intuitivo; por ejemplo, el operador pipe puede reemplazar RunnableSequence, haciendo la estructura más legible.

**¿Contiene código?** No

---

![frame_file](frames%2FS1-L4-04-04m02s-recap_de_contenidos.jpg)

**Explicación:**
En esta sección de recapitulación, se resumen los conceptos clave aprendidos sobre LCEL. El patrón LCEL estructura flujos de trabajo utilizando el operador pipe para lograr un flujo de datos claro y eficiente. Los prompts se definen mediante plantillas con variables entre llaves, permitiendo la reutilización flexible. Los componentes pueden vincularse usando RunnableSequence para ejecución secuencial, mientras que RunnableParallel permite que múltiples componentes se ejecuten concurrentemente con la misma entrada. LCEL proporciona una sintaxis más concisa reemplazando RunnableSequence con el operador pipe. Además, la coerción de tipos en LCEL convierte automáticamente funciones y diccionarios en componentes compatibles sin intervención manual. Es importante recordar que LCEL es más apropiado para tareas de orquestación simples; para flujos de trabajo más complejos, se recomienda utilizar LangGraph mientras se aprovecha LCEL dentro de nodos individuales. Las fortalezas clave incluyen ejecución paralela, soporte asincrónico, streaming simplificado y trazado automático.

**¿Contiene código?** No

---


## Sección 2 · Module Summary and Evaluation

## Summary and highlights introduction to lang chain in genAI applications

**Puntos clave:**
- LangChain es una interfaz de código abierto que simplifica el desarrollo de aplicaciones con LLMs
- Los componentes principales incluyen modelos de lenguaje, modelos de chat, plantillas de prompts y parseadores de salida
- Las cadenas (chains) ejecutan secuencias de llamadas donde la salida de un paso es entrada para el siguiente
- El almacenamiento de memoria es fundamental para gestionar datos históricos en conversaciones
- Los agentes son sistemas dinámicos que determinan dinámicamente la secuencia de acciones a ejecutar
- Los agentes se integran con herramientas externas como motores de búsqueda, bases de datos y sitios web

**Resumen:**

LangChain es una plataforma de código abierto que proporciona una interfaz unificada para simplificar significativamente el desarrollo de aplicaciones basadas en Modelos de Lenguaje Grande (LLMs). La plataforma abstrae la complejidad de trabajar directamente con LLMs, permitiendo a los desarrolladores construir aplicaciones sofisticadas de manera más eficiente mediante componentes reutilizables y bien definidos.

El framework está estructurado en torno a componentes centrales como modelos de lenguaje, modelos de chat que replican interacciones humanas, plantillas de prompts que traducen consultas en instrucciones claras, y parseadores de salida que formatean las respuestas. Las cadenas (chains) permiten orquestar múltiples llamadas en secuencia, donde cada paso alimenta al siguiente, creando flujos de trabajo coherentes y controlados.

Para aplicaciones más avanzadas, LangChain introduce agentes: sistemas dinámicos donde el LLM determina autónomamente la secuencia de acciones necesarias. Los agentes se integran con herramientas externas como motores de búsqueda y bases de datos, permitiendo que las aplicaciones realicen tareas complejas y adaptativas más allá de la generación de texto simple.

**Términos importantes:**

| Término | Definición |
|---------|------------|
| LangChain | Interfaz de código abierto que simplifica el desarrollo de aplicaciones con modelos de lenguaje |
| LLM | Modelo de Lenguaje Grande (Large Language Model) que genera texto basado en entrada textual |
| Chat Models | Modelos entrenados para comprender y responder preguntas de forma conversacional |
| Prompt Template | Plantilla que traduce preguntas del usuario en instrucciones claras para el LLM |
| Chains | Secuencias de llamadas donde la salida de un paso se convierte en entrada del siguiente |
| Memory Storage | Sistema de almacenamiento para lectura y escritura de datos históricos de conversaciones |
| Agents | Sistemas dinámicos donde el LLM determina autónomamente la secuencia de acciones |
| Output Parser | Componente que transforma la salida del LLM en formatos adecuados para la aplicación |
| Tools | Recursos externos integrados (búsqueda, bases de datos, APIs) que los agentes pueden utilizar |

---


## [R] Cheat Sheet Introduction to langchain in genAi applications

**Puntos clave:**
- WatsonxLLM permite integrar modelos de IBM watsonx.ai con LangChain para aplicaciones de IA generativa
- Los tipos de mensajes (SystemMessage, HumanMessage, AIMessage) controlan el contexto y flujo de conversación
- PromptTemplate y ChatPromptTemplate formatean instrucciones con variables reutilizables
- Los parseadores (JsonOutputParser, CommaSeparatedListOutputParser) estructuran las respuestas del LLM
- Los cargadores de documentos (PyPDFLoader, WebBaseLoader) extraen contenido de múltiples fuentes
- Los divisores de texto (CharacterTextSplitter, RecursiveCharacterTextSplitter) fragmentan documentos para procesamiento
- WatsonxEmbeddings genera representaciones vectoriales para búsqueda semántica
- Chroma y Retrievers almacenan y recuperan documentos basados en similitud
- Las cadenas (LLMChain, SequentialChain, RunnablePassthrough) orquestan flujos de procesamiento multi-paso
- Los agentes con Tools y create_react_agent permiten razonamiento automático y selección de herramientas

**Resumen:**

LangChain es un framework que simplifica la construcción de aplicaciones con modelos de lenguaje generativos. Este cheat sheet documenta los componentes principales para trabajar con la plataforma IBM watsonx.ai, desde la integración de modelos LLM hasta la orquestación de flujos complejos. Los componentes se organizan en categorías: modelos y mensajes, plantillas de indicaciones, parseadores de salida, carga y procesamiento de documentos, embeddings y búsqueda vectorial, cadenas y orquestación de procesos, y agentes inteligentes con herramientas.

La arquitectura de LangChain permite construir sistemas que procesan documentos, recuperan contexto relevante, generan respuestas mediante LLMs y mantienen memoria de conversaciones. Los agentes automatizados pueden razonar sobre problemas, seleccionar herramientas apropiadas y ejecutar acciones de forma iterativa, creando sistemas de IA verdaderamente inteligentes y adaptables para casos de uso empresariales complejos.

**Términos importantes:**

| Término | Definición |
|---------|------------|
| WatsonxLLM | Envoltorio compatible con LangChain para modelos de IBM watsonx.ai |
| Embedding | Representación vectorial de texto que permite búsqueda semántica |
| Vector Store | Base de datos que almacena embeddings para recuperación eficiente de documentos |
| Retriever | Interfaz que devuelve documentos relevantes basándose en una consulta sin estructura |
| Chain | Secuencia de componentes que procesan datos en orden (prompt → LLM → parser) |
| Agent | Sistema autónomo que razona, planifica y selecciona herramientas para resolver tareas |
| Tool | Función o interfaz que un agente puede utilizar para interactuar con sistemas externos |
| LCEL | Language Chain Expression Language - sintaxis declarativa para definir cadenas usando el operador pipe |
| ReAct | Framework de Reasoning + Acting que permite a los agentes pensar y actuar iterativamente |
| Context Window | Límite de tokens que puede procesar un modelo en una sola solicitud |

---

