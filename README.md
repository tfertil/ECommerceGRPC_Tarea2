# ECommerceGRPC · repositorio base del curso (Asincrónico 3 y Clase 5)

Microservicios Resilientes con .NET Core y AWS, Nivel 2 (CPIC, 2026). Es el sistema de la Clase 4 ya resuelto: gateway REST con JWT, servicios gRPC, mensajería con SNS y SQS (LocalStack), Polly y la saga del pedido.

## Qué hace el workflow

`.github/workflows/build.yml` corre en cada `push`: restaura, compila la solución y ejecuta `dotnet test` sobre `Pruebas/`.

| Prueba | Qué comprueba | Necesita el secreto |
|---|---|---|
| `Un_servicio_caido_recibe_un_intento_y_tres_reintentos` | El reintento de Polly del gateway | No |
| `Despues_de_varios_fallos_el_circuito_se_abre_y_falla_sin_llamar` | El circuit breaker del gateway | No |
| `El_gateway_firma_y_valida_un_token_con_el_secreto_JWT_CLAVE` | Que el token se firma con la clave del secreto | **Sí: `JWT_CLAVE`, 32 caracteres o más** |

Sin el secreto, el workflow queda en rojo con el mensaje `Falta el secreto JWT_CLAVE`. Los pasos para su fork están en la guía del Asincrónico 3, en Classroom.

## Probar en su máquina

```powershell
$env:JWT_CLAVE = "una-clave-local-de-32-caracteres-o-mas"
dotnet test Pruebas/ECommerceGRPC.Pruebas.csproj
```

Para levantar todo el sistema: en `Infrastructure`, `docker compose up -d --build`. Las claves de `appsettings.json` y de `docker-compose.yml` son de desarrollo local: nunca las use fuera de su máquina.

## Clase 5 · Pipeline de Pagos y despliegue Blue-Green

| Archivo | Qué hace |
|---|---|
| `.github/workflows/pagos.yml` | Pipeline de Pagos: prueba, publica la imagen en `ghcr.io/<usuario>/pagos-grpc`, hace el smoke test de la imagen y abre un issue de alerta si algo falla |
| `Despliegue/Desplegar-BlueGreen.ps1` | Despliega una imagen en la copia inactiva (azul o verde), la prueba, cambia el tráfico y hace rollback si los errores pasan del 5 % |
| `Despliegue/Probar-Trafico.ps1` | Tráfico continuo por el enrutador: cuenta cuántas solicitudes fallan durante el cambio |
| `Despliegue/Revertir.ps1` | Rollback manual a la otra copia, si está sana |
| `Despliegue/Apagar-BlueGreen.ps1` | Apaga el enrutador, azul y verde |

```powershell
docker build -t ecommerce-grpc/pagos:v1 PaymentService.gRPC
.\Despliegue\Desplegar-BlueGreen.ps1 -Imagen ecommerce-grpc/pagos:v1
```

Puertos: enrutador 5004 (HTTP) y 7004 (gRPC) · azul 5014 · verde 5024.

## Tarea 2 Despliegue de pagos

### Integrantes

Víctor Hugo Ulloa Meléndez

### Diagramas

#### Jobs de GitHub Actions

```mermaid
flowchart LR
    pruebas["compilar-y-probar"] --> imagen["imagen · Publicar SHA y latest en GHCR"]
    imagen --> smoke["smoke-test · Comprobar salud y versión"]
    imagen --> desplegar["desplegar · Ejecutar Blue-Green y promover a estable"]
    smoke --> desplegar
    pruebas -.-> alerta["alerta · Abrir un issue si falla algún job"]
    imagen -.-> alerta
    smoke -.-> alerta
    desplegar -.-> alerta
```

Las flechas continuas muestran las dependencias de ejecución. Las punteadas muestran los jobs que pueden activar `alerta`.

#### Blue-Green con azul como versión activa inicial

```mermaid
flowchart TD
    cliente["Clientes"] --> nginx["Enrutador Nginx"]
    nginx -->|"Tráfico inicial y tras rollback"| azul["Azul · Versión estable"]
    nginx -->|"Todo el tráfico después del cambio"| verde["Verde · Versión nueva"]
    script["Script Blue-Green"] -->|"Arranca y prueba directamente"| verde
    verde --> salud{"¿Salud y versión correctas?"}
    salud -->|"No"| mantener["Mantener el tráfico en azul y fallar"]
    salud -->|"Sí"| cambio["Configurar Nginx para enviar el tráfico a verde"]
    cambio --> verificacion{"¿Pasan la prueba por Nginx y el umbral de errores?"}
    verificacion -->|"Sí"| exito["Mantener verde activo y promover la imagen a estable"]
    verificacion -->|"No"| rollback["Restaurar el tráfico a azul y fallar"]
```

El enrutador dirige todo el tráfico a un solo color a la vez. Si verde está activo al inicio de un despliegue posterior, azul recibe la versión nueva. Si es el primer despliegue y todavía no existe `:estable`, la versión nueva arranca en azul y aún no hay una versión anterior para restaurar.

### Etiquetas de la imagen en GHCR

Una etiqueta es un nombre que apunta a una imagen en el registro. Varias etiquetas pueden apuntar a la misma imagen.

| Etiqueta | Qué identifica | Cuándo se publica o actualiza |
| --- | --- | --- |
| SHA corto, como `:a1b2c3d` | La imagen publicada para ese commit. El smoke test y Blue-Green usan esta etiqueta para seleccionar la versión de la ejecución. | En el job `imagen`. |
| `:latest` | La última imagen publicada por el job `imagen`. | Al publicar la imagen, antes del smoke test y de Blue-Green. |
| `:estable` | La última imagen promovida tras un despliegue Blue-Green exitoso. La próxima ejecución la usa como punto de partida. | Al final de `desplegar`, si Blue-Green termina correctamente. |

Por ejemplo, si `:estable` apunta a `:a1b2c3d` y se publica `:e4f5a6b`, `:latest` pasa a apuntar a `:e4f5a6b`. Si la versión nueva falla el smoke test o Blue-Green, `:estable` sigue apuntando a `:a1b2c3d`. Si supera ambas validaciones, `:estable` pasa a apuntar a `:e4f5a6b`.

### Cómo funciona el Revertir

En un momento dado, solo una de las copias recibe tráfico desde el enrutador, ya sea la azul o la verde.

Esto se determina por el contenido del archivo de configuración.

El script simplemente retorna el tráfico a la otra copia: si está activa la blue, cambia a la verde, y si viceversa.

Esto, claro está, siempre y cuando la copia que se va a activar esté saludable.

### Enlaces a las evidencia

Evidencia 1: Push del paso 6 produce Primer Despliegue OK
[Paso Desplegar](https://github.com/tfertil/ECommerceGRPC_Tarea2/actions/runs/47720830907/job/146308491894)

Evidencia 2: Run workflow sin opciones produce dos despliegues en el Log
[Paso Desplegar](https://github.com/tfertil/ECommerceGRPC_Tarea2/actions/runs/47721536005/job/146310693294)

Evidencia 3: Run workflow con tasa_fallas = 0.4 produce Rollback automático
[Paso Desplegar](https://github.com/tfertil/ECommerceGRPC_Tarea2/actions/runs/47722100889/job/146312466396)

Evidencia 4: Run workflow con salud_rota marcado produce ❌ en smoke-test, ⌀ Desplegar no ejecuta
[Paso Smoke-Test](https://github.com/tfertil/ECommerceGRPC_Tarea2/actions/runs/47722813359/job/146314740892)

### Probar-Trafico

> .\Despliegue\Probar-Trafico.ps1

Trafico hacia http://localhost:5004/version durante 30 s (Ctrl+C para cortar)
responde azul v1
responde verde v2
Solicitudes: 259 . fallidas: 0 . azul v1: 95 . verde v2: 164

> .\Despliegue\Desplegar-BlueGreen.ps1

s1 -Imagen ecommerce-grpc/pagos :v2
== Despliegue Blue-Green de Pagos ==
Activo ahora: azul (v1) · la versión v2 se despliega en: verde
[1/6] Arranca verde con ecommerce-grpc/pagos :v2
[2/6] Salud de verde: /health = 200 en 1 s
[3/6] Smoke test sobre verde (puerto 5024): /version = v2
[4/6] Cambio del trafico: el enrutador ahora apunta a verde (nginx -s reload)
[5/6] Smoke test por el enrutador (puerto 5004): /version = v2
[6/6] Metricas con 40 solicitudes por el enrutador: 0 errores (0.0 %) . umbral 5 %
RESULTADO: DESPLIEGUE OK . activo = verde (v2) . azul (v1) queda encendido para revertir al instante

### Componentes para desplegar en AWS 

En un despliegue `Blue-Green` nativo de Amazon ECS, un `Application Load Balancer (ALB)` reemplaza a Nginx y dirige el tráfico de producción al grupo de destino azul o verde. Para el smoke test directo, ECS invoca una `función Lambda` que consulta `/health` y `/version` mediante una regla de prueba del ALB que apunta a verde mientras producción sigue en azul. La `ventana de métricas` corresponde al `bake time`, durante el cual ECS mantiene ambas versiones en ejecución y supervisa alarmas de `CloudWatch`, por ejemplo sobre la tasa de errores HTTP 5xx. Si una alarma se activa y el `rollback automático` está habilitado, ECS devuelve el tráfico de producción a la revisión azul. 

Referencias: 

	-	[Flujo Blue-Green de Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/blue-green-deployment-how-it-works.html)

	-	[Detección de fallos y rollback](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-failure-detection.html)
---

Elaborado por Jairo Alberto Zúñiga Gómez © 2026
