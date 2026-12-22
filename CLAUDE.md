# Lineamientos del repositorio

Repositorio de contratos de Quipu: la especificación de la API del BFF (`openapi/bff.yaml`) y su versionado por tags.

- **Documentación:** se consulta y se mantiene en Confluence (sitio `tarimat-wasi`). No se crea documentación en este repositorio (ni `.md` ni `docs/`). Referenciar páginas por título, nunca por ruta de archivo.
- **Antes de cambiar el contrato:** leer "Perfil técnico de Quipu" (espacio Quipu) y las guías del espacio Yachay Wasi que ese perfil adopta.
- **Actividades:** toda tarea vive en Jira (proyecto `TAR`). Ramas, commits y PRs citan la clave (`TAR-12`).
- **Cambios incompatibles:** si oasdiff marca un cambio incompatible, poner la etiqueta `breaking-change` antes del push; relanzar el check no sirve.
- **Versionado:** un cambio publicado sale como tag nuevo. Los repos consumidores fijan el tag y el SHA-256 del `openapi/bff.yaml` servido por GitHub en ese tag, no el del archivo local.
- **Revisión y alineación:** ejecutar `/guidelines-review` antes de abrir un PR y `/docs-alignment` al cerrar una fase; commits, PRs y comentarios de revisión citan las reglas por su ID.
