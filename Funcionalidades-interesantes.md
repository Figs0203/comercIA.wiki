Voy a ubicar las funciones clave y sus líneas de inicio para citar exactamente dónde empieza cada implementación en la wiki. Luego te entrego el texto en Markdown listo para pegar.

[3 tools called]

### Funcionalidades interesantes

- **Ingesta desde X (Twitter)**
  - **Descripción**: Obtiene tweets del usuario configurado, maneja rate limiting y devuelve publicaciones normalizadas para clasificación.
  - **Archivo**: `social_ingestion/management/commands/fetch_social.py`
  - **Línea de inicio**: 137
```137:181:social_ingestion/management/commands/fetch_social.py
def _fetch_x_for_account(self, account: SocialAccount) -> list[dict[str, Any]]:
    bearer_token = getattr(settings, "X_BEARER_TOKEN", "").strip()
    if not bearer_token or bearer_token == "TU_TOKEN_DE_ACCESO_AQUI":
        self.stdout.write(self.style.WARNING("X_BEARER_TOKEN no configurado."))
        return []
    # ...
```

- **Ingesta desde Telegram**
  - **Descripción**: Llama a Telegram Bot API (`getUpdates`), filtra por chat, procesa solo mensajes de texto y normaliza a `posts`.
  - **Archivo**: `social_ingestion/management/commands/fetch_social.py`
  - **Línea de inicio**: 196
```196:205:social_ingestion/management/commands/fetch_social.py
def _fetch_telegram(self, source: SocialSource) -> list[dict[str, Any]]:
    """Obtiene mensajes de un canal/grupo de Telegram usando Bot API"""
    bot_token = os.getenv("TELEGRAM_BOT_TOKEN")
    chat_id = source.handle
    # ...
```

- **Chat de búsqueda inteligente (Gemini)**
  - **Descripción**: Recibe la consulta en lenguaje natural, llama a Gemini para extraer palabras clave y filtra productos por nombre, descripción, categoría y tipo de comida.
  - **Archivo**: `products/views.py`
  - **Línea de inicio**: 287
```287:295:products/views.py
@require_POST
def chat_search(request):
    """
    Process a natural language query using Gemini API and return search results
    """
    # Check if user is authenticated
    if not request.user.is_authenticated:
```

- **Recomendaciones basadas en categorías detectadas**
  - **Descripción**: Toma las últimas categorías de `SocialPost` del usuario y recomienda productos disponibles que coincidan.
  - **Archivo**: `social_ingestion/views.py`
  - **Línea de inicio**: 14
```14:21:social_ingestion/views.py
def recommendations(request):
    """Vista que muestra recomendaciones de productos basadas en publicaciones de redes sociales"""
    category = request.GET.get('category', '').strip()
    query = request.GET.get('q', '').strip()
    # ...
```

- Para referencia, el comando orquestador que decide plataformas, persiste y resume resultados:
  - **Archivo**: `social_ingestion/management/commands/fetch_social.py`
  - **Línea de inicio**: 26
```26:33:social_ingestion/management/commands/fetch_social.py
def handle(self, *args, **options):
    global _LAST_FETCH_AT
    now = datetime.now(dt_timezone.utc)
    if _LAST_FETCH_AT and now - _LAST_FETCH_AT < _FETCH_CACHE_TTL:
        self.stdout.write(self.style.WARNING("Fetch saltado (cache activa) para ahorrar consumo."))
        return
```