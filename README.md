# 📦 API REST de Productos

[![Pipeline](https://gitlab.com/pilcajose02/autonomo_1/badges/main/pipeline.svg)](https://gitlab.com/pilcajose02/autonomo_1/-/pipelines)
[![Coverage](https://gitlab.com/pilcajose02/autonomo_1/badges/main/coverage.svg?job=test_coverage)](https://gitlab.com/pilcajose02/autonomo_1/-/pipelines)

API REST para registrar, consultar, actualizar y eliminar productos, construida con **FastAPI** y **PostgreSQL**.

El proyecto tiene un flujo **CI/CD completo**: cada cambio se compila, se prueba contra una base de datos PostgreSQL real, se mide la cobertura (**100 %**) y se despliega automáticamente en Render.

> 🔗 **Demo en vivo:** `https://TU-SERVICIO.onrender.com/docs`
> *(Plan gratuito de Render: la primera petición puede tardar unos 50 segundos mientras el servidor despierta.)*

---

## ✨ Características

- CRUD completo de productos
- Validación automática de datos con **Pydantic**
- Persistencia en **PostgreSQL** con **SQLAlchemy**
- Documentación interactiva automática (Swagger) en `/docs`
- **10 pruebas automatizadas** con 100 % de cobertura de código
- Pipeline CI/CD: build → pruebas → despliegue, sin pasos manuales

---

## 📡 Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/` | Estado de la API |
| `GET` | `/productos` | Listar todos los productos |
| `GET` | `/productos/{id}` | Obtener un producto |
| `POST` | `/productos/crear` | Crear un producto |
| `PUT` | `/productos/actualizar/{id}` | Actualizar un producto |
| `DELETE` | `/productos/eliminar/{id}` | Eliminar un producto |

### Ejemplo: crear un producto
```http
POST /productos/crear
Content-Type: application/json

{
  "nombre": "Teclado",
  "precio": 25.99,
  "descripcion": "Teclado mecánico básico"
}
```
Respuesta `201 Created`:
```json
{
  "id": 1,
  "nombre": "Teclado",
  "precio": 25.99,
  "descripcion": "Teclado mecánico básico"
}
```

---

## 🔄 Flujo CI/CD

```text
 Push a GitLab
      │
      ▼
 ┌─────────┐    ┌──────────────────────────┐    ┌─────────────────┐    ┌──────────────┐
 │  Build  │ ─▶ │ Pruebas + cobertura       │ ─▶ │ Push a GitHub   │ ─▶ │ Deploy en    │
 │         │    │ (PostgreSQL 16 en Docker) │    │ (rama main)     │    │ Render       │
 └─────────┘    └──────────────────────────┘    └─────────────────┘    └──────────────┘
```

1. **Build:** instala dependencias y compila el código
2. **Pruebas:** ejecuta Pytest contra un servicio PostgreSQL 16 y publica el reporte de cobertura
3. **Deploy:** si todo pasa en `main`, sube el código a GitHub y Render lo despliega automáticamente

---

## 🛠️ Tecnologías

| Área | Tecnología |
|---|---|
| Lenguaje | Python 3.13 |
| Framework | FastAPI + Uvicorn |
| Base de datos | PostgreSQL + SQLAlchemy |
| Validación | Pydantic v2 |
| Pruebas | Pytest + pytest-cov |
| CI/CD | GitLab CI |
| Despliegue | Render |

### Estructura
```
app/
├── main.py       # Rutas de la API
├── models.py     # Modelo de base de datos (Producto)
├── schemas.py    # Validación de entrada y salida
├── crud.py       # Operaciones con la base de datos
└── database.py   # Conexión a PostgreSQL
tests/
└── test_productos.py
```

---

## 🚀 Ejecutar en local

```bash
git clone https://github.com/joselp22/autonomo_1.git
cd autonomo_1
python -m venv venv
venv\Scripts\activate        # Windows  (Linux/Mac: source venv/bin/activate)
pip install -r requirements.txt
```

Copia `.env.example` como `.env` y pon tu conexión a PostgreSQL:
```env
DATABASE_URL=postgresql://usuario:contraseña@localhost:5432/api_productos
```

Inicia el servidor:
```bash
uvicorn app.main:app --reload
```
Abre **http://localhost:8000/docs**.

### Pruebas
```bash
pytest tests/ --cov=app
```

---

## 👤 Autor

**Jose Luis Pilca**, desarrollador backend en Cuenca, Ecuador.

📩 [LinkedIn](https://www.linkedin.com/in/jose-luis-pilca-carvajal-92006626b/) · [GitHub](https://github.com/joselp22)
