# 🛒 Tienda Online con RabbitMQ y Django

## 🎯 **OBJETIVO: Demostrar integración Django + RabbitMQ + Asyncio**

Este proyecto implementa el **patrón Producer/Consumer** usando:
- **Django** como Producer (envía mensajes)
- **RabbitMQ** como Broker (almacena mensajes)
- **Consumidores Asyncio** como Consumer (procesa mensajes)

## 🚀 **FLUJO COMPLETO PARA ENTREVISTA**

```
Registro → RabbitMQ → Consumer → Log/Email
   ↓
Carrito → RabbitMQ → Consumer → Recordatorio
   ↓
Compra → RabbitMQ → Consumer → Confirmación
```

## 📋 **ESTRUCTURA MÍNIMA (3 Apps Django)**

1. **`catalog/`** - Productos ficticios
2. **`cart/`** - Añadir productos al carrito  
3. **`orders/`** - Confirmar compra (básico)

**Resultado**: Flujo completo `registro → carrito → compra`

## 🏗️ **ARQUITECTURA SIMPLE**

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Django App    │──▶│    RabbitMQ     │───▶│  Consumer       │
│   (Producer)    │    │   (Message      │    │  (Asyncio)      │
│                 │    │    Broker)      │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Views     │    │   Queues:       │    │   Logs/Emails   │
│   - Registro    │    │   - welcome     │    │   - Console     │
│   - Compra      │    │   - purchase    │    │   - SMTP        │
│   - Carrito     │    │   - reminder    │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🎯 **3 COLAS RABBITMQ (MÍNIMO)**

1. **`welcome_queue`** → Consumer que envía email/log
2. **`purchase_queue`** → Consumer que simula confirmación  
3. **`reminder_queue`** → Consumer que imprime recordatorio

**Acción**: Cada acción (registro, compra, carrito) hace `basic_publish`

## 🛠️ **TECNOLOGÍAS (MÍNIMO)**

- **Django 5.2.6**: Framework web
- **RabbitMQ**: Message broker
- **aio_pika**: Cliente asíncrono para RabbitMQ
- **Asyncio**: Programación asíncrona

## 📦 **DEPENDENCIAS (requirements.txt)**

```txt
Django==5.2.6
aio-pika==9.3.1
pika==1.3.2
```

## 📁 **ESTRUCTURA SIMPLE**

```
tienda-online/
├── apps/
│   ├── catalog/              # Productos ficticios
│   │   ├── models.py         # Product
│   │   ├── views.py          # Lista productos
│   │   └── urls.py
│   ├── cart/                 # Carrito de compras
│   │   ├── models.py         # Cart, CartItem
│   │   ├── views.py          # Añadir/quitar productos
│   │   └── urls.py
│   └── orders/               # Pedidos básicos
│       ├── models.py         # Order, OrderItem
│       ├── views.py          # Checkout simple
│       └── urls.py
├── consumers/                # Consumidores Asyncio
│   ├── email_consumer.py     # python consumers/email_consumer.py
│   ├── purchase_consumer.py  # python consumers/purchase_consumer.py
│   └── reminder_consumer.py  # python consumers/reminder_consumer.py
├── services/
│   └── rabbitmq_service.py   # Enviar mensajes a RabbitMQ
├── tienda/
│   ├── settings.py
│   └── urls.py
└── requirements.txt
```

## 🎯 **3 APPS DJANGO (MÍNIMO)**

### 1. **`catalog/`** - Productos Ficticios
- **Modelo**: `Product` (nombre, precio, descripción)
- **Vista**: Lista de productos
- **Acción**: Mostrar productos para añadir al carrito

### 2. **`cart/`** - Carrito de Compras  
- **Modelos**: `Cart`, `CartItem`
- **Vista**: Añadir/quitar productos
- **Acción**: Envía mensaje a `reminder_queue`

### 3. **`orders/`** - Pedidos Básicos
- **Modelos**: `Order`, `OrderItem` 
- **Vista**: Checkout simple
- **Acción**: Envía mensaje a `purchase_queue`

## 🚀 **SETUP RÁPIDO (2 días)**

### 1. **Instalar RabbitMQ**
```bash
# Windows (Chocolatey)
choco install rabbitmq

# Linux
sudo apt install rabbitmq-server
sudo systemctl start rabbitmq-server

# macOS
brew install rabbitmq
brew services start rabbitmq
```

### 2. **Configurar Django**
```bash
# Crear entorno virtual
python -m venv .venv
.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # Linux/macOS

# Instalar dependencias
pip install -r requirements.txt

# Migraciones
python manage.py migrate
python manage.py runserver
```

## 🎯 **ROADMAP PARA ENTREVISTA (2 días)**

### **DÍA 1: Estructura Base**
```bash
# 1. Crear apps Django
python manage.py startapp catalog
python manage.py startapp cart  
python manage.py startapp orders

# 2. Configurar settings.py
INSTALLED_APPS = ['catalog', 'cart', 'orders']

# 3. Crear modelos básicos
# catalog/models.py: Product
# cart/models.py: Cart, CartItem
# orders/models.py: Order, OrderItem

# 4. Migraciones
python manage.py makemigrations
python manage.py migrate
```

### **DÍA 2: RabbitMQ + Consumidores**
```bash
# 1. Crear servicios
mkdir services consumers

# 2. Implementar rabbitmq_service.py
# 3. Crear 3 consumidores con aio_pika
# 4. Probar flujo completo
```

## 🔧 **CONFIGURACIÓN MÍNIMA**

### **settings.py**
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'catalog',
    'cart', 
    'orders',
]

# RabbitMQ
RABBITMQ_URL = 'amqp://guest:guest@localhost:5672/'
```

## 🎯 **3 FLUJOS BÁSICOS**

### 1. **Registro → RabbitMQ → Log**
```python
# En views.py
def register_user(request):
    user = User.objects.create_user(...)
    rabbitmq_service.send_message('welcome_queue', f'Bienvenido {user.username}')
    return redirect('catalog:product_list')
```

### 2. **Carrito → RabbitMQ → Recordatorio**
```python
# En cart/views.py  
def add_to_cart(request, product_id):
    cart.add_product(product)
    rabbitmq_service.send_message('reminder_queue', f'Carrito actualizado: {cart.id}')
    return redirect('cart:detail')
```

### 3. **Compra → RabbitMQ → Confirmación**
```python
# En orders/views.py
def checkout(request):
    order = Order.objects.create(...)
    rabbitmq_service.send_message('purchase_queue', f'Pedido {order.id} confirmado')
    return redirect('orders:success')
```

## 🔄 **CONSUMIDORES ASYNCIO**

### **Ejemplo: email_consumer.py**
```python
import asyncio
import aio_pika

async def process_message(message):
    async with message.process():
        print(f"📧 Email enviado: {message.body.decode()}")

async def main():
    connection = await aio_pika.connect_robust("amqp://guest:guest@localhost/")
    channel = await connection.channel()
    queue = await channel.declare_queue('welcome_queue')
    
    await queue.consume(process_message)
    await asyncio.Future()  # Ejecutar indefinidamente

if __name__ == "__main__":
    asyncio.run(main())
```

### **Ejecutar consumidores**
```bash
# Terminal 1
python consumers/email_consumer.py

# Terminal 2  
python consumers/purchase_consumer.py

# Terminal 3
python consumers/reminder_consumer.py
```

## ❓ **PREGUNTAS DE ENTREVISTA**

### **¿Por qué RabbitMQ y no cron jobs?**
→ **Desacopla procesos**, escala mejor, maneja eventos en tiempo real sin bloquear el servidor web.

### **¿Ventaja de Asyncio sobre threads?**
→ **Menos overhead**, mejor escalabilidad con I/O (emails, sockets), se ajusta bien a consumers que esperan mensajes.

### **¿Cómo escalarías a producción?**
→ **Docker Compose** con servicios: web, rabbitmq, consumer_email, consumer_reminder. Base de datos PostgreSQL. Variables de entorno seguras.

## 🚀 **EJECUCIÓN COMPLETA**

### **1. Iniciar RabbitMQ**
```bash
rabbitmq-server  # Windows/Linux/macOS
```

### **2. Iniciar Django**
```bash
python manage.py runserver
```

### **3. Iniciar Consumidores (3 terminales)**
```bash
# Terminal 1
python consumers/email_consumer.py

# Terminal 2  
python consumers/purchase_consumer.py

# Terminal 3
python consumers/reminder_consumer.py
```

## 🧪 **PRUEBA COMPLETA**

1. **Registro**: `http://localhost:8000/register/` → Ver log "Bienvenido usuario_X"
2. **Carrito**: Añadir producto → Ver log "Carrito actualizado"  
3. **Compra**: Checkout → Ver log "Pedido X confirmado"

## 📊 **MONITOREO**

- **RabbitMQ Web**: `http://localhost:15672` (guest/guest)
- **Ver colas**: `rabbitmqctl list_queues`

## 🎯 **CONSEJO PARA ENTREVISTA**

**Monta solo un flujo completo y visible** (ej: registro → Rabbit → consumer → log). 
Que funcione, que se vea claro y que puedas explicarlo. 
Lo demás lo dejas en el README como futuro.

---

**¡Éxito en la entrevista!** 🚀
