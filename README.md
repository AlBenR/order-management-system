# Order Management System

Backend profesional de gestión de órdenes desarrollado con **Java 21 + Spring Boot**, imprelementand **arquitectura hexagonal**, **DDD**, **consistencia transaccional** y **event-driven design** mediante el **Outbox Pattern**.

Este proyecto: modela reglas de negocio reales, flujo de estados, eventos de dominio y mecanismos de resiliencia usados en sistemas productivos.

---

## 🧩 Contexto del dominio

El sistema gestiona el ciclo de vida completo de una orden:

* Creación de órdenes
* Confirmación
* Pago
* Envío
* Cancelación (con reglas de negocio dependientes del tiempo)

Cada transición:

* Valida reglas de dominio
* Registra historial de estados
* Emite **eventos de dominio**

---

## 🏗️ Arquitectura

El proyecto sigue **Arquitectura Hexagonal (Ports & Adapters)**, con separación estricta entre dominio y tecnología.

```
src/main/java/com/abr/orders
├── domain
│   ├── model
│   ├── event
│   ├── exception
│   └── ports
│       ├── in
│       └── out
│
├── application
│   └── service
│
├── infrastructure
│   ├── persistence
│   ├── outbox
│   │   ├── entity
│   │   ├── repository
│   │   ├── adapter
│   │   └── relay
│   ├── rest
│   └── config
│
└── shared
```

### Principios clave

* El **dominio no depende de Spring ni JPA**
* La infraestructura implementa puertos
* Los casos de uso orquestan, no contienen lógica de negocio

---

## 📦 Outbox Pattern (Consistencia + Eventual Delivery)

El sistema implementa **Outbox Pattern realista**, como se usa en arquitecturas distribuidas.

### 🎯 Problema que resuelve

Evitar inconsistencias entre:

* Estado persistido de la orden
* Publicación de eventos hacia otros sistemas

### 🛠️ Solución aplicada

1. El agregado `Order` genera **eventos de dominio**
2. En la misma transacción:

   * Se guarda la orden
   * Se persiste el evento en `outbox_events`
3. Un **Outbox Relay** desacoplado:

   * Lee eventos `PENDING`
   * Aplica retry con backoff
   * Marca eventos como `SENT` o `FAILED`

👉 **No hay publicación directa desde el dominio**

---

## 🔁 Retry + Backoff

El relay implementa retry con backoff incremental:

| Intento | Delay     |
| ------- | --------- |
| 1       | inmediato |
| 2       | 1s        |
| 3       | 5s        |
| 4       | 15s       |
| 5       | 30s       |

Características:

* Control de intentos máximos
* Timestamp del último intento
* Estados explícitos: `PENDING`, `SENT`, `FAILED`
* Scheduler configurable

---

## 🔐 Consistencia y concurrencia

* Control de concurrencia optimista (`@Version`)
* Transacciones explícitas en casos de uso
* Idempotency keys para evitar duplicados

---

## 🧪 Testing

Incluye pruebas para:

* Dominio (reglas de negocio)
* Casos de uso
* Controladores REST

Los tests validan comportamiento, no implementación.

---

## 🚀 Cómo ejecutar el proyecto

### Requisitos

* Java 21+
* Maven
* Base de datos compatible con JPA (ej: PostgreSQL)

### Pasos

```bash
mvn clean spring-boot:run
```

La aplicación expone endpoints REST para gestionar órdenes y sus transiciones.

---

## 🧭 Estado del proyecto

✔ Arquitectura estable
✔ Dominio rico
✔ Outbox Pattern completo
✔ Preparado para integración futura con Kafka / RabbitMQ

### Posibles extensiones

* Integración real con Kafka
* Consumer de eventos
* Observabilidad (metrics, tracing)
* Dead Letter Queue

---
