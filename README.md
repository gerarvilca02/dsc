# Banco LLM | Copiloto de campañas para Marketing

Proyecto Integrador · Laboratorio 4 · Grupo 1

## Contexto y propósito

Banco LLM es un banco ficticio que ofrece campañas en categorías como viajes, restaurantes y tecnología. Para preparar un correo promocional, el equipo de marketing necesita responder tres preguntas: ¿qué le interesa al cliente?, ¿qué promoción está vigente y aplica a su perfil?, ¿cómo debe comunicarla según las directrices del banco?

El copiloto reúne esa información y prepara tres propuestas de correo para que una persona de marketing las revise. Por ejemplo, si un cliente tiene afinidad por hoteles, el agente puede identificar una campaña de alojamiento para el mes solicitado, comprobar que el cliente cumple sus condiciones y presentar distintas formas de comunicar el beneficio. La ficha de la campaña determina el descuento, la vigencia y las restricciones. El manual del banco orienta la redacción.

El laboratorio utiliza perfiles, comercios y promociones ficticios. La aprobación final corresponde al equipo de marketing y la entrega se simula en una bandeja local.

## Flujo de trabajo

1. Marketing ingresa el identificador interno del cliente (`client_id`) y la fecha de la campaña.
2. El agente consulta el perfil para verificar los permisos de contacto y personalización. Recupera las tres categorías de mayor afinidad del cliente, con dos subcategorías por cada una.
3. Con esas afinidades, consulta el catálogo del mes. El sistema filtra las promociones según su vigencia, la edad del cliente, su segmento y los productos que posee.
4. El agente recupera las directrices de comunicación del banco y redacta tres alternativas. Cada correo conserva el comercio, el beneficio y las condiciones de la ficha seleccionada.
5. Marketing elige una propuesta y puede editar el asunto, la apertura y el llamado a la acción. A partir de esa versión, el agente consulta la guía visual y redacta un prompt de imagen coherente con la promoción y los atributos del cliente autorizados para ese uso.
6. Marketing guarda la propuesta como borrador o aprueba su entrega. Antes de registrar un envío en la bandeja de prueba, el sistema vuelve a comprobar los permisos del cliente.

## Arquitectura del sistema

El notebook es el punto de entrada para el operador. Allí se configura el agente con Microsoft Agent Framework, se crea la sesión de conversación y se registran tres herramientas mediante `@tool`. El modelo `gpt-5.6-luna`, desplegado en Azure AI Foundry, interpreta la solicitud y utiliza las herramientas disponibles según la información que necesita.

| Herramienta | Implementación | Información que aporta |
|---|---|---|
| `consultar_perfil` | API local de FastAPI en el puerto `8001` | Lee el perfil sintético desde JSON y devuelve los datos comerciales autorizados, incluidos el segmento, los productos y las afinidades. |
| `consultar_campanas` | API local de FastAPI en el puerto `8002` | Busca en los catálogos mensuales por periodo, categoría y subcategoría. Devuelve las fichas comerciales que el sistema evalúa para el cliente. |
| `buscar_directrices` | Recuperación documental con ChromaDB local | Busca normas en el manual de comunicación y en la guía visual. Devuelve fragmentos con su identificador, texto y fuente. |

### Recuperación documental

El notebook divide el manual por normas y la guía visual por secciones. Así, una regla como el límite de caracteres del asunto permanece junto a la explicación de qué caracteres deben contarse. Microsoft Agent Framework genera los embeddings con `text-embedding-3-small` en Foundry y el notebook almacena los vectores, textos y metadatos en ChromaDB.

Durante una consulta, la búsqueda por similitud coseno recupera los fragmentos pertinentes. El filtro `comunicacion` acota la búsqueda a las normas de redacción y el filtro `visual` la dirige a la guía de imágenes. Los identificadores y las fuentes permiten revisar qué documento respalda la respuesta.

### Memoria y ejecución

El agente mantiene la misma sesión durante las pruebas conversacionales. Una ventana deslizante conserva los últimos ocho intercambios, equivalentes a 16 mensajes entre el usuario y el asistente. El notebook registra el tamaño del historial antes y después de la compactación.

Las APIs, los datos sintéticos, ChromaDB y los archivos de resultados se ejecutan o almacenan localmente. Azure AI Foundry se utiliza para las llamadas al modelo de lenguaje y al modelo de embeddings. La autenticación se realiza con Microsoft Entra ID mediante `DefaultAzureCredential`.

## Ejecución en VS Code

Descomprime el proyecto y abre la carpeta que contiene `Banco_LLM_LAB4_GRUPO1.ipynb`. Los siguientes comandos corresponden a Windows PowerShell.

### 1. Crear el entorno e instalar las dependencias

~~~powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
~~~

### 2. Autenticarse en Azure

El archivo `env` contiene el endpoint y los nombres de los deployments. Inicia sesión con una cuenta que tenga acceso a ambos modelos.

~~~powershell
az login
~~~

### 3. Iniciar las dos APIs

Abre dos terminales en la carpeta del proyecto y mantén ambos procesos activos mientras ejecutas el notebook.

| Terminal | Comando |
|---|---|
| 1. Perfiles | `.\.venv\Scripts\python.exe api_perfiles.py` |
| 2. Campañas | `.\.venv\Scripts\python.exe api_campanas.py` |

### 4. Ejecutar el caso de demostración

Abre `Banco_LLM_LAB4_GRUPO1.ipynb`, selecciona `.venv` como kernel y ejecuta las celdas en orden. El caso de demostración utiliza el cliente `CLI-1001` y el 22 de noviembre de 2026.

En la sección 6, `ALTERNATIVA` permite elegir uno de los tres correos. Con `APROBAR_ENVIO = False`, el resultado se guarda en `resultados/borradores/`. Con `APROBAR_ENVIO = True`, la entrega aprobada se registra en `resultados/bandeja/`. En ambos casos se conserva un JSON con el correo elegido y su prompt visual.

## Qué valida el Laboratorio 4

- Herramientas individuales. Cada herramienta bancaria se prueba con una entrada válida, una inválida y un registro inexistente o caso límite. Las tablas muestran la entrada, el resultado esperado, el obtenido y la evaluación.
- Uso de herramientas por el agente. Se prueba cada herramienta por separado y luego el flujo con las tres habilitadas. Las trazas permiten comprobar qué función se ejecutó y qué información devolvió.
- Respuestas documentales. Se evalúan consultas directas, reformuladas, filtradas y sin respuesta disponible. La evaluación considera tanto el contenido de la respuesta como la fuente citada.
- Chat general. La sección 10 utiliza una sola sesión para comprobar consultas documentales, operaciones simuladas, recuerdo de un dato previo, compactación, manejo de registros inexistentes y rechazo de temas fuera del alcance del agente.
