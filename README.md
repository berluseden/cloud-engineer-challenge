# Reto Técnico Ingeniero Cloud

Resolución del reto: teoría, caso práctico y diseño de arquitectura en Azure.

## Contenido

- **Respuestas teóricas**: nube, seguridad, IaC, métricas y Docker.
- **Caso práctico**: arquitectura para Frontend, Backend, Base de datos y Almacenamiento.
- **Diagrama de arquitectura** y documento PDF del entregable.

## Arquitectura (Azure)

- **Front Door** (WAF/CDN) + **Static Web Apps** (frontend estático).
- **App Service** (backend, autoscaling) con VNet Integration y Managed Identity.
- **Azure SQL Database** y **Blob Storage** vía Private Endpoints.
- **Key Vault** (secretos/llaves) · **DDoS Protection** · **Azure Monitor** / **App Insights**.

## Estructura del repositorio

```
.
├─ README.md
├─ docs/
│  ├─ Devsu - Ejercicio Práctico.pdf
│  └─ arquitectura-azure.png
```

## Cómo ver el entregable

📄 **Abrir el PDF**: Revisar el archivo `docs/Devsu - Ejercicio Práctico.pdf`

🖼️ **(Opcional)**: Ver el diagrama de arquitectura en `docs/arquitectura-azure.png`
