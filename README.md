# 🔨 Ferremax

**E-commerce para una ferretería**, desarrollado en equipo como proyecto de la carrera de Ingeniería en Informática en Duoc UC (2025).

Ferremax es una tienda en línea donde los clientes pueden revisar el catálogo de productos y armar su carrito de compras, mientras que el personal de la tienda administra productos y usuarios según su rol.

---

## ✨ Funcionalidades principales

- **Catálogo de productos:** página de inicio con los productos disponibles.
- **Carrito de compras:** agregar productos y revisar el pedido.
- **Cuentas de usuario:** registro e inicio de sesión.
- **Administración por roles:** gestión (CRUD) de productos y usuarios según el rol de cada uno.

## 🛠️ Tecnologías

| Componente | Tecnología |
|---|---|
| Backend | Python · Django |
| Frontend | HTML · CSS · JavaScript (plantillas de Django) |
| Base de datos | SQLite |
| Control de versiones | Git · GitHub |

## 🚀 Cómo ejecutarlo

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

`migrate` crea una base de datos SQLite nueva y vacía; el archivo `db.sqlite3` no se incluye en el repositorio.

Luego abre `http://127.0.0.1:8000` en el navegador.

## 👥 Equipo

Proyecto desarrollado en conjunto por:

- Sebastián Delso
- Chris Bugman
- Fernando Calderon

---

📫 **Contacto:** [LinkedIn](https://www.linkedin.com/in/sebadelso/) · sebadelsor@gmail.com
