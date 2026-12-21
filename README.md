# Ordenix SAP — demo

**Ordenix SAP** es una prueba de concepto de una app de toma de pedidos para vendedores que trabajan con **SAP Business One**. Esta es una **demostración con datos ficticios**: se abre en el navegador y no se conecta a ningún SAP real.

**Probar la demo:** https://sebastianjsam.github.io/APP_SAP_VENTAS_DEMO/

Estoy buscando opiniones y nuevas ideas. Si la pruebas, cuéntame qué te pareció en [**Comentarios e ideas**](../../issues/new/choose) (hace falta una cuenta de GitHub).

## Cómo probarla desde el celular

1. Abre el enlace de arriba en el navegador del teléfono (Chrome, Safari, Edge o Firefox).
2. Toca **Entrar a la demo**. El usuario viene escrito (`vendedor01`).
3. Opcional, para usarla como una app:
   - **Android:** en la misma pantalla de entrada pulsa **Descargar Ordenix SAP (APK)** e instálalo. Android te pedirá permitir instalar desde el navegador (es normal con un archivo fuera de Play Store). También sirve *Añadir a la pantalla de inicio* desde Chrome.
   - **iPhone (Safari):** botón Compartir → *Añadir a inicio* (iOS no instala APK).

El APK es una versión de demostración sin firma de tienda. Para actualizarlo, desinstala la anterior antes de instalar la nueva.

La primera carga tarda unos segundos porque descarga la app completa. Funciona mejor en vertical, pero también se adapta a tablet y escritorio.

## Recorrido sugerido (5 minutos)

1. **Inicio:** mira los indicadores del mes y los módulos.
2. **Catálogo:** busca "aceite", cambia de bodega, activa *Con stock*. Toca un artículo para elegir **lote** y los campos adicionales.
3. Agrega varios artículos con **+ / −** y toca **Revisar pedido** en la barra inferior.
4. Elige un cliente, revisa la entrega y pulsa **Enviar a SAP** (se envía al simulador). También puedes **Cotizar**.
5. En **Pedidos** abre el pedido, cancélalo o repítelo. En **Cotizaciones** conviértela en pedido.
6. En **Clientes** y **Cobranza** mira el saldo y el cupo de cada cliente.
7. En **Más** cambia el modo **claro / oscuro** y la meta mensual.

Todo lo que hagas vive solo en tu navegador: al recargar la página, los datos vuelven al inicio (o usa *Restablecer datos de la demo* en **Más**).

## Qué me gustaría saber

- ¿Qué falta para que un vendedor la use todos los días?
- ¿Qué pantalla o paso te pareció lento, confuso o innecesario?
- ¿Qué haces hoy con SAP, Excel o WhatsApp que esta app debería resolver?
- ¿Qué información de un cliente o de un artículo necesitarías ver siempre?
- Si trabajas con SAP Business One: ¿qué campos propios (UDF) o procesos de tu empresa serían imprescindibles?

## Qué es y qué no es

| Es | No es |
|---|---|
| Una demo funcional con un SAP **simulado** dentro de la app | Una conexión a un SAP real |
| Pedidos, cotizaciones, clientes, cobranza y KPI de ejemplo | Un producto terminado |
| Una forma de probar el flujo desde el teléfono | Una app instalable desde una tienda |

Limitaciones conocidas: el botón del escáner aún no abre la cámara (hoy sirve un lector externo escribiendo el código); la cobranza usa saldo y cupo, todavía sin facturas vencidas; no funciona sin conexión.

## Privacidad

La demo no pide datos personales, no tiene cuentas ni envía lo que escribes a ningún servidor propio. La tipografía (Inter) y el motor gráfico de Flutter se descargan desde los servidores de Google, como en cualquier app web de Flutter, por lo que tu navegador se conecta a ellos.

## Tecnología

Flutter (web), Riverpod y un simulador del Service Layer de SAP Business One escrito en Dart. Este repositorio solo contiene la versión compilada de la demo; el código fuente es privado por ahora.
