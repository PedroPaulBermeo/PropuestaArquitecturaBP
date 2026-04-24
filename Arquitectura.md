# ADR: Arquitectura de Solución para Banca por Internet – BP

**Fecha:** 24-04-2026  
**Versión:** 1.0  
**Autor:** PBERMEO - Equipo de Arquitectura – BP  

---

## Contexto

La entidad BP requiere una solución de **banca por internet** que permita a sus clientes:

- Consultar movimientos históricos
- Gestionar cuentas propias
- Realizar transferencias interbancarias
- Ejecutar pagos de servicios
- Recibir notificaciones de eventos financieros

La información del cliente se obtiene desde:

- Core Bancario (datos base, cuentas, movimientos)
- Sistema Complementario (información enriquecida)

El sistema debe soportar:

- SPA Web
- Aplicación móvil multiplataforma
- Onboarding digital con biometría facial
- Autenticación basada en OAuth 2.0
- Registro de nuevos Usuarios mediante usuario y clave, huella, etc

---

## Decisiones Arquitectónicas

### 1. Estándares y Lineamientos

- Se adopta modelo **C4** para diseño arquitectónico
- Basado en principios de **Clean Architecture + DDD**
- Uso de **OpenBanking** como referencia para APIs financieras

| Capa | Rol | Acceso BD | Notas |
|------|------|------------|-------|
| API Gateway | Exposición y control | ❌ | Rate limit, seguridad |
| API Layer | Endpoints REST | ❌ | Validaciones |
| Application Layer | Casos de uso | ✅ | Orquestación |
| Domain Layer | Lógica de negocio | ❌ | Entidades puras |
| Infrastructure Layer | Persistencia / integraciones | ✅ | DB / APIs externas |

**Justificación:**
- Separación de responsabilidades mejora mantenibilidad
- Facilita pruebas unitarias y desacoplamiento

---

### 2. Frontend

- SPA: Angular / React
- Mobile: Flutter / React Native

**Decisión: Flutter + Angular**

**Justificación:**
- Flutter permite una sola base de código para iOS/Android
- Angular ofrece estructura robusta para aplicaciones empresariales
- Ambas tecnologías tienen alto soporte y comunidad

---

### 3. Autenticación y Seguridad

- Protocolo: OAuth 2.0 + OpenID Connect
- Flujo recomendado:
  - Authorization Code + PKCE (SPA / Mobile)

**Justificación:**
- PKCE evita ataques de interceptación
- Flujo recomendado por estándar para apps públicas

**Componentes:**
- Identity Provider (IdP)
- Token JWT firmado

---

### 4. Onboarding Digital

- Reconocimiento facial (biometría)
- Validación contra proveedor externo

**Flujo:**
1. Captura de rostro
2. Validación biométrica
3. Creación de credenciales

**Opciones evaluadas:**
- AWS Rekognition
- Azure Face API

**Justificación:**
- Alta precisión
- Integración sencilla con APIs REST

---

### 5. Componentes Técnicos

| Componente | Tecnología |
|-------------|------------|
| API Gateway | Kong / AWS API Gateway |
| Backend | NestJS |
| Base de datos | PostgreSQL / Oracle |
| Cache | Redis |
| Mensajería | Kafka / SNS/SQS |
| Autenticación | OAuth Provider |
| Monitoreo | Prometheus + Grafana |

---

### 6. Microservicios

- Customer Service
- Account Service
- Transaction Service
- Transfer Service
- Notification Service
- Audit Service

**Justificación:**
- Permite escalabilidad independiente
- Reduce impacto de fallos

---

### 7. Integración

- API Gateway centraliza accesos
- Backend for Frontend (BFF)

**Patrones:**
- API Composition
- Circuit Breaker
- Retry

**Justificación:**
- Reduce latencia
- Mejora resiliencia

---

### 8. Notificaciones

- Mínimo 2 canales:
  - Email
  - SMS / Push

**Tecnologías:**
- Firebase
- Servicio SMS externo
- APIS Proveedores Meta, etc

**Justificación:**
- Cumplimiento normativo
- Alta disponibilidad de comunicación

---

### 9. Persistencia y Auditoría

- Base de datos transaccional
- Base de auditoría separada

**Patrones:**
- Event Sourcing (parcial)
- Audit Log

**Justificación:**
- Trazabilidad completa
- Cumplimiento regulatorio

---

### 10. Alta Disponibilidad y DR

- Despliegue en nube (AWS / Azure)
- Multi-Zona (AZ)
- Backups automáticos

**Estrategias:**
- Auto Scaling
- Failover DB
- Replicación

---

### 11. Seguridad

- TLS 1.2+
- Encriptación en reposo
- WAF
- IAM

**Normativas consideradas:**
- PCI DSS
- ISO 27001
- GDPR / Ley de datos personales

---

## Diagramas C4

### 1. Diagrama de Contexto

```plantuml
@startuml
actor Cliente

rectangle "Banca Internet" {
  [SPA Web]
  [App Mobile]
}

rectangle "Core Bancario" as Core
rectangle "Sistema Complementario" as Comp
rectangle "Proveedor Notificaciones" as Noti

Cliente --> [SPA Web]
Cliente --> [App Mobile]
[SPA Web] --> Core
[App Mobile] --> Core
[SPA Web] --> Comp
[App Mobile] --> Comp
[SPA Web] --> Noti

@enduml

```
![Diagrama de Contexto](./DiagramaContexto.png)

### 2. Diagrama de Contenedores

```plantuml
@startuml
node "Cloud" {
  [API Gateway]
  [BFF]
  [Microservices]
  [DB]
  [Cache Redis]
  [Kafka]
}

[SPA] --> [API Gateway]
[Mobile] --> [API Gateway]
[API Gateway] --> [BFF]
[BFF] --> [Microservices]
[Microservices] --> [DB]
[Microservices] --> [Kafka]
@enduml
```
![Diagrama de Contenedores](./DiagramaContenedores.png)


### 3. Diagrama de Componentes
```plantuml
@startuml
package "Transaction Service" {
  [Controller]
  [Use Case]
  [Repository]
  [External Adapter]
}

[Controller] --> [Use Case]
[Use Case] --> [Repository]
[Use Case] --> [External Adapter]
@enduml

```
![Diagrama de Componentes](./DiagramaComponentes.png)

## Consecuencias

### Ventajas
- Arquitectura escalable y desacoplada
- Alta disponibilidad y resiliencia
- Cumplimiento normativo
- Trazabilidad completa
- Integración flexible con sistemas externos
### Riesgos
- Complejidad operativa de microservicios
- Latencia en integraciones externas
- Gestión de consistencia distribuida
- Costos en infraestructura cloud
### Consideraciones Finales
- Implementar observabilidad (logs, métricas, trazas)
- Uso de CI/CD para despliegues automatizados
- Pruebas de resiliencia (chaos engineering)
- Estrategias de versionado de APIs
- Gobierno de APIs
