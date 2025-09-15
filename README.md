## Purrfect Pet Shop

Purrfect Pet Shop es una tienda en línea para mascotas desarrollada con Django + Django REST Framework, que permite a los usuarios comprar productos para perros, gatos, aves y peces.
El sistema cuenta con autenticación de usuarios, carrito de compras, gestión de productos y pedidos, así como un panel de administrador para manejar inventario y clientes.

### Instalación y ejecución

**Clonar el repositorio**

- git clone https://github.com/usuario/purrfect-petshop.git
- cd purrfect-petshop

**Crear entorno virtual**

- python -m venv venv
- venv\Scripts\activate      # Windows

**Instalar dependencias**

- pip install -r requirements.txt

**Migrar base de datos**

- python manage.py migrate

**Crear superusuario**

- python manage.py createsuperuser

**Ejecutar servidor Local**

- python manage.py runserver

### Funcionalidades

**Catálogo de productos**

- Filtros por categoría (perros, gatos, aves, peces) y por marca.

- Visualización de productos con precio, stock y opciones de compra.

**Carrito de compras**

- Agregar productos al carrito.

- Ajustar cantidades.

- Ver resumen y proceder a la compra.

**Autenticación de usuarios**

- Registro con nombre, email, dirección y teléfono.

- Inicio de sesión y perfil de usuario.

- Historial de compras.

**Gestión de pedidos**

- Visualización de pedidos con estado (Por enviar, Enviado, Entregado).

- Administrador puede actualizar estado de pedidos.

**Panel de administrador**

- CRUD de productos (crear, actualizar, eliminar).

- Manejo de stock e inventario.

- Gestión de usuarios y suscripciones.

## API REST

El proyecto incluye endpoints desarrollados con Django REST Framework para gestionar datos.

- /api/productos/      -> Lista todos los productos

- /api/productos/<id>/ -> Detalle de producto

- /api/pedidos/        -> Crear/ver pedidos

- /api/usuarios/       -> Registro y login

### Tecnologías utilizadas

- Backend: Django 5.x + DRF

- Frontend: HTML, CSS, JS, Bootstrap/jQuery

- Base de datos: SQLite (por defecto, puede adaptarse a PostgreSQL/MySQL)

- Control de versiones: Git/GitHub
