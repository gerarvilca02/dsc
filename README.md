# Banco LLM | Laboratorio 6. Monitoreo del copiloto de Marketing

Grupo 1 · Proyecto integrador

El equipo de Marketing de Banco LLM utiliza el copiloto para seleccionar promociones compatibles con el perfil de un cliente ficticio y redactar correos según las directrices del banco. El agente prepara borradores. El envío queda fuera del flujo.

El laboratorio permitirá seguir una consulta desde la pregunta hasta la respuesta e identificar dónde se origina una discrepancia. Por ejemplo, si el correo ofrece un descuento distinto al del catálogo, se podrá contrastar la ficha que recibió el agente con el texto que redactó.

## Arquitectura

Microsoft Agent Framework coordina las llamadas a gpt-5.6-luna y conserva el historial de la sesión. El agente decide qué herramientas necesita en cada turno.

| Herramienta | Origen | Función |
|---|---|---|
| consultar_perfil | API local de perfiles, puerto 8001 | Consulta permisos y afinidades por client_id. |
| consultar_campanas | API local de campañas, puerto 8002 | Filtra el catálogo por periodo y afinidades. El flujo personalizado comprueba la elegibilidad. |
| buscar_directrices | ChromaDB local | Recupera normas del manual o de la guía visual mediante embeddings de text-embedding-3-small. |

OpenTelemetry enviará las trazas a Application Insights. Cada turno tendrá un span principal `agent.execution` y un Trace ID. Las herramientas invocadas generarán spans propios. La búsqueda `rag.retrieval` estará dentro de `tool.buscar_directrices`. La sesión se mantendrá entre los cuatro turnos.

## Preparación en Windows PowerShell

Utiliza Python 3.11 o 3.12, Azure CLI y las extensiones Python y Jupyter de VS Code. Abre la carpeta descomprimida y ejecuta los comandos desde su raíz.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip check
Copy-Item .env.example .env
az login
```

Si conservas tu .env anterior, agrega solo las tres variables INSIGHTS_ de la plantilla. Revisa que el endpoint y los dos deployments coincidan con los de tu entorno. La identidad de Azure deberá tener acceso a los modelos, a la lectura del recurso y al envío y consulta de telemetría. El notebook obtiene la cadena de conexión en memoria con DefaultAzureCredential. No subas .env al repositorio ni modifiques el recurso compartido.

En macOS o Linux usa `source .venv/bin/activate` y `cp .env.example .env` para activar el entorno y crear el archivo local.

## Ejecución

Mantén abiertas las dos terminales durante las pruebas. Los scripts inician Uvicorn directamente.

Terminal 1 · Perfiles

```powershell
.\.venv\Scripts\python.exe api_perfiles.py
```

Terminal 2 · Campañas

```powershell
.\.venv\Scripts\python.exe api_campanas.py
```

En macOS o Linux sustituye el ejecutable por `.venv/bin/python`.

Abre `Banco_LLM_LAB6_GRUPO1.ipynb`, selecciona el kernel de .venv y ejecuta en orden. Inicializa OpenTelemetry una sola vez por kernel. Para repetir únicamente las cuatro consultas, vuelve a ejecutar desde la sección 6. Para repetir la configuración completa, reinicia el kernel.

## Pruebas y evidencias

1. El agente confirmará el alias del encargo. Revisa la pregunta, respuesta, estado, duración y tokens disponibles.
2. El caso RAG-01 del Lab 5 permitirá contrastar el límite del asunto con MAN-05. Revisa consulta, filtro, fuentes, textos y similitud coseno.
3. El caso TOOL-02 permitirá verificar los parámetros y la respuesta de la API de perfiles.
4. El agente deberá recordar el identificador del turno anterior, consultar de nuevo el perfil, seleccionar una promoción de hoteles y preparar el correo con respaldo documental. Revisa los tres spans de herramientas, el RAG y los mensajes excluidos por la ventana de prueba.

Los controles del notebook revisan trazas y señales textuales. La evaluación semántica con juez del Lab 5 queda fuera de esta medición. La ventana de prueba conserva cuatro grupos para observar compactación. La última celda crea el copiloto con su configuración habitual de 16 grupos.

En Azure Portal abre Application Insights → insightscourse → Investigar → Agents. Filtra por `CopilotoCampanas` y compara los Trace ID con los del notebook. El atributo `course.team` identifica a `GRUPO_01`. Si las trazas tardan en aparecer, revisa el intervalo de tiempo y utiliza la consulta KQL que imprime la sección 7 en Logs del recurso.

Cada ejecución crea una carpeta `evidencias/<ejecución>/` con cuatro archivos JSON que registran la pregunta, la respuesta, los spans observados por el SDK y los controles. Guarda en esa misma carpeta las capturas de Azure con el Trace ID y los atributos visibles.

| Archivo | Vista del portal |
|---|---|
| 01_agente.png | Ejecución principal |
| 02_rag.png | Fragmentos y similitudes |
| 03_tool.png | Entrada y salida de consultar_perfil |
| 04_integrado.png | Jerarquía del flujo completo |

Ejecuta otra vez la celda 7.1 para incrustar las imágenes y guarda el notebook con las salidas. La sección 8 calculará qué componente consume más tiempo en la traza integrada. La comparación separa los tiempos de agente, herramientas y RAG sin duplicar la recuperación.

Usa exclusivamente datos ficticios. El recurso de monitoreo es compartido y recibirá preguntas, respuestas y extractos documentales. Recorta las capturas para mostrar únicamente las trazas del equipo.
