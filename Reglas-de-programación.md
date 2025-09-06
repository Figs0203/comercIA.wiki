# Reglas de Programación - ComercIA

## �� **Introducción**

Este documento establece las reglas esenciales de programación para el proyecto ComercIA. Estas reglas son **obligatorias** y deben ser seguidas por todos los desarrolladores. Si un compañero envía un push que no siga estas reglas, debe ser remitido a esta documentación.

---

## 🏗️ **Reglas Generales del Proyecto**

### **R-001: Estructura de Aplicaciones**
- ✅ **OBLIGATORIO**: Cada funcionalidad debe estar en su propia aplicación Django
- ✅ **OBLIGATORIO**: Las aplicaciones deben seguir la estructura estándar de Django
- ❌ **PROHIBIDO**: Mezclar lógica de diferentes dominios en la misma aplicación

### **R-002: Nomenclatura de Archivos**
- ✅ **OBLIGATORIO**: Nombres de archivos en snake_case
- ✅ **OBLIGATORIO**: Nombres descriptivos y sin abreviaciones
- ❌ **PROHIBIDO**: Nombres como `utils.py`, `helpers.py` sin contexto específico

### **R-003: Importaciones**
- ✅ **OBLIGATORIO**: Importaciones organizadas por tipo (estándar, terceros, locales)
- ✅ **OBLIGATORIO**: Una importación por línea
- ❌ **PROHIBIDO**: Importaciones con `*` (wildcard imports)

---

## 🗄️ **Reglas para Modelos (Models)**

### **R-M001: Definición de Modelos**
- ✅ **OBLIGATORIO**: Todo modelo debe tener una clase `Meta` con `verbose_name` y `verbose_name_plural`
- ✅ **OBLIGATORIO**: Todo modelo debe implementar `__str__()` con información descriptiva
- ✅ **OBLIGATORIO**: Campos con `verbose_name` en español para el admin

```python
# ✅ CORRECTO
class Product(models.Model):
    name = models.CharField(max_length=255, verbose_name='Nombre')
    
    def __str__(self):
        return f"{self.name} - {self.get_category_display()}"
    
    class Meta:
        verbose_name = 'Producto'
        verbose_name_plural = 'Productos'
        ordering = ['-published_at']
```

### **R-M002: Validación de Modelos**
- ✅ **OBLIGATORIO**: Validación personalizada en el método `clean()`
- ✅ **OBLIGATORIO**: Llamar a `full_clean()` en el método `save()`
- ✅ **OBLIGATORIO**: Usar validadores de Django cuando sea apropiado

```python
# ✅ CORRECTO
def clean(self):
    if self.category == 'Comida':
        self.condition = None
    super().clean()

def save(self, *args, **kwargs):
    self.full_clean()
    super().save(*args, **kwargs)
```

### **R-M003: Relaciones entre Modelos**
- ✅ **OBLIGATORIO**: Usar `related_name` en ForeignKey y ManyToManyField
- ✅ **OBLIGATORIO**: Definir `on_delete` explícitamente
- ✅ **OBLIGATORIO**: Usar `null=True, blank=True` para campos opcionales

```python
# ✅ CORRECTO
seller = models.ForeignKey(
    User,
    on_delete=models.CASCADE,
    verbose_name='Vendedor',
    related_name='products'
)
```

### **R-M004: Campos de Fecha y Hora**
- ✅ **OBLIGATORIO**: Usar `timezone.now` para campos de fecha automática
- ✅ **OBLIGATORIO**: Configurar zona horaria de Colombia cuando sea necesario
- ✅ **OBLIGATORIO**: Usar `auto_now_add=True` para fechas de creación

---

## 🎯 **Reglas para Vistas (Views)**

### **R-V001: Estructura de Vistas**
- ✅ **OBLIGATORIO**: Toda vista debe tener un docstring descriptivo
- ✅ **OBLIGATORIO**: Vistas de usuario final deben extender `products/base.html`
- ✅ **OBLIGATORIO**: Usar decoradores apropiados (`@login_required`, `@require_POST`)

```python
# ✅ CORRECTO
@login_required
def add_product(request):
    """Vista para agregar un nuevo producto"""
    # Lógica de la vista
    pass
```

### **R-V002: Manejo de Formularios**
- ✅ **OBLIGATORIO**: Validar formularios con `form.is_valid()`
- ✅ **OBLIGATORIO**: Mostrar mensajes de éxito/error con `messages`
- ✅ **OBLIGATORIO**: Redireccionar después de operaciones exitosas

```python
# ✅ CORRECTO
if form.is_valid():
    product = form.save(commit=False)
    product.seller = request.user
    product.save()
    messages.success(request, '¡Producto agregado exitosamente!')
    return redirect('home')
else:
    messages.error(request, 'Por favor corrige los errores en el formulario.')
```

### **R-V003: Vistas AJAX**
- ✅ **OBLIGATORIO**: Verificar `X-Requested-With: XMLHttpRequest` header
- ✅ **OBLIGATORIO**: Retornar `JsonResponse` para respuestas AJAX
- ✅ **OBLIGATORIO**: Manejar errores y retornar mensajes apropiados

```python
# ✅ CORRECTO
if request.headers.get('x-requested-with') == 'XMLHttpRequest':
    # Lógica AJAX
    return JsonResponse({'success': True, 'data': data})
```

### **R-V004: Separación de Responsabilidades**
- ✅ **OBLIGATORIO**: Lógica de negocio en servicios separados, no en vistas
- ✅ **OBLIGATORIO**: Vistas delgadas, máximo 50 líneas por vista
- ❌ **PROHIBIDO**: Lógica compleja directamente en las vistas

---

## ��️ **Reglas para Rutas (URLs)**

### **R-U001: Definición de URLs**
- ✅ **OBLIGATORIO**: Toda ruta debe estar asociada a una vista
- ✅ **OBLIGATORIO**: Nombres de URL descriptivos y en snake_case
- ✅ **OBLIGATORIO**: URLs organizadas por aplicación

```python
# ✅ CORRECTO
urlpatterns = [
    path('', views.home, name='home'),
    path('product/<int:product_id>/', views.product_detail, name='product_detail'),
    path('add/', views.add_product, name='add_product'),
]
```

### **R-U002: Parámetros de URL**
- ✅ **OBLIGATORIO**: Usar tipos específicos para parámetros (`<int:id>`, `<str:slug>`)
- ✅ **OBLIGATORIO**: Nombres de parámetros descriptivos
- ❌ **PROHIBIDO**: Parámetros genéricos como `<id>`

### **R-U003: Inclusión de URLs**
- ✅ **OBLIGATORIO**: Incluir URLs de aplicaciones con `include()`
- ✅ **OBLIGATORIO**: Usar prefijos apropiados para evitar conflictos
- ✅ **OBLIGATORIO**: Documentar URLs principales en el archivo principal

---

## �� **Reglas para Formularios (Forms)**

### **R-F001: Definición de Formularios**
- ✅ **OBLIGATORIO**: Todo formulario debe extender `forms.ModelForm` o `forms.Form`
- ✅ **OBLIGATORIO**: Definir `help_text` para campos complejos
- ✅ **OBLIGATORIO**: Usar widgets apropiados con clases CSS

```python
# ✅ CORRECTO
class ProductForm(forms.ModelForm):
    class Meta:
        model = Product
        fields = ['name', 'category', 'description', 'price', 'image']
        widgets = {
            'name': forms.TextInput(attrs={'class': 'form-control'}),
            'description': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 4,
                'placeholder': 'Describe tu producto detalladamente'
            }),
        }
```

### **R-F002: Validación de Formularios**
- ✅ **OBLIGATORIO**: Validación personalizada en método `clean()`
- ✅ **OBLIGATORIO**: Mensajes de error descriptivos en español
- ✅ **OBLIGATORIO**: Validar campos relacionados entre sí

### **R-F003: Campos Dinámicos**
- ✅ **OBLIGATORIO**: Mostrar/ocultar campos según lógica de negocio
- ✅ **OBLIGATORIO**: Usar JavaScript para interactividad de formularios
- ✅ **OBLIGATORIO**: Validar campos condicionales en el backend

---

## 🎨 **Reglas para Templates**

### **R-T001: Estructura de Templates**
- ✅ **OBLIGATORIO**: Todos los templates deben ser HTML válido
- ✅ **OBLIGATORIO**: Vistas de usuario final deben extender `products/base.html`
- ✅ **OBLIGATORIO**: Usar bloques apropiados (`{% block title %}`, `{% block content %}`)

```html
<!-- ✅ CORRECTO -->
{% extends 'products/base.html' %}
{% load humanize %}

{% block title %}ComercIA - Inicio{% endblock %}

{% block content %}
<div class="container py-4">
    <!-- Contenido principal -->
</div>
{% endblock %}
```

### **R-T002: Uso de Filtros y Tags**
- ✅ **OBLIGATORIO**: Usar filtros de Django para formateo (`|floatformat`, `|intcomma`)
- ✅ **OBLIGATORIO**: Cargar template tags necesarios con `{% load %}`
- ❌ **PROHIBIDO**: Lógica compleja en templates

### **R-T003: Formularios en Templates**
- ✅ **OBLIGATORIO**: Incluir `{% csrf_token %}` en todos los formularios
- ✅ **OBLIGATORIO**: Mostrar errores de formulario apropiadamente
- ✅ **OBLIGATORIO**: Usar `enctype="multipart/form-data"` para archivos

```html
<!-- ✅ CORRECTO -->
<form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    <div class="mb-3">
        <label for="{{ form.name.id_for_label }}" class="form-label">
            {{ form.name.label }}
        </label>
        {{ form.name }}
        {% if form.name.errors %}
            <div class="text-danger">
                {% for error in form.name.errors %}
                    <small>{{ error }}</small>
                {% endfor %}
            </div>
        {% endif %}
    </div>
    <button type="submit" class="btn btn-primary">Guardar</button>
</form>
```

### **R-T004: Responsive Design**
- ✅ **OBLIGATORIO**: Usar clases de Bootstrap para responsive design
- ✅ **OBLIGATORIO**: Probar templates en diferentes tamaños de pantalla
- ✅ **OBLIGATORIO**: Usar CSS custom en bloques `{% block extra_styles %}`

---

## 🎯 **Reglas para JavaScript**

### **R-J001: Estructura de JavaScript**
- ✅ **OBLIGATORIO**: JavaScript en bloques `{% block extra_scripts %}`
- ✅ **OBLIGATORIO**: Funciones con documentación JSDoc
- ✅ **OBLIGATORIO**: Usar `addEventListener` en lugar de atributos inline

```javascript
// ✅ CORRECTO
function toggleFavorite(event, productId) {
    /**
     * Alterna el estado de favorito de un producto
     * @param {Event} event - Evento del click
     * @param {number} productId - ID del producto
     */
    if (event) event.preventDefault();
    // Lógica de la función
}
```

### **R-J002: Manejo de Eventos**
- ✅ **OBLIGATORIO**: Usar delegación de eventos para elementos dinámicos
- ✅ **OBLIGATORIO**: Prevenir comportamiento por defecto cuando sea necesario
- ✅ **OBLIGATORIO**: Manejar errores en promesas y fetch

### **R-J003: Integración con Django**
- ✅ **OBLIGATORIO**: Obtener CSRF token para requests POST
- ✅ **OBLIGATORIO**: Usar URLs de Django con `{% url %}` en JavaScript
- ✅ **OBLIGATORIO**: Validar respuestas AJAX antes de procesar

---

## 🎨 **Reglas para CSS**

### **R-C001: Organización de CSS**
- ✅ **OBLIGATORIO**: CSS en bloques `{% block extra_styles %}`
- ✅ **OBLIGATORIO**: Usar variables CSS para colores y medidas
- ✅ **OBLIGATORIO**: Nomenclatura BEM para clases personalizadas

```css
/* ✅ CORRECTO */
:root {
    --primary-color: hwb(216 4% 67%);
    --card-shadow: 0 10px 20px rgba(0,0,0,0.05);
    --border-radius: 16px;
}

.product-card {
    height: 100%;
    transition: all 0.3s;
    border: none;
    box-shadow: var(--card-shadow);
}

.product-card__image {
    height: 160px;
    object-fit: cover;
}
```

### **R-C002: Responsive Design**
- ✅ **OBLIGATORIO**: Usar media queries para responsive design
- ✅ **OBLIGATORIO**: Mobile-first approach
- ✅ **OBLIGATORIO**: Probar en diferentes dispositivos

---

## 🔧 **Reglas para Configuración**

### **R-CF001: Settings**
- ✅ **OBLIGATORIO**: Configuración por entornos (desarrollo/producción)
- ✅ **OBLIGATORIO**: Variables de entorno para datos sensibles
- ✅ **OBLIGATORIO**: Documentar configuraciones personalizadas

```python
# ✅ CORRECTO
DEBUG = 'RENDER' not in os.environ

# X API v2 configuration
X_BEARER_TOKEN = "AAAAAAAAAAAAAAAAAAAAA..."  # Obtener de https://developer.twitter.com
X_USER_ID = "1963212843915923456"  # ID del usuario a analizar
```

### **R-CF002: URLs Principales**
- ✅ **OBLIGATORIO**: Incluir URLs de todas las aplicaciones
- ✅ **OBLIGATORIO**: Configurar URLs de media y static files
- ✅ **OBLIGATORIO**: Configurar URLs de admin

### **R-CF003: Middleware**
- ✅ **OBLIGATORIO**: Orden correcto de middleware
- ✅ **OBLIGATORIO**: Middleware personalizado en aplicaciones apropiadas
- ✅ **OBLIGATORIO**: Documentar middleware personalizado

---

## 🤖 **Reglas para Integración con IA**

### **R-AI001: Procesadores de IA**
- ✅ **OBLIGATORIO**: Clases separadas para procesadores de IA
- ✅ **OBLIGATORIO**: Manejo de errores y timeouts
- ✅ **OBLIGATORIO**: Logging de consultas y respuestas

```python
# ✅ CORRECTO
class GeminiProcessor:
    def __init__(self):
        self.api_key = os.getenv('GEMINI_API_KEY')
        self.model_name = "gemini-1.5-flash"
    
    def process_query(self, query):
        try:
            # Lógica de procesamiento
            return {"success": True, "keywords": keywords}
        except Exception as e:
            logger.error(f"Error procesando consulta: {str(e)}")
            return {"success": False, "error": str(e)}
```

### **R-AI002: APIs Externas**
- ✅ **OBLIGATORIO**: Rate limiting y manejo de errores 429
- ✅ **OBLIGATORIO**: Timeouts apropiados para requests
- ✅ **OBLIGATORIO**: Retry logic con backoff exponencial

### **R-AI003: Almacenamiento de Datos**
- ✅ **OBLIGATORIO**: Modelos para almacenar consultas de IA
- ✅ **OBLIGATORIO**: Logging de éxito/fallo de procesamiento
- ✅ **OBLIGATORIO**: Limpieza periódica de datos antiguos

---

## 📊 **Reglas para Testing**

### **R-TS001: Estructura de Tests**
- ✅ **OBLIGATORIO**: Tests para todos los modelos
- ✅ **OBLIGATORIO**: Tests para formularios con validación
- ✅ **OBLIGATORIO**: Tests para vistas críticas

```python
# ✅ CORRECTO
class ProductModelTest(TestCase):
    """Tests para el modelo Product"""
    
    def setUp(self):
        self.user = User.objects.create_user(
            username='testuser',
            email='test@example.com',
            password='testpass123'
        )
    
    def test_product_creation(self):
        """Test que verifica la creación correcta de un producto"""
        product = Product.objects.create(
            name='Producto de prueba',
            category='Comida',
            food_type='Snacks',
            description='Descripción del producto',
            price=1000.00,
            seller=self.user
        )
        
        self.assertEqual(product.name, 'Producto de prueba')
        self.assertTrue(product.available)
```

### **R-TS002: Datos de Prueba**
- ✅ **OBLIGATORIO**: Usar `setUp()` para datos comunes
- ✅ **OBLIGATORIO**: Nombres descriptivos para métodos de test
- ✅ **OBLIGATORIO**: Limpiar datos después de cada test

---

## 🔄 **Reglas para Git y Control de Versiones**

### **R-G001: Commits**
- ✅ **OBLIGATORIO**: Mensajes descriptivos siguiendo Conventional Commits
- ✅ **OBLIGATORIO**: Commits atómicos (una funcionalidad por commit)
- ✅ **OBLIGATORIO**: No hacer commit de archivos temporales

```bash
# ✅ CORRECTO
git commit -m "feat: agregar búsqueda inteligente con Gemini AI

- Implementar GeminiProcessor para procesamiento de lenguaje natural
- Agregar endpoint /chat/search/ para consultas AJAX
- Crear modelo ChatQuery para historial de consultas"
```

### **R-G002: Branches**
- ✅ **OBLIGATORIO**: Nomenclatura clara de branches
- ✅ **OBLIGATORIO**: Branches por funcionalidad
- ✅ **OBLIGATORIO**: Merge a main solo después de review

### **R-G003: Pull Requests**
- ✅ **OBLIGATORIO**: Descripción clara del PR
- ✅ **OBLIGATORIO**: Referencia a issues relacionados
- ✅ **OBLIGATORIO**: Tests pasando antes del merge

---

## �� **Checklist de Cumplimiento**

### **Antes de hacer Push**
- [ ] ✅ Todos los modelos siguen R-M001 a R-M004
- [ ] ✅ Todas las vistas siguen R-V001 a R-V004
- [ ] ✅ Todas las URLs siguen R-U001 a R-U003
- [ ] ✅ Todos los formularios siguen R-F001 a R-F003
- [ ] ✅ Todos los templates siguen R-T001 a R-T004
- [ ] ✅ Todo JavaScript sigue R-J001 a R-J003
- [ ] ✅ Todo CSS sigue R-C001 a R-C002
- [ ] ✅ Configuración sigue R-CF001 a R-CF003
- [ ] ✅ Integración con IA sigue R-AI001 a R-AI003
- [ ] ✅ Tests siguen R-TS001 a R-TS002
- [ ] ✅ Git sigue R-G001 a R-G003

### **En Caso de Incumplimiento**
Si un compañero envía un push que no sigue estas reglas:

1. **Remitir a la documentación**: Enviar link a esta página
2. **Explicar la regla violada**: Especificar qué regla no se cumplió
3. **Solicitar corrección**: Pedir que se corrija antes del merge
4. **Ofrecer ayuda**: Ayudar a entender cómo implementar correctamente

---

## 🚨 **Reglas Críticas (No Negociables)**

### **CRÍTICAS - Violación = Rechazo Automático**
- ❌ **R-V001**: Vistas sin docstring
- ❌ **R-T001**: Templates que no extienden base.html
- ❌ **R-M001**: Modelos sin `__str__()` y clase Meta
- ❌ **R-U001**: URLs sin vista asociada
- ❌ **R-F001**: Formularios sin validación
- ❌ **R-AI001**: Procesadores de IA sin manejo de errores

---

**Estas reglas son OBLIGATORIAS para todos los desarrolladores del proyecto ComercIA. Su cumplimiento garantiza la calidad, mantenibilidad y consistencia del código.**