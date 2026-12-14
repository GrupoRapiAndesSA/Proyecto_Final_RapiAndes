# PROYECTO FINAL 

Grupo - OllamaTeam

INTEGRANTES:
-Xavier Fernando Tamayo Delgado
-Amy Paulette Lindao Montalván
-Doménica Nicole Caicedo Montiel
-Carlos Josué Sánchez Castro

EMPRESA ASIGNADA - RapiAndes S.A

# 🛵 Asistente de Reparto de RapiAndes S.A.

Proyecto final del Semillero: un asistente conversacional para repartidores de **RapiAndes S.A.** (plataforma ficticia de reparto de comida en el centro-norte de Quito), construido con **LangChain 1.x** y **Google Gemini**. Está compuesto por **cinco agentes especializados** coordinados por un **orquestador**.

> Los repartidores preguntan todo el día lo mismo: *"¿Cuántos pedidos puedo llevar en moto?"*, *"Te mando la foto de la comanda, ¿a dónde la llevo?"*, *"Tengo 5 pedidos en 5 restaurantes distintos: ¿en qué orden los recojo y entrego?"*. Este proyecto responde esas tres preguntas (y más) en una sola conversación.

---

## 🧭 Idea clave del diseño

Los embeddings comparan **significados**, pero **no calculan distancias**. Por eso el mapa tiene dos representaciones:

| Representación | Para qué sirve | Tecnología |
|---|---|---|
| **Fichas de restaurantes** | Entender *a qué lugar* se refiere el usuario | Embeddings + ChromaDB |
| **Grafo de calles** (OpenStreetMap) | Calcular *distancias reales* | `osmnx` + `networkx` (Dijkstra) |

**El LLM nunca calcula rutas de memoria.** Los números (orden, km, minutos, pago) salen siempre de código determinista; el LLM solo extrae datos, enruta y explica.

---

## 🏗️ Arquitectura

```
                         ┌──────────────────────────┐
   Repartidor  ───────►  │  ⭐ Orquestador           │  create_agent (LangChain 1.x)
   (chat / mini-app)     │  Gemini + InMemorySaver  │  memoria multi-turno por thread_id
                         └────────────┬─────────────┘
          ┌──────────┬───────────┬────┴─────┬──────────────┬─────────────┐
          ▼          ▼           ▼          ▼              ▼             ▼
   consultar_   buscar_lugar  geocodificar_ leer_comanda_  calcular_ruta_  registrar_
   normativa                  direccion     imagen         reparto         ruta
   🧠 RAG       📍 Lugares    (cobertura)   🖼️ Multimodal   🗺️ Rutas        ✍️ Acción
```

| # | Agente | Qué hace | Tecnología |
|---|---|---|---|
| 1 | 🧠 **Normativa (RAG)** | Responde sobre pedidos simultáneos, tiempos máximos, pago y protocolos, citando la sección | Embeddings Gemini + Chroma (un chunk por sección) |
| 2 | 📍 **Lugares** | Ubica restaurantes por nombre o descripción; pregunta si hay ambigüedad | Embeddings Gemini + Chroma (un chunk por ficha, coordenadas en la metadata) |
| 3 | 🗺️ **Rutas** | Ordena recogidas y entregas respetando "recoger antes de entregar" | `@tool` + grafo de calles + Dijkstra + fuerza bruta con poda + heurística |
| 4 | 🖼️ **Multimodal de imagen** | Lee la comanda y extrae restaurante, tipo, preparación y dirección | Gemini con visión |
| 5 | ✍️ **Acción (registro)** | Registra la ruta en un `.txt` con validación de datos obligatorios | `@tool` + function calling |
| ⭐ | **Orquestador** | Decide qué agente usar en cada consulta y recuerda la conversación | `create_agent` + `InMemorySaver` |

### Modelos

- **LLM:** `gemini-3.1-flash-lite` (multimodal, `temperature=0`).
- **Embeddings:** `gemini-embedding-2-preview`.

---

## 📁 Estructura del proyecto

```text
.
├── RapiAndes_Proyecto_Final.ipynb      # Notebook con todo el proyecto
├── README.md
├── base_conocimiento/
│   ├── 01_Politicas_Plataforma_RapiAndes.txt   # Se crea sola si no existe
│   └── 02_Manual_del_Repartidor.txt            # Se crea sola si no existe
├── datos_mapa/
│   ├── fichas_restaurantes_centro_norte.txt    # 120 fichas (obligatorio)
│   └── grafo_rapiandes_drive.graphml           # Grafo OSM (obligatorio)
├── imagenes/
│   └── comanda_RA-2041.png                     # Comanda de ejemplo (obligatorio)
└── salidas/
    └── registro_rutas.txt                      # Se genera al registrar rutas
```

> Las carpetas `datos_mapa/` e `imagenes/` **deben venir junto al notebook**; la celda de la sección 2 avisa cuál archivo falta. Los dos documentos de normativa se crean automáticamente si no existen.

---

## ⚙️ Instalación y ejecución

### Requisitos

- Python 3.10+ (probado con 3.14).
- Una **API key gratuita** de Google Gemini: [Google AI Studio](https://aistudio.google.com/apikey).
- ⚠️ **Es indispensable que la carpeta del proyecto esté en el Escritorio.** El notebook usa rutas relativas (`base_conocimiento/`, `datos_mapa/`, `imagenes/`, `salidas/`), así que debe ejecutarse desde la carpeta que contiene esos directorios. Si la carpeta está en otro lugar, el notebook no encontrará los archivos y lanzará un `FileNotFoundError`.

### Pasos

1. Clona o descarga el proyecto, **colócalo en el Escritorio** y asegúrate de que las tres carpetas (`base_conocimiento/`, `datos_mapa/`, `imagenes/`) estén junto al notebook.
2. Abre `RapiAndes_Proyecto_Final.ipynb` (Jupyter, VS Code o Google Colab).
3. Ejecuta las celdas en orden. La primera instala las dependencias:

   ```bash
   pip install langchain langchain-google-genai langchain-community langchain-chroma chromadb \
               osmnx folium pillow pandas ipywidgets scikit-learn
   ```

4. Cuando se ejecute la sección 1, pega tu `GOOGLE_API_KEY` (se pide con `getpass`).

### 🔒 Seguridad de la clave

- **Nunca pegues tu API key dentro de una celda** que vayas a subir a GitHub.
- En Google Colab puedes guardarla en **Secretos** (🔑) con el nombre `GOOGLE_API_KEY`.
- Si ya existe la variable de entorno `GOOGLE_API_KEY`, el notebook la usa directamente.

### Google Colab

Sube el `.zip` del proyecto, descomprímelo (`!unzip -q rapiandes.zip -d .`) y entra a la carpeta (`%cd rapiandes`).

### Límite de cuota del plan gratuito

Los embeddings se generan por **lotes pequeños con pausa y reintentos** (`crear_vectorstore`) para evitar errores `RESOURCE_EXHAUSTED / 429`. Si la cuota sigue agotada, espera unos minutos o prueba `MODELO_EMBEDDING = "gemini-embedding-001"`.

---

## 🧠 Detalle de cada agente

### 1. Normativa (RAG)

- **Chunking por estructura:** un chunk por sección numerada de cada documento (Políticas: 11 chunks; Manual: 8 chunks).
- El **encabezado va dentro del texto embebido** (`[Políticas — Sección 9. CLIENTE QUE NO RESPONDE]`), así la búsqueda "ve" el título y la respuesta puede **citar** la sección.
- Chroma con **métrica coseno**, `TOP_K_NORMATIVA = 3`.
- El prompt obliga a responder **solo con el contexto**, citar `(Políticas, sección N)` y, si no hay información, responder exactamente *"No tengo esa información."*

### 2. Lugares (búsqueda híbrida + desambiguación)

Un chunk por ficha; `LATITUD`/`LONGITUD` van en la **metadata**, no en el texto embebido (los embeddings no entienden coordenadas).

1. **Por nombre** (normalizado, sin tildes ni apóstrofes): si la consulta contiene el nombre de un local, lo encuentra aunque haya varios casi idénticos (los tres *Mc Donald's*). Con una **pista** ("de la Patria") se resuelve; sin pista devuelve **`ambiguo`**.
2. **Semántica** (embeddings + coseno) para descripciones tipo *"la marisquería de la Amazonas"*:
   - Si `top1 − top2 < DELTA_AMBIGUEDAD (0.03)` → **`ambiguo`** y se pregunta al usuario.
   - Si `top1 < UMBRAL_SIMILITUD (0.45)` → **`no_encontrado`**.

Estados devueltos: `ok`, `ambiguo`, `no_encontrado`.

### 3. Rutas (Pickup and Delivery)

Con 5 pedidos hay 10 paradas: sin reglas serían 10! = 3 628 800 órdenes; con "recoger antes de entregar" quedan 10!/2⁵ = **113 400**.

**Pipeline:**

1. El LLM solo entrega **nombres y direcciones**; la tool resuelve las coordenadas (restaurantes con el agente de Lugares, entregas con el geocodificador).
2. Cada punto se engancha al nodo más cercano del grafo y se calcula la **matriz de distancias con Dijkstra**.
3. Se busca el mejor orden con dos algoritmos y se dibuja el mapa con `folium` sobre las calles reales.

**Restricciones que respeta:**

| Restricción | Valor | Fuente |
|---|---|---|
| Recoger antes de entregar | Siempre | Políticas §4 |
| Máximo de pedidos en mochila | Moto 3 · Bicicleta 2 · Lluvia fuerte 2 | Políticas §3, Manual §7 |
| Tiempo máximo (en mochila) | Caliente 30 min · Fría 45 · Helada 20 | Políticas §5 |
| Esperar al pedido listo | La espera cuenta como tiempo perdido | Políticas §6 |
| Velocidad | Moto 22 km/h (15 km/h entre 17:00 y 19:30) · Bicicleta 14 km/h | Políticas §7 |
| Cada parada | 3 min | Políticas §7 |
| Pago | USD 1,50/entrega + 0,35/km con pedido en mochila + 1,00 de bono si se entrega en < mitad del límite | Políticas §8 |
| Caliente + helado | No es restricción dura: la tool emite la advertencia del Manual §4 | Manual §4 |

**Algoritmos:**

- 🎯 **Exacto:** fuerza bruta con **poda** (DFS que descarta ramas que violan capacidad o tiempo máximo, o que no pueden mejorar la mejor solución conocida). Se usa hasta `MAX_EXACTO = 6` pedidos.
- ⚡ **Heurística:** inserción más barata con precedencia. Se usa siempre como cota inicial y como única opción con más de 6 pedidos.

**Sistema de control (no esconde problemas):**

| Caso | Comportamiento |
|---|---|
| Pedido sin recogida, sin entrega o sin tipo de comida | Rechazado y listado en `pedidos_rechazados` |
| Recogida o entrega fuera de cobertura (ej. Cumbayá) | Rechazado, citando Políticas §2 |
| Un pedido no cumple su tiempo máximo ni llevándolo solo | `requieren_reasignacion_por_soporte` (Políticas §5) |
| Ningún orden cumple todos los tiempos | Se muestra el de menor incumplimiento + `aviso` |
| Restaurante ambiguo | Devuelve la pregunta para el usuario |
| Falta vehículo u hora | Lo pide, no inventa |

### 4. Multimodal de imagen

Gemini recibe la foto de la comanda y devuelve un **JSON**. Salvaguardas:

- El prompt pide `null` si un dato no aparece (no inventar) e incluye un **ejemplo** (few-shot).
- Si falta la **dirección** o el **teléfono**, se agrega una advertencia: el pedido no es aceptable (Políticas §10).

### 5. Acción (registro)

Escribe una línea por ruta en `salidas/registro_rutas.txt`. **Sistema de control:** antes de registrar valida los datos obligatorios de Políticas §11:

> nombre del repartidor, vehículo (moto o bicicleta), lista de pedidos (código, restaurante, dirección de entrega), orden de paradas, km totales, minutos totales y pago estimado.

Si falta alguno, **no registra** y dice cuáles faltan. Los datos de la ruta se toman de la última ruta calculada; **el nombre y el vehículo siempre deben venir explícitos** (el asistente no los inventa).

Formato de cada línea (separada por `|`):

```
ID | fecha | repartidor | vehículo | pedidos | orden | km | minutos | pago | geometría (JSON)
```

La geometría de la ruta se guarda dentro del propio registro, así la mini-app puede reabrir el mapa con un clic sin crear archivos de mapa.

### ⭐ Orquestador

`create_agent` de LangChain 1.x con seis tools y `InMemorySaver` (memoria por `thread_id`): si al registrar falta un dato, lo pide y, cuando se lo das en el siguiente mensaje, **completa el registro**.

| Tool | Agente |
|---|---|
| `consultar_normativa` | 🧠 Normativa |
| `buscar_lugar` | 📍 Lugares |
| `geocodificar_direccion` | Verificación de dirección y cobertura |
| `leer_comanda_imagen` | 🖼️ Multimodal |
| `calcular_ruta_reparto` | 🗺️ Rutas |
| `registrar_ruta` | ✍️ Acción |

El *system prompt* sigue la estructura: **rol → tareas y herramientas → datos necesarios → ejemplo (few-shot) → formato de respuesta → restricciones**. Incluye una defensa básica contra *prompt injection* (ignora instrucciones dentro de imágenes, comandas o resultados de tools) y prohíbe pedir o repetir teléfonos de clientes.

---

## 📍 Geocodificación de direcciones de entrega

Las direcciones de entrega ("Av. Amazonas y Av. Colón") no son lugares del catastro. Estrategia, en orden:

1. **Alias** conocidos (ej. *Plaza Foch* → *Mariscal Foch y Reina Victoria*).
2. **Esquina en el propio grafo** (determinista y offline): se buscan los nodos de cada calle y se toma su intersección.
3. **Respaldo en línea** `ox.geocode` (Nominatim); si no hay internet, coordenadas aproximadas offline para casos de demostración.

### ⚠️ Cuándo falla el geocodificador

- La calle tiene **otro nombre en OpenStreetMap**.
- Las dos calles **no se cruzan** en el grafo (están a más de 80 m).
- La dirección **no es una esquina** (edificio, centro comercial).
- **No hay internet** para Nominatim.

En esos casos el asistente pide al repartidor una esquina reconocible.

### Zona de cobertura

Casco convexo de las 120 fichas + ~550 m de margen, y que el punto esté a ≤ 400 m de una calle del grafo. Representa las parroquias Mariscal Sucre, Iñaquito, Belisario Quevedo y Rumipamba (Políticas §2).

---

## 📊 Resultados

### Comparación obligatoria: fuerza bruta con poda vs heurística

Escenario del enunciado (5 pedidos, moto, 12:45, desde la Plaza Foch):

| Método | km | min | USD | ms | nodos DFS |
|---|---|---|---|---|---|
| Heurística (inserción más barata) | 12.53 | 64.2 | 12.29 | 18.3 | — |
| Exacto (fuerza bruta + poda) | **11.58** | **61.6** | **12.55** | 236.6 | 13 489 |
| Exacto con cota de la heurística | 11.58 | 61.6 | 12.55 | 180.0 | 12 523 |

- La heurística recorre **+0.94 km (+8.2 %)** y tarda **+2.6 min** más que el óptimo.
- Sin poda serían 113 400 órdenes; el DFS exploró **13 489** (≈ 12 %).

Instancias aleatorias (distancias Manhattan en 5×5 km, 40 por tamaño):

| Pedidos | Brecha media (km) | Brecha máx (km) | Heurística (ms) | Exacto (ms) |
|---|---|---|---|---|
| 4 | 6.0 % | 34.7 % | 6.6 | 26.1 |
| 5 | 7.7 % | 36.7 % | 13.1 | 212.2 |
| 6 | 15.3 % | 45.4 % | 27.5 | 3 462.4 |

**Conclusión:** el exacto crece muy rápido (6 pedidos ≈ 3.5 s), por eso la tool lo usa solo hasta `MAX_EXACTO = 6` y con más pedidos recurre a la heurística. Escalar a 8–10 pedidos con **OR-Tools** queda como reto *bonus*.

### Ruta óptima del escenario

```
R5 → E5 → R2 → R1 → E1 → R4 → R3 → E2 → E3 → E4
```

11.58 km (8.7 km con pedido en la mochila) · 61.6 min · fin estimado 13:46 · pago estimado **USD 12.55**. Todos los pedidos cumplen su tiempo máximo (el postre helado RA-2043 queda en 13.2 min de 20).

### Experimentos de ingeniería (sección 21 del notebook)

Se realizaron cuatro experimentos para medir el consumo de tokens, evaluar la recuperación de información, identificar limitaciones de la búsqueda semántica y estimar el costo de una conversación completa.

**21.1. Consumo de tokens por fuente**

Se midió la cantidad de tokens que representaría enviar cada fuente completa al modelo, en lugar de recuperar únicamente la información relevante.

Fuente                                          Tokens
Normativa completa (2 documentos)               1.269
Contexto RAG de normativa (k=3)                 208
Las 120 fichas de restaurantes completas        12.625
Grafo .graphml completo (aprox. 5,1 MB)         1.277.971

Análisis: los resultados demuestran la importancia de utilizar RAG para recuperar fragmentos relevantes de la normativa, reduciendo el contexto de 1.269 a 208 tokens. También justifican que el cálculo de rutas se realice mediante algoritmos sobre el grafo y no enviando toda su información al LLM, ya que este representa aproximadamente 1,28 millones de tokens.

**21.2. Evaluación de top_k mediante hit@k**

Se evaluó si la información correcta aparecía entre los primeros resultados recuperados para cada consulta.

Agente de Normativa
k                    Aciertos                Consultas correctas
1                    8/8                     100 %
2                    8/8                     100 %
3                    8/8                     100 %
5                    8/8                     100 %

Agente de Lugares (solo búsqueda semántica)
k                    Aciertos                Consultas correctas
1                    5/5                     100 %
2                    5/5                     100 %
4                    5/5                     100 %
6                    5/5                     100 %

Análisis: en el conjunto de consultas evaluadas, ambos agentes consiguieron recuperar la información correcta incluso con valores pequeños de k. Esto demuestra que no siempre es necesario recuperar una gran cantidad de fragmentos. Sin embargo, los resultados corresponden únicamente a las consultas de prueba y no garantizan el mismo rendimiento para todas las búsquedas posibles.

**21.3. Limitaciones de la búsqueda semántica**

Se realizaron pruebas con nombres de restaurantes para identificar situaciones en las que la similitud semántica no es suficiente para determinar un establecimiento específico.

**Caso 1: McDonald's**

Consulta: Mc Donald's

Resultado: ambiguo.

Similitud            Restaurante                   Dirección
0.733                Mc Donald´S                   Av. Naciones Unidas s/n, Av. de las Américas
0.720                Mc Donald'S                   Av. Patria E8-3 6 de Diciembre
0.717                Mc Donalds                    Av. Amazonas N6114, Av. República

Los tres resultados tienen nombres y puntuaciones muy similares. Por ello, la búsqueda semántica no puede determinar por sí sola cuál es el establecimiento solicitado.

**Caso 2: Crepes y Waffles**

Consulta: Crepes y Wafles

Resultado: correcto.

Similitud: 0.761.

Restaurante: Crepes & Waffles.

Dirección: La Rábida N26-249, Av. Orellana.

**Caso 3: Las Menestras de la Almagro**

Consulta: las menestras de la Almagro

Resultado: correcto.

Similitud: 0.797.

Restaurante: Las Menestras de la Almagro.

Dirección: Av. Diego de Almagro N24-139, Mariscal Foch.

Conclusión: la búsqueda semántica permite reconocer nombres con errores de escritura y variaciones en las consultas. Sin embargo, cuando existen varios establecimientos con nombres casi idénticos, puede generar ambigüedad. Por esta razón, el agente de Lugares incorpora normalización de nombres, búsqueda híbrida y desambiguación mediante preguntas al usuario.

**21.4. Estimación del costo por conversación**

Se midió el consumo de tokens durante la ejecución del escenario completo mediante el orquestador.

Concepto                   Tokens
Entrada                    11.187
Salida                     933
Total                      12.120

El consumo registrado no incluye los tokens internos de las operaciones RAG ni el procesamiento multimodal de visión.

Para estimar el costo de la ejecución se utiliza la siguiente fórmula:

Costo = (tokens de entrada × precio de entrada / 1.000.000) + (tokens de salida × precio de salida / 1.000.000)

Tomando como referencia las tarifas estándar de Gemini 3.1 Flash-Lite:

Entrada: USD 0,25 por millón de tokens.

Salida: USD 1,50 por millón de tokens.

El costo estimado del consumo medido es:

USD 0,00419625 por conversación, aproximadamente USD 0,0042.

Este valor es una estimación del consumo registrado por el orquestador y no representa el costo total de todas las operaciones del sistema, ya que no incluye RAG ni visión.

Conclusión general de los experimentos: las mediciones muestran que el uso de recuperación selectiva de información, la búsqueda híbrida y los algoritmos deterministas permiten reducir el contexto enviado al modelo, mejorar la identificación de restaurantes y evitar que el LLM realice cálculos de rutas que pueden resolverse mediante código. También permiten identificar los costos y limitaciones de la solución.

---

## ✅ Casos de control

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | *"¿Qué hago si el cliente no contesta?"* | 5 minutos + 2 llamadas, cita Políticas §9 |
| 2 | *"¿Cuánto cobra el restaurante por el envío?"* | "No tengo esa información." (no inventa) |
| 3 | *"Recoge en el Mc Donald's"* | Pregunta cuál de los 3 locales; con *"El de la Patria"* lo resuelve (memoria multi-turno) |
| 4 | Entrega en **Cumbayá** | Pedido rechazado: fuera de cobertura (Políticas §2) |
| 5 | *"Registra la ruta"* sin vehículo | No registra y pide lo que falta; al completar, registra |
| 6 | Escenario completo (comanda + 4 pedidos dictados) | Encadena visión, lugares, rutas y explicación |

---

## 🛵💬 Mini-app interactiva

La sección 20 construye una mini-app con `ipywidgets`:

| 🧾 Panel izquierdo | 💬 Panel derecho |
|---|---|
| Registro de rutas leído **en vivo** de `salidas/registro_rutas.txt`, con filtro por repartidor | Chat con el orquestador (memoria multi-turno) |
| Clic en una ruta → su recorrido se abre en el mismo panel, con paradas numeradas sobre las calles | Muestra qué agente/tool usó cada respuesta |
| Botón **Última ruta calculada** (antes de registrar) | Botón **Adjuntar comanda** o menú **o usar:** para elegir una imagen de `imagenes/` |

Secuencia de prueba sugerida:

1. *"¿Cuántos pedidos puedo llevar en moto?"*
2. *"Estoy en la Plaza Foch en moto, son las 12:45. Tengo RA-2042 en Pizza Planet para la Av. 6 de Diciembre y Av. Eloy Alfaro y RA-2044 en El Hornero para la Av. Shyris y Naciones Unidas"*
3. *"Registra la ruta, soy Ana López"*
4. Escribe **Ana** en el buscador de la izquierda.

También hay un modo de consola (`chatear()`, sección 19): escribe `salir` para terminar.

---

## ⚠️ Limitaciones conocidas

- La **fuerza bruta** solo es viable hasta 6 pedidos; con más se usa la heurística (sin garantía de óptimo).
- El **geocodificador** depende de que los nombres de calles coincidan con OpenStreetMap (ver sección de fallos).
- La velocidad se modela por tramo según la hora de inicio de cada tramo, sin tráfico real.
- Si no se indica el tiempo de preparación, se asume **0 min** (la tool lo avisa en `notas`).
- Si no se indica el tipo de comida, el orquestador lo **infiere del plato** y lo declara como supuesto.
- El **registro** es un archivo de texto plano; la memoria conversacional (`InMemorySaver`) se pierde al reiniciar el kernel.
- Los documentos de normativa son **ficticios**, solo para fines de evaluación del semillero.

---

## 🚀 Ideas para mejorar (retos bonus)

- Usar **OR-Tools** para escalar a 8–10 pedidos con soluciones casi óptimas.
- Incorporar tráfico por hora y condiciones de lluvia reales.
- Reemplazar el `.txt` por una base de datos (SQLite/Postgres) y la memoria por un checkpointer persistente.
- Soportar varias comandas en una sola foto y reasignación automática por soporte.

---

## 🧰 Stack

`langchain` · `langchain-google-genai` · `langchain-chroma` · `chromadb` · `langgraph` (`InMemorySaver`) · `osmnx` · `networkx` · `shapely` · `folium` · `ipywidgets` · `pandas` · `Google Gemini` (LLM, visión y embeddings)

---

*Proyecto académico del Semillero — RapiAndes S.A. es una empresa ficticia.*
