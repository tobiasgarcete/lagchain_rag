# RAG con LangChain (ES)

## Archivos y datos
- PDFs de ejemplo (base de conocimiento):
  - `cibers.pdf` — contenido de ciberseguridad/Anonymous (ejemplo).
  - `geminisdk.pdf` — documentación/guía relacionada con Gemini SDK (ejemplo).
- Persistencia de vectores (Chroma):
  - `vectorstore/` — colección usada por `main.ipynb`.
  - `prueba_chroma/` — colección usada por `gemini.ipynb`.

Puedes reemplazar o añadir tus propios PDFs colocándolos en la raíz del proyecto o indicando su ruta completa.

## Requisitos
- Python 3.10+
- `pip`
- Cuenta y API Key de Google Generative AI (Gemini)
  - Variables de entorno en `.env`: `API_KEY=<tu_api_key_de_Gemini>`
- Ollama instalado para los embeddings locales
  - Modelos recomendados:
    - `nomic-embed-text` (usado en `main.ipynb`)
    - `mxbai-embed-large` (usado en `gemini.ipynb`)
  - Descarga de modelos:
    - `ollama pull nomic-embed-text`
    - `ollama pull mxbai-embed-large`

## Instalación
1) Crear y activar entorno virtual (opcional):
   - Windows:
     - `python -m venv env`
     - `env\Scripts\activate`
   - macOS/Linux:
     - `python3 -m venv env`
     - `source env/bin/activate`
2) Instalar dependencias:
   - `pip install -r requirements.txt`
3) Configurar `.env` en la raíz:
   - `API_KEY=<tu_api_key_de_Gemini>`
4) (Opcional) Descargar modelos de Ollama:
   - `ollama pull nomic-embed-text`
   - `ollama pull mxbai-embed-large`

## Uso
- `main.ipynb`:
  - Carga PDF: `text = upload_pdf("cibers.pdf")` (o el PDF que quieras).
  - Splitter: `CharacterTextSplitter` con `chunk_size=7000`, `chunk_overlap=200`.
  - Embeddings: `OllamaEmbeddings(model="nomic-embed-text")`.
  - Vector store: Chroma persistiendo en `./vectorstore` (colección `langchain`).
  - Recuperación: `similarity_search` y respuesta con `ChatGoogleGenerativeAI` usando prompt en español.

- `gemini.ipynb`:
  - Carga PDF: `text = upload_pdf("geminisdk.pdf")` (o el PDF que quieras).
  - Splitter: `RecursiveCharacterTextSplitter` con `chunk_size=1000`, `chunk_overlap=30`.
  - Embeddings: `OllamaEmbeddings(model="mxbai-embed-large")`.
  - Vector store: Chroma persistiendo en `./prueba_chroma`.
  - Flujo de recuperación y respuesta con Gemini similar al anterior.

Consejo: Si cambias de PDF, vuelve a construir el vector store para reflejar el nuevo contenido.

## Cambiar los PDFs
- Coloca los nuevos `.pdf` en la raíz o usa ruta absoluta.
- Ejemplo: `text = upload_pdf("mi_documento.pdf")`
- Ajusta `chunk_size` y `chunk_overlap` según tamaño y complejidad del documento.

## Resetear la base vectorial
- Para reindexar desde cero, borra la carpeta de persistencia correspondiente:
  - `vectorstore/` para `main.ipynb`
  - `prueba_chroma/` para `gemini.ipynb`

## Notas
- No compartas la clave del `.env`.
- Asegúrate de que el servicio de Ollama esté en ejecución antes de vectorizar.
- Puedes cambiar el `model` de embeddings o el `collection_name` según tus necesidades.

