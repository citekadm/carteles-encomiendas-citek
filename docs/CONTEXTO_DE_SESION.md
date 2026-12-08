# Contexto de sesión y próximos pasos

**Proyecto:** Carteles de encomiendas — Citek  
**Última actualización:** 2026-12-08  
**Rama de referencia:** `main`  
**Último commit conocido de `main`:** `cdb7082d1aaf31ad51aba110119b65f20d2069e1` — actualización del README.  
**Para qué sirve este documento:** permitir que una nueva sesión retome el proyecto con el estado correcto, sin repetir decisiones ni confundir ramas antiguas con trabajo pendiente.

## 1. Instrucciones de trabajo y límites

- El usuario quiere que ChatGPT actúe como revisor técnico: analizar el repositorio, revisar diffs, detectar riesgos y preparar prompts precisos para Claude.
- **Claude es el único agente autorizado por el usuario para modificar código.** ChatGPT puede revisar el código, pero no debe editar `.gs`, `.html`, CSS, JavaScript, pruebas ni configuraciones.
- ChatGPT puede actualizar documentación Markdown (`.md`) cuando el usuario lo solicite expresamente.
- No modificar archivos distintos de los autorizados ni aprovechar una tarea documental para cambiar comportamiento.
- Antes de cualquier revisión, consultar el estado actual de GitHub; el usuario puede actualizar el repositorio desde GitHub o mediante Claude.
- Los cambios funcionales deben mantener alineados código, especificación funcional y plan de pruebas. Si hay contradicciones o decisiones de negocio sin confirmar, preguntar antes de implementarlas.
- El usuario prefiere dividir el trabajo de Claude en etapas pequeñas, con revisión entre etapas.
- No afirmar que se ejecutaron pruebas dinámicas si solo se realizó lectura estática. Distinguir claramente entre pruebas automatizadas locales, inspección estática e integración/impresión real.

## 2. Estado actual del repositorio

Repositorio: [`citekadm/carteles-encomiendas-citek`](https://github.com/citekadm/carteles-encomiendas-citek).

- El modo **Venta mayorista ya está integrado en `main`** mediante el PR #14, integrado el 2026-12-07. No debe describirse como una rama pendiente de integrar.
- El README fue actualizado en `main` el 2026-12-08. El commit más reciente conocido es `cdb7082d1aaf31ad51aba110119b65f20d2069e1`, con mensaje `Documenta el estado actual, instalación, pruebas y límites del proyecto`.
- La actualización del README fue exclusivamente documental: no modificó código ni otros archivos.
- En la revisión de ramas realizada el 2026-12-08, las ramas antiguas consultadas estaban detrás de `main` y no tenían commits exclusivos pendientes de integrar; `venta-mayorista` estaba un commit atrás. No se requiere integrar esas ramas antiguas por el solo hecho de que existan.
- Antes de reutilizar una rama, comprobar nuevamente su estado y compararla con `main`; no asumir que el estado histórico sigue vigente.
- El repositorio contiene el código fuente, pero eso no demuestra que el despliegue publicado de Apps Script esté actualizado.

### Referencias principales

- [README](../README.md): descripción, instalación, configuración, pruebas y límites conocidos.
- [Especificación funcional](ESPECIFICACION_FUNCIONAL.md): reglas aprobadas y decisiones pendientes; revisar especialmente 4.1, 7.1, 10 y 15.11.
- [Arquitectura y plan](ARQUITECTURA_Y_PLAN.md).
- [Plan de pruebas](PLAN_DE_PRUEBAS.md): escenarios automatizados y aceptación pendiente.

## 3. Producto implementado

La aplicación tiene dos modos independientes.

### 3.1 Encomiendas

- Clientes leídos desde `Hoja2`, columnas A:G: Cuenta, Razón Social, Nombre fantasía, Dirección, Teléfono, Departamento y Condiciones Especiales.
- Búsqueda/autocompletado de clientes; edición temporal de datos para el envío.
- El alta explícita mediante «+ Nuevo cliente» es la operación prevista para agregar un registro al final de `Hoja2`; no debe modificar ni eliminar clientes existentes.
- Cantidad de cajas de 1 a 999; agrupación de 1, 2 o 3 cajas por bulto.
- Nombre fantasía como dato visual principal, razón social secundaria.
- «FACTURA EN CAJA» opcional y solo en el primer bulto; condición especial opcional en todos los bultos.
- Cartel normal: A4 vertical, dos carteles por hoja.
- FRÁGIL: un cartel por hoja A4 apaisada, con leyendas laterales.
- Logo CITEK como marca de agua fija en el cartel.
- Generación de PNG del primer bulto/hoja y copia al portapapeles.

### 3.2 Venta mayorista

- Modo independiente: no lee ni escribe en Google Sheets y no utiliza `Hoja2`.
- Clientes fijos DISCO, DEVOTO, TA-TA SA y HENDERSON, más opción de nombre manual.
- Modelos: `60x44 BLANCO`, `60x44 VERDE`, `60x30`, `Film 500` y `Film 350`.
- El usuario carga cantidades totales; el sistema arma automáticamente los pallets y distribuye los modelos conforme a las reglas por cliente.
- Un cartel por pallet en una hoja A4 vertical, con formato de grilla basado en la muestra de Devoto.
- Más de tres pallets por viaje genera advertencia, pero no bloquea la generación.
- Máximo técnico actual: 99 pallets por envío; por encima no se genera.

La descripción detallada del formato y las reglas implementadas está en la sección 15.11 de la especificación funcional. Las pruebas de este modo están en la sección 16 del plan de pruebas.

## 4. Decisiones de venta mayorista: separar lo aprobado de lo pendiente

### Reglas confirmadas por el usuario

- Máximo por pallet de cajas: DISCO/DEVOTO 84; TA-TA SA/HENDERSON 100.
- Film: TA-TA SA y HENDERSON 42 por pallet.
- HENDERSON puede mezclar modelos de cajas hasta el máximo del pallet.
- HENDERSON puede juntar cajas y film en un pallet cuando no supera 24 cajas de etiquetas y 18 de film.
- Los demás clientes no mezclan cajas con film.
- Se cargan cantidades totales y el sistema arma los pallets automáticamente.
- Un viaje admite tres pallets; superar ese número solo advierte, no bloquea.

### Decisiones aún no confirmadas o provisionales

Consultar la sección 15.11 antes de cambiar estas reglas:

1. Si DISCO y DEVOTO mantienen el máximo de 18 unidades de film o deben pasar a 42.
2. Si Film 500 y Film 350 pueden mezclarse entre sí en HENDERSON hasta 42 en total.
3. Regla del cliente manual: actualmente se trata como los demás clientes, con un modelo por pallet, 100 para cajas y 42 para film; esos valores son provisionales.
4. Forma de repartir: llenar cada pallet hasta el máximo y dejar el resto en el último, en lugar de repartir cantidades parejas.
5. Mantener el límite técnico de 99 pallets por envío.
6. Si los pallets mixtos de HENDERSON se forman solo con los restos de cajas y film, sin reorganizar pallets ya completos.
7. Detalles visuales todavía sujetos a validación: proporciones de filas, tamaños y duración/ubicación de la animación de cambio de modo.

No presentar estas decisiones como aprobadas ni modificar las reglas sin confirmación del usuario.

## 5. Auditoría estática: riesgos conocidos que requieren atención

Los siguientes puntos surgieron de la revisión estática anterior. No deben describirse como fallos reproducidos en producción:

1. **Ajuste de texto e impresión:** cuando un texto no cabe ni siquiera con el tamaño mínimo, se muestra una advertencia, pero la generación no queda bloqueada automáticamente. Recomendación técnica: impedir la impresión de carteles que no superen la validación de ajuste, con un mensaje claro que identifique el campo/bulto afectado.
2. **Integridad de Google Sheets:** el alta de clientes aplica formato de texto antes de guardar, pero no se verificó en una hoja real el comportamiento de entradas que comienzan con `=`. Probar en una copia de la planilla y revisar tanto valores como fórmulas almacenadas (`getValues()` y `getFormulas()`).
3. **Pruebas locales:** el ejecutor Playwright informa resultados y posibles desbordamientos, pero no convierte todos los avisos en un código de salida fallido. La inspección de consola y capturas sigue siendo necesaria.
4. **Verificación PDF:** el script comprueba cantidad de páginas y orientación; no sustituye una inspección visual del contenido.
5. **Entorno simulado:** las pruebas locales usan un sustituto de `google.script.run`; no validan autenticación, permisos, Apps Script real ni integridad de una hoja de cálculo operativa.
6. **Acceso:** el manifiesto actual configura `executeAs: USER_DEPLOYING` y `access: MYSELF`. Esto limita el acceso a la cuenta propietaria. Cualquier ampliación debe ser una decisión explícita de seguridad.
7. **Impresión física:** no hay evidencia de validación completa en las impresoras y equipos reales de la oficina.

## 6. Próximos pasos recomendados

Orden sugerido; no ejecutar cambios de código sin que Claude los implemente y el usuario los autorice:

1. Revisar con el usuario qué decisiones de la sección 15.11 siguen pendientes y cerrar las reglas mayoristas que afecten el comportamiento.
2. Preparar un prompt para Claude que trate el bloqueo de impresión ante desbordamiento, con criterios de aceptación y pruebas de regresión para ambos modos.
3. Diseñar y ejecutar una prueba controlada de alta de clientes en una copia de `Hoja2`, incluyendo valores que comienzan con `=`, duplicados y preservación de datos existentes.
4. Completar pruebas en Apps Script real: lectura, alta, autorización, acceso desde las cuentas previstas y concurrencia.
5. Actualizar el despliegue de Apps Script desde los archivos vigentes de `gas/` y verificar el enlace publicado.
6. Hacer pruebas físicas desde Chrome: encomiendas normales, FRÁGIL, marca de agua y venta mayorista. Verificar orientación, escala, márgenes, recortes, legibilidad y cantidad de hojas.
7. Si hay cambios funcionales, actualizar especificación y plan de pruebas junto con el código, y revisar el diff antes de integrar.

## 7. Pruebas locales

Desde la carpeta del repositorio:

```bash
cd tools/pruebas
npm ci
python3 construir_pagina.py
node ejecutar_pruebas.mjs
python3 -m pip install pypdf
python3 verificar_pdf.py
```

- `casos.json`: escenarios de encomiendas.
- `casos_mayorista.json`: escenarios de venta mayorista.
- `ejecutar_pruebas.mjs`: ejecuta escenarios en Chromium y genera capturas/PDF en `tools/pruebas/salida/`.
- `verificar_pdf.py`: comprueba cantidad de páginas y orientación.
- `window.autopruebas()`: ejecuta autopruebas de lógica disponibles en el JavaScript.

Revisar siempre los resultados, la consola y las capturas. Estas pruebas no sustituyen la integración real con Google Apps Script ni la impresión física desde Chrome.

## 8. Seguridad y credenciales

- No pegar tokens de GitHub, contraseñas, claves ni credenciales en el chat, prompts, issues o archivos del repositorio.
- Si un token se expone accidentalmente, revocarlo inmediatamente en GitHub y generar otro solo si es necesario; no reutilizar el token expuesto.
- No subir `.clasprc.json`, `.clasp.json`, archivos `.env`, credenciales ni exportaciones de clientes.
- No almacenar secretos en el código fuente ni en documentación.
- Usar la conexión GitHub autorizada cuando esté disponible; no pedir al usuario que comparta tokens en texto.

## 9. Mapa rápido del código

| Archivo | Responsabilidad |
|---|---|
| `gas/Code.gs` | Servidor Apps Script: lectura de clientes y alta explícita en `Hoja2`. |
| `gas/Index.html` | Estructura de interfaz compartida por ambos modos. |
| `gas/Styles.html` | Estilos de pantalla, carteles, marca de agua y reglas de impresión. |
| `gas/JavaScript.html` | Estado de interfaz, validaciones, generación de carteles, PNG y reglas de venta mayorista. |
| `gas/appsscript.json` | Manifiesto, permisos y política de acceso de la Web App. |
| `tools/pruebas/` | Casos y herramientas de pruebas locales en Chromium. |

---

**Regla para la próxima sesión:** empezar verificando el `main` actual y leyendo este documento, el README, la especificación y el plan de pruebas. El estado de este archivo es una guía de continuidad, no reemplaza la comprobación del repositorio en el momento de retomar el trabajo.
