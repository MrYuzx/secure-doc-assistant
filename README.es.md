# Secure Doc Assistant

**Un asistente de IA privado que responde preguntas sobre los documentos de tu empresa, sin filtrarlos.**
[Read in English](README.md)

> 🚧 **Estado: en desarrollo.** Este README describe el diseño objetivo. Las funciones se marcan en la
> [hoja de ruta](docs/ROADMAP.md) a medida que se construyen y prueban.

## El problema

Las pymes tienen su conocimiento enterrado en PDFs: manuales, contratos, políticas y procedimientos.
Los empleados pierden horas buscando, y los chatbots genéricos son riesgosos: se les puede engañar para
que muestren documentos que un usuario no debería ver, o para que obedezcan instrucciones escondidas dentro
de un documento (*prompt injection*).

## La solución

Un asistente documental que funciona **en local** (los datos no salen a terceros) y es **seguro por diseño**:

| Función | Qué significa para el cliente |
| --- | --- |
| Respuestas con citas | Cada respuesta indica el documento y la página de donde sale |
| Agentes para tareas simples | Resumir un contrato, comparar dos versiones, extraer fechas y montos |
| Control de acceso por usuario | Cada usuario solo recupera los documentos que tiene permitidos |
| Defensa contra *prompt injection* | Las instrucciones ocultas en documentos o preguntas se detectan y neutralizan |
| Ocultación de datos sensibles | Los datos personales (cédulas, teléfonos, correos) se enmascaran en las respuestas |
| Registro de auditoría | Cada pregunta, documento recuperado y respuesta queda registrado |

## Arquitectura

```mermaid
flowchart LR
    U[Usuario] --> API[API + control de acceso]
    API --> G1[Filtro de entrada<br/>detección de inyección]
    G1 --> R[Recuperador<br/>filtrado por permisos]
    R --> VS[(Base vectorial)]
    R --> LLM[LLM local]
    LLM --> G2[Filtro de salida<br/>citas + ocultación de datos]
    G2 --> U
    API --> LOG[(Registro de auditoría)]
    DOCS[Documentos PDF] --> ING[Ingesta<br/>lectura, fragmentos, dueño] --> VS
```

## Tecnologías (100 % gratuitas y de código abierto)

| Capa | Herramienta |
| --- | --- |
| Lenguaje | Python 3.11+ |
| LLM local | [Ollama](https://ollama.com) con un modelo abierto de 7–8B (cuantizado, cabe en 8 GB de memoria de video) |
| Embeddings | Modelo multilingüe de Hugging Face (español + inglés) |
| Base vectorial | ChromaDB (local) |
| API | FastAPI |
| Interfaz | Gradio |
| Pruebas | pytest |
| Empaquetado | Docker |

## Seguridad

El modelo de amenazas y las defensas están en [SECURITY.md](SECURITY.md).
Cada afirmación de seguridad se respalda con una **batería de ataques de prueba** (intentos de inyección y de
extracción de datos) cuyos resultados se publican en este repositorio.

## Estructura

```
secure-doc-assistant/
├── src/secure_doc_assistant/   # código de la aplicación
├── tests/                      # pruebas unitarias + batería de ataques
├── data/sample_docs/           # solo documentos públicos de ejemplo (nunca datos de clientes)
├── docs/                       # hoja de ruta y notas de diseño
├── SECURITY.md                 # modelo de amenazas y defensas
└── LICENSE
```

## Cómo empezar

Las instrucciones de instalación se agregan con la primera versión funcional (hito 1 de la [hoja de ruta](docs/ROADMAP.md)).

## Autor

**Juan David Caballero Quevedo** — Ingeniero de IA · IA segura · Desarrollador de videojuegos

## Licencia

[MIT](LICENSE)
