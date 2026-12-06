# OttNAV - actualizaciones

Este repositorio solo contiene lo necesario para actualizar la app: no incluye codigo fuente.

- `update.json`: version disponible (la app lo consulta al arrancar).
- [Releases](../../releases): APK firmados de cada version.

La app compara el `versionCode` de `update.json` con el instalado y ofrece actualizar si es mayor.
