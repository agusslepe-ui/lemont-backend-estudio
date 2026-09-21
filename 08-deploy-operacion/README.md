# 08 — Deploy y operación

El proyecto comenzó con ngrok para webhooks locales. DEC-016 formalizó staging, EasyPanel/VPS, Dockerfile con Node 22 y rollback.

Las variables reales viven en el entorno de despliegue; el repo conserva solo .env.example.

Un rollback responde qué hacer si una versión nueva falla.

Más tarde servidor HTTP y worker logístico se aislaron. No tienen la misma responsabilidad ni el mismo perfil de fallo.

## Ejercicio

¿Por qué un request del comprador no debería esperar indefinidamente a que un proveedor logístico complete trabajo externo?
