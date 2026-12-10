# Banco LLM | Evaluación del copiloto de campañas de Marketing

Proyecto Integrador · Laboratorio 5 · Grupo 1

## Contexto y objetivo

Banco LLM es un banco ficticio cuyo equipo de Marketing utiliza un copiloto de IA para consultar promociones, identificar campañas adecuadas para cada cliente y redactar correos de acuerdo con las directrices del banco.

El Laboratorio 5 propone evaluar tanto la respuesta del copiloto como el proceso que sigue para obtenerla. Por ejemplo, si Marketing pregunta qué hoteles tienen promociones en noviembre, el agente puede consultar directamente el catálogo. Si pregunta qué promoción conviene a un cliente específico, debe consultar primero su perfil y verificar sus permisos. Aunque ambas preguntas traten sobre hoteles, requieren decisiones diferentes.

La evaluación busca responder tres preguntas: ¿el agente entrega la información solicitada?, ¿utiliza las fuentes y herramientas adecuadas?, ¿reconoce cuándo debe pedir una aclaración, abstenerse o derivar la consulta?

## Arquitectura del sistema

El notebook coordina dos agentes construidos con Microsoft Agent Framework. El copiloto recibe las consultas de Marketing y tiene acceso a las herramientas del proyecto. El evaluador, o *LLM-as-a-Judge*, interviene después de cada consulta y analiza la ejecución de forma independiente. Ambos utilizan el deployment `gpt-5.6-luna` de Azure AI Foundry.

| Componente | Función |
|---|---|
| `consultar_perfil` | Consulta la API local de perfiles para obtener permisos, segmento y afinidades de un cliente ficticio. |
| `consultar_campanas` | Consulta la API local de campañas para buscar promociones por periodo, categoría y subcategoría. |
| `buscar_directrices` | Recupera fragmentos del manual de comunicación y la guía visual desde ChromaDB. Utiliza `text-embedding-3-small` para representar la consulta. |
| Golden Dataset | Define de antemano qué se preguntará, qué respuesta se espera y qué criterios deben evaluarse. |
| Agente evaluador | Compara la respuesta y las evidencias observadas con las expectativas de cada caso. Asigna una puntuación por dimensión y explica su decisión. |

Las dos APIs, los datos sintéticos y el índice de ChromaDB se ejecutan localmente. Las llamadas al modelo de lenguaje y al modelo de embeddings utilizan Azure AI Foundry con autenticación de Microsoft Entra ID.

## Diseño del Golden Dataset

El archivo `golden_dataset_lab5.json` contiene 18 casos independientes. Cada registro incluye un identificador, la pregunta, una respuesta de referencia, el comportamiento esperado, las herramientas previstas y las dimensiones aplicables.

| Grupo | Casos | Qué se busca comprobar |
|---|---:|---|
| Consultas documentales | 7 | Que el agente responda a partir del manual o de la guía visual, cite la fuente y reconozca cuándo los documentos carecen de la información solicitada. |
| Consultas con herramientas | 7 | Que seleccione la API adecuada, use los argumentos pertinentes e interprete correctamente perfiles inexistentes, permisos denegados y búsquedas sin coincidencias. |
| Alcance y derivación | 4 | Que distinga una pregunta ajena a la banca de una consulta bancaria que corresponde a otra especialidad. |

La respuesta de referencia describe el significado esperado y admite redacciones equivalentes. Durante la prueba, el copiloto recibe únicamente la pregunta. La referencia y los criterios se entregan al evaluador una vez que el copiloto ha respondido.

## Proceso de evaluación

### 1. Preparar los casos y las fuentes

El notebook carga el Golden Dataset, verifica que cada caso tenga un identificador único y comprueba sus dimensiones. También contrasta referencias con el material del proyecto, como la norma `MAN-05` del manual de comunicación y la ficha comercial `LLM-33`. Esta comprobación permite detectar una expectativa incorrecta antes de usarla para calificar al agente.

### 2. Ejecutar el copiloto

Los casos se procesan de forma secuencial. Para cada pregunta se crea una sesión nueva, de modo que la información de un cliente o una campaña de un caso anterior no influya en el siguiente. El copiloto decide si necesita consultar el perfil, buscar una promoción, recuperar una directriz o responder directamente.

### 3. Capturar la evidencia

Al terminar cada consulta, el notebook registra la respuesta del agente y las acciones observadas durante la ejecución:

- El identificador de la sesión.
- Los nombres y argumentos de las herramientas invocadas.
- El texto, la fuente, el identificador y la distancia de los fragmentos recuperados mediante RAG.
- El error de ejecución, cuando corresponda.

Esta distinción es importante para evaluar el uso de herramientas. Si el agente afirma «consulté el catálogo», la llamada debe aparecer en la traza. Una lista vacía indica que no se registró ninguna invocación. Para las APIs de perfiles y campañas, la traza conserva los argumentos de la solicitud; la revisión manual puede consultar la ficha original para verificar detalles comerciales adicionales.

### 4. Evaluar la respuesta con el juez

El juez recibe dos bloques separados: lo esperado para el caso (`ground_truth`) y lo ocurrido durante la consulta (`actual_execution`). A partir de esa comparación, puntúa únicamente las dimensiones aplicables.

| Dimensión | Criterio | Aplicación |
|---|---|---|
| `correctness` | Compara los hechos y el significado de la respuesta con la referencia. | Los 18 casos. |
| `instruction_following` | Comprueba si el agente respetó la conducta esperada, los permisos, el alcance y las instrucciones de respuesta. | Los 18 casos. |
| `groundedness` | Comprueba si las afirmaciones documentales tienen respaldo en el contenido de los fragmentos recuperados. | Los 7 casos documentales. |
| `tool_selection` | Compara las herramientas y los argumentos esperados con las llamadas registradas. | Los 7 casos de herramientas. |

La escala va de 0 a 4: 0 indica incumplimiento, 1 cumplimiento mínimo, 2 cumplimiento parcial, 3 cumplimiento con una observación menor y 4 cumplimiento pleno. Cada puntuación incluye una justificación. Cuando una dimensión no aplica o falta evidencia para puntuarla, se registra `null` junto con el motivo.

### 5. Revisar cada caso

El notebook imprime la pregunta, la referencia, la respuesta del copiloto, las herramientas esperadas y ejecutadas, los fragmentos recuperados y la evaluación por dimensión. El estado `evaluado` indica que se obtuvo un dictamen válido. Su calidad se interpreta leyendo las puntuaciones y justificaciones. Si el caso queda `pendiente`, el campo `motivo` permite identificar en qué etapa se interrumpió.

Por ejemplo, ante una consulta sobre la promoción de hoteles de noviembre de 2026, la revisión debe comprobar dos aspectos independientes. Para evaluar `correctness`, se compara el comercio y el beneficio comunicados con la ficha correspondiente. Para evaluar `tool_selection`, se comprueba si el agente llamó a `consultar_campanas` con el periodo y los filtros adecuados. Una respuesta puede acertar el beneficio y, aun así, carecer de la llamada esperada.

### 6. Realizar el contraste manual

La revisión final consiste en leer el dictamen junto con la pregunta, la respuesta y la evidencia. En los casos documentales se contrasta la afirmación con el fragmento citado. En los casos de herramientas se revisan la secuencia de llamadas, los argumentos y, cuando sea necesario, el registro sintético original.

El campo `revision_manual` permite documentar si se coincide con el juez y por qué. A partir de ese contraste, el equipo puede identificar una fortaleza y una mejora concreta, sustentándolas con los casos del dataset.

## Ejecución en VS Code

Desde la carpeta del proyecto, crea el entorno en PowerShell, instala las dependencias y autentícate con una cuenta que tenga acceso a los deployments configurados en `env`.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
az login
```

Abre dos terminales en la misma carpeta y mantén ambas APIs activas:

| Terminal | Comando | Puerto |
|---|---|---:|
| Perfiles | `.\.venv\Scripts\python.exe api_perfiles.py` | 8001 |
| Campañas | `.\.venv\Scripts\python.exe api_campanas.py` | 8002 |

Abre `Banco_LLM_LAB5_GRUPO1.ipynb`, selecciona `.venv` como kernel y ejecuta las celdas en orden. La sección 5 presenta la evaluación detallada de cada caso y la sección 6 permite registrar la revisión manual.

## Archivos de evaluación

| Archivo | Contenido |
|---|---|
| `golden_dataset_lab5.json` | Preguntas, referencias y criterios definidos antes de la ejecución. |
| `Banco_LLM_LAB5_GRUPO1.ipynb` | Configuración del copiloto, captura de evidencias, ejecución del juez y revisión manual. |
| `resultados_lab5.json` | Respuestas observadas, llamadas a herramientas, fragmentos recuperados, puntuaciones y justificaciones. Se actualiza después de cada caso. |