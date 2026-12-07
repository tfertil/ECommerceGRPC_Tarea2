# Bitácora del workflow de Pagos

## 1. El primer despliegue falla al descargar `:estable`

El job `desplegar` terminó con código 1 en **Levantar la versión estable**. Docker informó que no encontró `ghcr.io/tfertil/pagos-grpc:estable`.

```text
Error response from daemon: failed to resolve reference "ghcr.io/tfertil/pagos-grpc:estable": ghcr.io/tfertil/pagos-grpc:estable: not found
```

La etiqueta `:estable` se publica al final del primer Blue-Green exitoso. El workflow ya contemplaba que pudiera faltar, pero solo reconocía mensajes con `manifest unknown` o con `manifest` seguido de `not found`. El mensaje de esta ejecución terminaba con la referencia de la imagen y `not found`, por lo que el paso devolvió el código 1 de Docker y GitHub omitió los pasos siguientes del job.

Se ajustó [el workflow](.github/workflows/pagos.yml) para reconocer también el mensaje que termina con la referencia exacta de `:estable` seguida de `not found`. En ese caso imprime el aviso de primer despliegue y termina ese paso con `exit 0`. Los demás fallos de descarga, como un error explícito de autorización, conservan el código de salida de Docker.

### Cómo verificarlo en GitHub

1. Publica el cambio y ejecuta **Actions → pagos → Run workflow** desde la rama que lo contiene. Deja `salud_rota` desactivado y `tasa_fallas` en `0`.
2. Si `:estable` todavía no existe, comprueba que **Levantar la versión estable** registre `Primer despliegue: todavía no existe la etiqueta estable.` y termine correctamente.
3. Comprueba que Blue-Green y **Promover la versión a estable** terminen correctamente. La siguiente ejecución debe poder descargar y levantar la etiqueta `:estable`.
