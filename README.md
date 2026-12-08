# Carteles de encomiendas — Citek

Aplicación web desarrollada con **Google Apps Script** para generar carteles de encomiendas y carteles de pallets para ventas mayoristas. Utiliza Google Sheets como base de clientes del modo de encomiendas.

> **Estado:** implementación funcional en el repositorio; todavía no debe considerarse una versión validada para producción. Faltan pruebas con la hoja real, verificación del acceso y despliegue actualizado, y pruebas de impresión física desde Chrome. Consultar [el contexto de sesión](docs/CONTEXTO_DE_SESION.md) y el [plan de pruebas](docs/PLAN_DE_PRUEBAS.md).

## Funcionalidades

La aplicación tiene dos modos independientes, accesibles desde el botón del encabezado.

### 1. Encomiendas

- Búsqueda de clientes por cuenta, razón social o nombre fantasía, con autocompletado.
- Lectura de clientes desde la pestaña `Hoja2` de Google Sheets.
- Edición temporal de los datos del envío, sin modificar el registro original.
- Ingreso manual de clientes para un envío.
- Alta explícita de clientes nuevos mediante «+ Nuevo cliente». Es la única operación que escribe en `Hoja2`: agrega una fila al final; no modifica ni elimina filas existentes.
- Cantidad de cajas entre 1 y 999 y agrupación de 1, 2 o 3 cajas por bulto.
- Cartel único en recuadros: nombre fantasía como elemento principal, razón social, dirección, teléfono, departamento, numeración y remitente.
- «FACTURA EN CAJA» opcional, solo en el primer bulto.
- Condición especial opcional, repetida en todos los bultos.
- Logo de CITEK como marca de agua fija.
- Impresión A4 vertical: dos carteles por hoja.
- Modo FRÁGIL: un cartel por hoja A4 apaisada, con leyendas laterales.
- Generación de PNG del primer bulto y copia al portapapeles. En FRÁGIL se genera la hoja apaisada completa.

### 2. Venta mayorista

Modo separado del flujo de encomiendas. **No lee ni escribe en Google Sheets** y no utiliza la pestaña `Hoja2`.

- Clientes predefinidos: DISCO, DEVOTO, TA-TA SA y HENDERSON; también permite ingresar un nombre manual.
- Carga de cantidades totales por modelo: `60x44 BLANCO`, `60x44 VERDE`, `60x30`, `Film 500` y `Film 350`.
- Armado automático de pallets según los límites y reglas de cada cliente.
- Resumen y detalle de la distribución calculada.
- Fecha de entrega impresa como día, mes y año.
- Un cartel por pallet, en una hoja A4 vertical.
- Advertencia cuando la cantidad supera los tres pallets por viaje; la advertencia no bloquea la generación.

Los límites, las reglas de mezcla y las decisiones todavía pendientes de confirmar están documentados en la sección 15.11 de la [especificación funcional](docs/ESPECIFICACION_FUNCIONAL.md).

## Plataforma y tecnologías

- Google Apps Script, runtime V8.
- Google Sheets.
- HTML, CSS y JavaScript sin framework.
- Pruebas de interfaz e impresión mediante Playwright y Chromium sin interfaz.
- Verificación de páginas y orientación de PDF mediante Python y `pypdf`.

## Estructura del repositorio

```text
.
├── README.md
├── .gitignore
├── docs/
│   ├── ESPECIFICACION_FUNCIONAL.md
│   ├── ARQUITECTURA_Y_PLAN.md
│   ├── CONTEXTO_DE_SESION.md
│   ├── PLAN_DE_PRUEBAS.md
│   └── referencias/
│       ├── logos
│       └── capturas de referencia visual
├── gas/
│   ├── appsscript.json
│   ├── Code.gs
│   ├── Index.html
│   ├── Styles.html
│   └── JavaScript.html
└── tools/
    └── pruebas/
        ├── casos.json
        ├── casos_mayorista.json
        ├── construir_pagina.py
        ├── ejecutar_pruebas.mjs
        ├── verificar_pdf.py
        ├── package.json
        └── package-lock.json
```

### Responsabilidad de los archivos principales

| Archivo | Responsabilidad |
|---|---|
| `gas/Code.gs` | Servidor Apps Script: lectura de `Hoja2` y alta explícita de clientes. |
| `gas/Index.html` | Estructura de la interfaz y elementos compartidos por ambos modos. |
| `gas/Styles.html` | Estilos de pantalla, carteles, marca de agua, FRÁGIL y reglas de impresión. |
| `gas/JavaScript.html` | Estado de la interfaz, validaciones, generación de carteles, PNG y reglas de venta mayorista. |
| `gas/appsscript.json` | Configuración del proyecto Apps Script, permisos y acceso de la Web App. |
| `tools/pruebas/` | Casos y herramientas para pruebas locales en Chromium. |

## Datos de Google Sheets

El modo de encomiendas utiliza una planilla existente con una pestaña llamada **`Hoja2`**.

- Fila 1: encabezados.
- Desde la fila 2: registros de clientes.
- Columnas A:G, en este orden:

| Columna | Encabezado | Campo |
|---|---|---|
| A | Cuenta | Cuenta del cliente |
| B | Razon Social | Razón social |
| C | Nombre fantasia | Nombre fantasía |
| D | Direccion | Dirección |
| E | Telefono | Teléfono |
| F | Departamento | Departamento |
| G | Condiciones Especiales | Condición sugerida |

Los encabezados deben coincidir con los definidos en `gas/Code.gs`. La aplicación lee los valores visibles de la hoja. La única escritura prevista es el alta explícita de un cliente nuevo, que agrega una fila al final.

**Configuración obligatoria:** definir la propiedad de script `SHEET_ID` con el ID de la planilla de Google Sheets. No colocar ese ID ni credenciales privadas en el código fuente.

## Instalación y publicación en Google Apps Script

El repositorio contiene los archivos fuente, pero no incluye una copia de la planilla ni un despliegue publicado.

1. Crear o abrir un proyecto de Google Apps Script.
2. Incorporar los archivos de la carpeta `gas/` respetando sus nombres:
   - `Code.gs`
   - `Index.html`
   - `Styles.html`
   - `JavaScript.html`
3. Activar la visualización del manifiesto `appsscript.json` en la configuración del proyecto y trasladar su configuración al proyecto.
4. En **Configuración del proyecto → Propiedades del script**, crear `SHEET_ID` con el ID de la planilla que contiene `Hoja2`.
5. Dar a la cuenta que ejecutará la aplicación los permisos necesarios sobre esa planilla.
6. Guardar y realizar un despliegue como **Aplicación web**.
7. Autorizar los permisos solicitados y probar primero la lectura de clientes y el alta en una copia de la planilla.
8. Después de cada actualización del código, crear una nueva versión del despliegue y comprobar el enlace publicado.

### Acceso

El manifiesto actual configura la Web App para ejecutarse como el usuario que despliega y limita el acceso a **MYSELF** (la cuenta propietaria). Esto no habilita automáticamente a otros usuarios de Google. Si se necesita acceso desde cuentas distintas, hay que revisar y definir expresamente la política de acceso antes de cambiar esa configuración.

No habilitar «cualquiera» ni «cualquiera con el enlace» sin una decisión explícita y una evaluación de seguridad.

## Pruebas locales

Las pruebas locales construyen una página HTML con los archivos de `gas/` y un sustituto simulado de `google.script.run`. Por eso permiten probar la interfaz, las reglas y la salida PDF en Chromium, pero **no prueban la conexión real con Apps Script, la autenticación ni la integridad de una hoja de cálculo real**.

Requisitos: Node.js, npm y Python 3.

Desde la carpeta del repositorio:

```bash
cd tools/pruebas
npm ci
python3 construir_pagina.py
node ejecutar_pruebas.mjs
python3 -m pip install pypdf
python3 verificar_pdf.py
```

- `casos.json`: escenarios del modo de encomiendas.
- `casos_mayorista.json`: escenarios del modo de venta mayorista.
- `ejecutar_pruebas.mjs`: ejecuta los casos en Chromium, revisa desbordamientos, registra tamaños y genera capturas PNG y PDF en `tools/pruebas/salida/`.
- `verificar_pdf.py`: comprueba la cantidad de páginas y la orientación de los PDF generados.
- `window.autopruebas()`: ejecuta las pruebas unitarias incluidas en el JavaScript.

**Importante:** el ejecutor de Playwright informa los resultados en la consola; no convierte actualmente todos los avisos de desbordamiento o errores de página en un fallo automático del proceso. Hay que revisar los resultados y las capturas. La verificación PDF comprueba páginas y orientación, no sustituye una inspección visual.

Para probar la integración real, utilizar primero una copia de la planilla. Verificar lectura, alta de clientes, duplicados, concurrencia y conservación de datos antes de utilizar la base operativa.

## Impresión

Configurar el diálogo de impresión de Chrome según el modo:

| Modo | Papel y orientación | Distribución |
|---|---|---|
| Encomiendas normal | A4 vertical | Dos carteles por hoja |
| Encomiendas FRÁGIL | A4 apaisada | Un cartel por hoja |
| Venta mayorista | A4 vertical | Un pallet por hoja |

Como punto de partida: escala 100 %, márgenes «Ninguno» y encabezados/pies del navegador desactivados. En encomiendas, activar «Gráficos de fondo» para conservar los elementos de color. Comprobar siempre la vista previa del diálogo antes de imprimir.

Las pruebas automatizadas en Chromium no reemplazan la impresión física desde Chrome en las impresoras de uso.

## Pendientes antes de considerar la aplicación lista para producción

- Probar la lectura y el alta de clientes con una copia de la planilla real, incluida la columna G y los casos de cuentas duplicadas.
- Verificar el tratamiento de entradas que comienzan con `=` en una hoja real; el formato de celda como texto debe comprobarse también a nivel de fórmula almacenada.
- Probar acceso y autorización desde las PC y cuentas que realmente utilizarán la aplicación.
- Actualizar el despliegue de Apps Script y probar la versión publicada.
- Imprimir carteles normales, FRÁGIL, marca de agua y venta mayorista desde Chrome; revisar márgenes, recortes, orientación y legibilidad.
- Confirmar las decisiones de venta mayorista que la especificación 15.11 identifica como pendientes.
- Revisar el comportamiento cuando un texto no cabe ni siquiera con el tamaño mínimo: actualmente se muestra una advertencia, pero la generación no se bloquea automáticamente.

El estado detallado y la lista de aceptación están en [docs/PLAN_DE_PRUEBAS.md](docs/PLAN_DE_PRUEBAS.md).

## Documentación

- [Especificación funcional](docs/ESPECIFICACION_FUNCIONAL.md): alcance, reglas de negocio, datos y decisiones aprobadas o pendientes.
- [Arquitectura y plan de desarrollo](docs/ARQUITECTURA_Y_PLAN.md): estructura técnica, responsabilidades y metodología.
- [Contexto de sesión](docs/CONTEXTO_DE_SESION.md): estado de trabajo y cómo retomarlo.
- [Plan de pruebas](docs/PLAN_DE_PRUEBAS.md): escenarios, resultados registrados y pendientes de aceptación.

## Seguridad y control de versiones

- No subir tokens de GitHub, contraseñas, claves, archivos de autenticación ni credenciales.
- No versionar `.clasprc.json`, `.clasp.json`, archivos `.env` ni exportaciones de datos reales.
- `.gitignore` excluye credenciales locales, dependencias, archivos generados y exportaciones de clientes.
- Trabajar en ramas para los cambios funcionales y revisar el diff antes de integrarlo en `main`.
- La documentación funcional debe actualizarse junto con los cambios aprobados de comportamiento.
