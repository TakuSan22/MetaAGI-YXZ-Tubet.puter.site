# AGENZA — Multi-agente A-Z de búsqueda determinista

Orquestador profesional de agentes etiquetados de la **A a la Z** para búsqueda de archivos, matrices propias por palabra clave, direcciones estilo GPS, prompts recursivos sin IA, aprendizaje persistente y sprites optimizados en RAM.

**Estado:** tests verdes (`85/85`). Sin dependencias externas. Solo Python ≥ 3.10.

Capas opcionales (activables por bandera):
- **Núcleo de procesos (`agenza/kernel.py`)**: lectura de imágenes (metadata, dimensiones, entropía, preview de texto), mapeo de texto (tokens, oraciones, n-gramas, keywords, sentimiento, idioma) y mapeo de frases (conceptos y frecuencias). Todo en CPU/RAM.
- **Optimizador de prompts (`agenza/prompt_optimizer.py`)**: compresión, deduplicación, eliminación de relleno y presupuesto de tokens con reporte de ahorro (`prompt-optimize`).
- **Internet para auto-mejora (`agenza/internet.py`)**: búsqueda en DuckDuckGo lite + Wikipedia (con fallo tolerante y throttling) y sugerencias de complementos/PyPI (`internet-search`, `internet-improve`).
- **LLM real con selección dinámica de modelos** (`--llm`): mock, Ollama, OpenAI-compatible.
- **Coordinación entre agentes** (`--coord`): bus de mensajes, delegación, pizarrón compartido.
- **Memoria persistente con recuperación contextual** (`--memory`): TF-IDF + recencia + peso de agente.
- **MCP y Skills seguras**: servidor MCP stdio, ejecución en sandbox con timeout.
- **Evaluación automática de aprendizaje** (`--evaluate`): antes/después, métrica `learns`.

```
A   búsqueda
B   verificación + aprendizaje
C–Z campo neuronal, sprites, colores y optimización RAM
```

## Qué resuelve

| Capacidad | Agente | Cómo funciona |
|---|---|---|
| Núcleo de palabras clave | A | Catálogo determinista con **estado** y **prioridad** por término. |
| Matriz propia por palabra clave | A / E | Pesos por nombre, ruta, contenido, extensión, recencia y ambigüedad; suma 1.0. |
| Búsqueda sin IA | A / W | Lectura de texto, puntuación algorítmica, dedupe y umbrales. Sin modelos ni red. |
| Dirección GPS por hallazgo | A / F | Cada archivo+línea tiene `agente/keyword/Pxx/Bxx/Lxxxx/ffffff`. |
| Recursión de prompts | A / D | Capas de instrucción compuestas algorítmicamente; remezcla elimina duplicados y relleno. |
| Interfaz de búsqueda | A / M / N | CLI (`python -m agenza ...`) y servidor web local (`python -m agenza web`). |
| Verificación y aprendizaje | B / L | Recomprueba determinismo, GPS, orden y duplicados; guarda entendimiento y flujo en `state/learning.json`. |
| Reducción de residuo | B / R / X | Métrica de duplicados, tokens de relleno y palabras clave sin uso; ajustes conservadores de pesos. |
| Campo neuronal + sprites | C–Z / S | Mapa mental, sprites pixel art JSON/PNG, paletas mejoradas y cuantización en RAM. |
| GPU | O | Cálculo en CPU/RAM; la GPU solo se usa para visualizar en el navegador. |
| Núcleo de procesos | Kernel | Imágenes (metadata/dimensiones/entropía/preview), texto (tokens/oraciones/n-gramas/keywords/sentimiento/idioma) y frases (conceptos/frecuencias). |
| Optimización de prompts | D / Kernel | Compresión, dedupe, relleno y presupuesto de tokens con reporte de ahorro. |
| Internet / auto-mejora | K / B | Búsqueda web (DuckDuckGo lite + Wikipedia) y sugerencias de complementos con degradación tolerante. |

## Instalación y ejecución

```bash
# Opcional: instalar como paquete local
pip install -e .

# Búsqueda por línea de comandos
python -m agenza search "matriz prompt" --root . --limit 10

# Pipeline completo: A busca, B verifica/aprende, C-Z generan mapa y sprites
python -m agenza demo "busqueda matriz prompt aprendizaje" --limit 20

# Auditoría estática del código
python -m agenza audit

# Interfaz web local
python -m agenza web --port 8765
# Abre http://127.0.0.1:8765

# Listar los 26 agentes
python -m agencia agency
```

Si usas el paquete instalado:

```bash
agenza search "prompt" --root . --limit 10
agenza web --port 8765
```

## Ejemplo de salida (búsqueda)

```
QUERY  matriz
ROOT   .
FILES  27 · 465 ms · líneas duplicadas=0

 SCORE   PRIO STATE          KEYWORD           GPS                                                     LOCATION
-----------------------------------------------------------------------------------------------------------------
 48.43%  P3   activo         matriz            A/matriz/P03/B45/L0032/911998   agenza/static/index.html:32
        <input id="query" name="query" type="search" placeholder="ej. matriz...">
```

Cada `GPS` es una dirección determinista: `A/matriz/P03/B45/L0032/911998` = agente A, palabra clave matriz, prioridad 03, cubo 45 del path, línea 32, huella `911998`.

## Arquitectura

```mermaid
flowchart TD
    Consulta[Consulta de búsqueda] --> A[A / Núcleo de búsqueda]
    A --> Catalogo[Catálogo palabras clave: estado + prioridad]
    A --> Matriz[Matriz propia por palabra clave]
    A --> Prompt[Prompt recursivo + remezcla]
    A --> GPS[Direcciones GPS por archivo+línea]
    A --> Resultados[Resultados ordenados y dedupados]
    Resultados --> B[B / Verificación y aprendizaje]
    B --> Estado[state/learning.json: entendimiento, flujo, métricas]
    B --> Ajustes[Ajustes conservadores de pesos]
    A --> CZ[C–Z / Campo neuronal]
    CZ --> Mapa[Mapa mental SVG + HTML]
    CZ --> Sprites[Sprites pixel art JSON/PNG en RAM]
    CZ --> UI[Interfaz web: canvas + sprites]
```

## Estructura del proyecto

```
agenza/             # paquete principal sin dependencias
  cli.py            # punto de entrada de consola
  agents.py         # agencia A-Z y orquestación
  keywords.py       # núcleo de palabras clave (estado/prioridad)
  matrix.py         # matriz propia por palabra clave
  gps.py            # direcciones GPS
  search.py         # motor determinista
  prompt.py         # recursión y remezcla de prompts
  learning.py       # agente B: verificación, aprendizaje y residuo
  sprite.py         # sprites, paletas y visualización
  web.py            # servidor web local sin dependencias
  static/           # interfaz premium (HTML/CSS/JS)
tests/              # 31 pruebas unitarias deterministas
state/              # estado de aprendizaje, sprites y mapas (generado)
skills/agenza-multi-agent/  # especificación de la habilidad multi-agente
docs/               # arquitectura detallada
pyproject.toml      # paquete y punto de entrada
README.md           # este archivo
LICENSE             # MIT
```

## Persistencia y aprendizaje (agente B)

- `state/learning.json`: experiencias, entendimiento por palabra clave, flujo de ejecuciones, métricas de verificación y reducciones de residuo.
- Escritura atómica; JSON estable; no expone secretos.
- Los ajustes de pesos se aplican solo en memoria del proceso actual y persisten en `weight_overrides` sin modificar las palabras clave originales.

## Política de GPU y memoria

- Todo el cómputo de búsqueda, matriz, prompts, aprendizaje y generación de sprites ejecuta en **CPU/RAM**.
- La GPU solo se usa como destino de presentación: `<canvas>` y SVG en la interfaz web. No se lanza ningún cálculo en GPU.

## Kernel de procesos y prompts

```bash
# Leer una imagen (metadata, dimensiones, entropía y preview de texto)
python -m agenza kernel-image ruta/imagen.png --json

# Mapear texto: tokens, oraciones, n-gramas, keywords, sentimiento e idioma
python -m agenza kernel-text "El prompt agil usa menos tokens y es estructurado"

# Optimizar un prompt y medir ahorro de tokens
python -m agenza prompt-optimize "prompt largo y redundante..." --max-tokens 30

# Buscar complementos/documentación en internet (DuckDuckGo + Wikipedia)
python -m agenza internet-search "python fastai library" --limit 3
python -m agenza internet-improve
```

La capa de internet degrada con gracia (vuelve a Wikipedia y a sugerencias generales si DuckDuckGo está rate-limited). La optimización de prompts es determinista: no usa IA para comprimir.

## Pruebas

```bash
python -m unittest discover -s tests -v
```

Cobertura actual: `85` tests, incluyendo `test_kernel.py`, `test_prompt_optimizer.py` y `test_internet.py`.

## Publicar en GitHub

```bash
git init
git add .
git commit -m "feat: AGENZA multi-agente A-Z determinista"
git remote add origin https://github.com/TU_USUARIO/agenza.git
git branch -M main
git push -u origin main
```

No se commitea `state/` ni `__pycache__/` (están en `.gitignore`).

## Licencia

MIT. Véase `LICENSE`.