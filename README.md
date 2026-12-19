# FLP_RAG_GEMINI

Servidor de un asistente que responde preguntas y recomienda materiales del curso Fundamentos de Compilación e Interpretación de Lenguajes de Programación (FLP).

| | |
|---|---|
| Trabajo de grado | Sistema de recomendación de materiales didácticos para el curso de Fundamentos de Compilación e Interpretación de Lenguajes de Programación |
| Autor | Juan Camilo Henao Gallego |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2026 |
| Repositorios del trabajo | [C24-FLP_RAG_GEMINI](https://github.com/cardel-trabajos-de-grado/C24-FLP_RAG_GEMINI) (servidor, corpus y recomendador), [C24-FRONT-CHAT-FLP](https://github.com/cardel-trabajos-de-grado/C24-FRONT-CHAT-FLP) (interfaz web) |
| Repositorio original | [JuanCa-16/FLP_RAG_GEMINI](https://github.com/JuanCa-16/FLP_RAG_GEMINI) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C24-flp-chat-web/ |

## De qué trata

El curso cubre temas abstractos, como gramáticas formales, especificación recursiva de datos, interpretación y sistemas de tipos, y hay poco material didáctico especializado. El objetivo del trabajo fue desarrollar un sistema de recomendación de materiales para ese curso. El resultado es un prototipo que reúne los materiales del curso, contesta preguntas a partir de ellos y le sugiere a cada estudiante qué revisar. Los temas más difíciles se identificaron con el plan de estudios y con encuestas a estudiantes y docentes.

## Cómo funciona

### Preguntas y respuestas

El sistema usa generación aumentada por recuperación (RAG). El corpus tiene 1118 fragmentos, cada uno con un vector de 768 dimensiones calculado con `gemini-embedding-001`. Al llegar una pregunta:

1. Si hay historial, el modelo la reescribe para que se entienda sola.
2. Se calcula su vector y se buscan los dos fragmentos más parecidos dentro de la fuente elegida.
3. `gemini-2.5-flash` redacta la respuesta con esos fragmentos. El modelo de respaldo es `gemini-3-flash-preview`.

| Fuente | Documentos | Fragmentos |
|---|---|---|
| Videos | 80 | 445 |
| Apuntes en Git | 49 | 329 |
| Presentaciones PDF | 12 | 251 |
| Ejemplos de código | 18 | 93 |

### Recomendación personalizada

Cada usuario tiene un **vector de perfil** que resume sus intereses y se compara con los vectores de los materiales. El perfil combina cuatro componentes y se normaliza:

| Componente | De dónde sale | Peso |
|---|---|---|
| Historial implícito | Materiales consultados; los recientes pesan más | 0,4 |
| Intención reciente | Vectores de las últimas preguntas | 0,3 |
| Calificación positiva | Materiales de respuestas calificadas con 4 o 5 | 0,3 |
| Calificación negativa | Materiales de respuestas calificadas con 1 o 2 | −0,2 |

### Rutas de la API

| Ruta | Qué hace | Pide sesión |
|---|---|---|
| `POST /rag/responder/{fuente}` | Responde una pregunta suelta | No |
| `POST /rag/chat/{fuente}` | Responde dentro de un chat y guarda el historial | Sí |
| `/recomendar` | Perfil del usuario y materiales sugeridos | Sí |
| `/chat`, `/mensaje` | Chats, mensajes y calificaciones | Sí |
| `/material`, `/documentos`, `/biblioteca` | Materiales, documentos y biblioteca del usuario | Sí |
| `/auth` | Registro e inicio de sesión | No |
| `GET /health` | Estado del servicio | No |

`{fuente}` puede ser `todo`, `pdf`, `video`, `codigo` o `git`.

## Tecnologías

Python 3.11, FastAPI, SQLAlchemy, PostgreSQL con pgvector, pandas y NumPy, la API de Gemini y tokens JWT. Hay un `Dockerfile` y otro para Cloud Run.

## Estructura del repositorio

```
app.py          API y preguntas con RAG
main.py         cálculo de los vectores del corpus
response.py     ensayo de consulta al corpus por consola
data/           textos de los materiales, originales y procesados
scripts/        limpieza de materiales, armado del corpus y carga a la base
src/
  core/         seguridad y tokens
  database/     conexión a la base de datos
  embeddings/   corpus y vectores de tres corridas; la API usa GEMINI_3_FLASH
  models/       tablas
  routers/      rutas
  schemas/      validación de datos
  services/     recomendador
```

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

1. Crear una base PostgreSQL con la extensión pgvector y las tablas de `src/models/`. El repositorio no trae migraciones, y la conexión exige SSL.
2. Definir en un archivo `.env` las variables `GEMINI_API_KEY`, `DATABASE_URL`, `TOKEN_KEY` y `ALGORITHM`. `ACCESS_TOKEN_EXPIRE_MINUTES` es opcional.
3. Instalar y arrancar:

   ```bash
   pip install -r requirements.txt
   python -m scripts.database.cargar_materiales_bd
   uvicorn app:app --port 10000
   ```

La documentación interactiva queda en `/docs`.

## Resultados

Según el documento del trabajo, versión de junio de 2026 (capítulo 5), los estudiantes usaron la aplicación y contestaron una encuesta; la muestra fue de 22 sobre una población de 38.

| Aspecto | Resultado |
|---|---|
| Usabilidad e interfaz | 86,4 % calificó con 5 y 13,6 % con 4 |
| Calidad de las respuestas | 68,2 % con 5, 22,7 % con 4 y 9,1 % con 3 |
| Utilidad de las recomendaciones | 63,6 % con 5, 27,3 % con 4 y 9,1 % con 3 |
| Tener la información en un solo lugar | 100 % lo considera útil |
| Usaría la aplicación en el futuro | 59,1 % sí, 36,4 % tal vez |

## Limitaciones

El documento señala que los estudiantes pidieron referencias más exactas, como la página del PDF, más material y mayor capacidad para atender peticiones simultáneas. La evaluación mide percepción. El repositorio no incluye pruebas automatizadas.

## Licencia

El repositorio no declara licencia.
