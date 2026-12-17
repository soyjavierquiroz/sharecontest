# Entrega ShareContest para JAKAWI

Candidata exclusivamente; sin despliegue. Fuente canónica existente: `soyjavierquiroz/sharecontest`; contrato `/api/v1/inspect` de la revisión base `5a36cb649cd24106bebccbec36a3da772794073c` conservado. Cliente cotejado: `soyjavierquiroz/jakawi-100` main `1539ae8d93ae5043e6305d53e7b40ebec08bc46e`, `app/app/Integrations/ShareContest/ShareContestClient.php`.

Compilación manual mediante workflow `ShareContest delivery`, solo runner GitHub alojado `ubuntu-24.04`, `linux/amd64`. PHP 8.4.26 y Composer 2.8.12 fijados por digest, Redis PHP 6.2.0 y composer.lock. APT usa repositorios Debian vigentes: receta repetible y entrega recuperable por digest, no se promete igualdad binaria entre reconstrucciones futuras. La imagen solo se publica tras comprobar requisitos y registro de rutas con red deshabilitada; no se ejecutan auditorías ni suites generales ni se usan datos reales. Imagen `ghcr.io/soyjavierquiroz/sharecontest:sha-<commit>`; el digest queda en el resumen del run y debe fijarse en la instalación futura. No ejecutar el Dockerfile antiguo ni scripts setup/seed/migrate durante arranque.

## Acuerdo de configuración pendiente de confirmación por Codex JAKAWI

- Backend JAKAWI: `SHARECONTEST_URL=https://sharecontest.kuruk.in` (sin `/api/v1` al final); `SHARECONTEST_TOKEN` igual al secreto de servidor `SHARECONTEST_API_TOKEN` de ShareContest. Provisionar un token dedicado por canal privado al corte; nunca en navegador/Git/issues. No se rota ni cambia ahora.
- Conservar URL pública o coordinar DNS/TLS al corte. Instancia independiente de Leadflow. PostgreSQL 15 y Redis dedicados, salida HTTPS hacia redes sociales; API sin conexiones a n8n u otras aplicaciones KURUKIN.
- JAKAWI envía URL, external_reference estable, campaign_reference y reglas. ShareContest responde data/validation/request_id; métricas ausentes permanecen null y validación incierta permanece review_required. `data_quality=none` ya se normaliza a unknown por el cliente existente. Fechas exactas del reto se comprueban en JAKAWI: ShareContest acepta límites de fecha Y-m-d.
- JAKAWI mantiene sus workers `social`/`social-interactive`; la inspección HTTP ShareContest es síncrona y no requiere activar el worker masivo ni scheduler de ShareContest. Esos procesos quedan opcionales, apagados por defecto.
- Preservar APP_KEY original, DB activa y storage útil; credenciales DB, ADMIN_PASSWORD y token fuera de Git. Redis conserva colas/TTL vigentes solo si se necesita reanudar trabajos; no resucitar caducados. No copiar logs, caches, imágenes viejas ni respaldos históricos. Usar inventario ya existente, sin nuevas exportaciones en esta preparación.
- La instancia actual no se activa ni se considera disponible por haber compilado la imagen. Disponibilidad real, transferencia consistente, migraciones incrementales necesarias y prueba del contrato con datos sintéticos aislados se coordinan en la fase autorizada de instalación; no sobre producción.

Codex JAKAWI debe confirmar URL objetivo, digest elegido, provisión privada del token y orden de habilitación de workers antes del despliegue. La compilación no constituye esa confirmación.
