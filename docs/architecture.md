# Shortly — Arquitectura de Microservicios

Este documento explica, en términos simples, cómo se podría dividir el monolito de Shortly en
microservicios. Va junto con los diagramas en [`docs/c4/`](./c4/).

## Diagramas

| Nivel | Archivo | Qué muestra |
|---|---|---|
| 1-.Contexto | [`c4/context.puml`](./c4/context.puml) | Shortly como una sola caja, quién lo usa, y con qué sistemas externos habla |
| 2-.Contenedor | [`c4/container.puml`](./c4/container.puml) | Los 5 microservicios, sus bases de datos, y cómo se hablan entre ellos |
| 3-.Componente | [`c4/component-url-service.puml`](./c4/component-url-service.puml) | Dentro de URL Service |
| 3-.Componente | [`c4/component-redirect-service.puml`](./c4/component-redirect-service.puml) | Dentro de Redirect Service |
| 4-.Código | [`c4/code-url-service.puml`](./c4/code-url-service.puml) | Clases usadas para crear un link en URL Service |

---

## 1. Por qué dividir el monolito en estos 5 servicios

Hoy todo vive en un solo proyecto, compartiendo una sola base de datos SQLite.

- **API Gateway** : Puerta de entrada única, reenvía cada solicitud al servicio correcto.
- **Identity Service** : El único que conoce las contraseñas, login/registro, emite un JWT.
- **URL Service** : Crea, lista y elimina links cortos.
- **Redirect Service** : Maneja `GET /{shortUrl}`. Recibe por lejos la mayor cantidad de tráfico,
  por eso se mantiene pequeño y separado : se puede escalar por su cuenta.
- **Stats Service** : Cuenta los clics, una preocupación distinta a crear links, base de datos propia.

---

## 2. Cómo se hablan los servicios entre ellos

Todo es una llamada HTTP/REST simple y síncrona, sin cola de mensajes.

- **Redirección:** Redirect Service → URL Service (`GET /links/{shortUrl}`, obtiene la URL larga) →
  redirige al visitante → Redirect Service → Stats Service (`POST /stats/{shortUrl}/click`).
- **Login:** Web App → API Gateway → Identity Service → devuelve un JWT. La Web App envía ese
  JWT en solicitudes posteriores; URL/Stats Service lo leen para saber quién llama, sin necesitar una llamada extra.

---

## 3. Qué servicio es dueño de qué datos

| Datos | Dueño | Base de datos |
|---|---|---|
| Usuarios y contraseñas | Identity Service | Identity Database (SQLite) |
| Links | URL Service | URL Database (SQLite) |
| Contador de clics | Stats Service | Stats Database (SQLite) |

Ningún servicio lee la base de datos de otro directamente, solo a través de su API.

---

## 4. Qué debería escalar de forma independiente

- **Redirect Service** : Más tráfico, primer candidato para ejecutar más copias.
- **URL Service / Stats Service** : Escalan cerca de Redirect Service.
- **Identity Service** : Menos tráfico.
- **API Gateway** : Escala con el tráfico de la Web App.

---

## 5. Qué pasa cuando un servicio está caído

| Si esto está caído | Entonces |
|---|---|
| Stats Service | Las redirecciones siguen funcionando, el clic simplemente no se cuenta |
| URL Service | Los links existentes dejan de resolverse, no se pueden crear links nuevos |
| Redirect Service | Ningún link corto funciona, el servicio más crítico, ejecuta más de una copia |
| Identity Service | No hay logins nuevos, pero los usuarios que ya tienen un JWT válido siguen funcionando |
| API Gateway | La Web App deja de funcionar por completo, también ejecutar más de una copia |

---

## 6. Propuesta de stack tecnológico

| Aspecto | Tecnología sugerida | Por qué |
|---|---|---|
| Framework de servicio | ASP.NET Core Minimal API | Mismo estilo ya usado en el monolito |
| Base de datos | SQLite, un archivo por servicio | El mismo que tiene hoy |
| Acceso a datos | Entity Framework Core | `AppDbContext` |
| API Gateway | YARP (reverse proxy) | Nativo de ASP.NET Core, fácil de configurar |
| Llamadas entre servicios | HTTP/REST + JSON | Mismo estilo que tiene hoy |
| Autenticación | JWT + BCrypt para contraseñas | Token sin estado, `BCrypt` ya usado |
| Message broker | RabbitMQ, opcional más adelante | Permitiría que Redirect Service reporte clics sin esperar a Stats Service |
| Contenedores | Docker + docker-compose | Un contenedor por servicio |
| Logs | Serilog a consola | Y a está configurado |
