# Banco LLM | Laboratorio 4

El copiloto ayuda a Marketing a seleccionar campañas ficticias, redactar tres propuestas de correo y preparar el prompt visual de la opción elegida. El laboratorio evalúa sus herramientas, la recuperación documental, la memoria y la compactación.

## Preparación en Windows

Descomprime el ZIP y abre en VS Code la carpeta que contiene el notebook. Con Python 3.12, Azure CLI y las extensiones Python y Jupyter instaladas, ejecuta en PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
az login
```

El archivo `env` contiene el endpoint y los nombres de los deployments utilizados en el laboratorio. Microsoft Entra ID autentica al usuario. La cuenta debe tener acceso a los deployments de chat y embeddings.

## Iniciar las APIs locales

Desde la carpeta descomprimida, abre dos terminales y deja ambos procesos activos.

| Terminal | Comando PowerShell |
|---|---|
| Perfiles, puerto 8001 | `.\.venv\Scripts\python.exe api_perfiles.py` |
| Campañas, puerto 8002 | `.\.venv\Scripts\python.exe api_campanas.py` |

## Ejecutar el laboratorio

Abre `Banco_LLM_LAB4_GRUPO1.ipynb`, selecciona el kernel de `.venv` y ejecuta todas las celdas en orden. El notebook utiliza `datos/` para las operaciones simuladas, `conocimiento/` para el RAG e `instrucciones_agente.md` para el agente. En la primera ejecución autenticada se construye el índice en `chroma_proyecto/`. Los borradores, entregas sintéticas y evidencias se generan en `resultados/`.

Las tablas de pruebas individuales comparan entradas válidas, inválidas y casos límite. La sección 10 registra los turnos del mismo chat, las llamadas a herramientas y el tamaño del historial antes y después de la compactación. Los resultados que requieren Azure se actualizan al ejecutar el notebook con una identidad autorizada.
