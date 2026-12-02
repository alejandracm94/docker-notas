\# Changelog



Cambios importantes del proyecto docker-notas. Formato basado en Keep a Changelog y versionado semántico (MAJOR.MINOR.PATCH).



\## \[3.0.0] - 2026-12-02

Entrega final: integración continua completa con Jenkins y dos servicios en la nube.



\### Agregado

\- Imagen propia de la base de datos (`db/Dockerfile` e `init.sql`), construida en el pipeline (1c00e68).

\- Etiquetado de las imágenes con el número de build y el commit (1c00e68).

\- GitHub Actions construye las dos imágenes, las etiqueta y ejecuta la prueba de integración en cada push a `main` y en cada pull request (c65eeb5, PR #1).

\- CircleCI como segundo servicio de CI en la nube (89622ad, 06f23fa).

\- Publicación de las imágenes `notas-app` y `notas-db` en Docker Hub desde CircleCI (5c42443, PR #3).

\- CHANGELOG y versiones etiquetadas en GitHub.



\### Corregido

\- Build fallido a propósito en GitHub Actions por un nombre de contenedor incorrecto, y su corrección (c994c8c, d24c17c, PR #2).

\- Build fallido a propósito en CircleCI por el mismo motivo, y su corrección (7fa64e8, 5e2591e).



\## \[2.0.0] - 2026-11-17

Entrega 2: integración continua con Jenkins.



\### Agregado

\- Dockerfile de Jenkins y Jenkinsfile con las etapas Checkout, Preparar configuración, Build y Test, con disparo automático por `pollSCM` (addbd24).

\- Prueba de integración `tests/test\_integration.py` (addbd24).

\- README con la documentación del pipeline de Jenkins (3f5e620).



\### Corregido

\- Build #4 en rojo por un nombre de servicio incorrecto en la prueba, y su corrección en el build #5 (7863f6b, 14a8037).



\## \[1.0.0] - 2026-11-09

Entrega 1: contenedores.



\### Agregado

\- API de notas con Flask y su Dockerfile (f1b7f82).

\- `docker-compose` con los servicios `app` y `db` (f304efd).

\- `.env.example` y `.gitignore` (8b77c3f).

\- Workflow de GitHub Actions para construir las imágenes (6ed692d).

\- README con instrucciones (80976ac).

