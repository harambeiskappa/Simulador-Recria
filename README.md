# Simulador de Recría — Grupo PEGSA & BULL

App (PWA) para evaluar si conviene comprar un lote de terneros para **recría**, comparando el $/kg pagado contra el **precio de indiferencia** (punto de equilibrio).

Se muestran **dos indiferencias**:

- **Indiferencia (resultado económico = 0)** — la misma que usa el simulador de la empresa. Es el **máximo a pagar** sin perder plata y define el veredicto.
- **Indiferencia cubriendo el costo financiero** — el máximo a pagar para que, además, el capital rinda la tasa (TNA). Se muestra al lado, con su propio ✓/✗.

Si se carga un **objetivo de ganancia ($/cab)**, las dos indiferencias pasan a ser "resultado = objetivo".

- **Verde — Dentro de la indiferencia** = se pagó por debajo del precio de indiferencia.
- **Rojo — Por encima de la indiferencia** = se pagó por encima.

El criterio es **indiferencia**, NO un margen objetivo fijo.

Vive en: https://harambeiskappa.github.io/Simulador-Recria/

---

## Capturas

**Simulador** — datos del negocio, resultado (semáforo), indicadores y pizarra de referencia (capturas de versiones anteriores):

<img src="assets/completo1.jpeg" width="265" alt="Completo: datos del negocio"> <img src="assets/completo2.jpeg" width="265" alt="Completo: resultado e indicadores"> <img src="assets/completo3.jpeg" width="265" alt="Completo: indicadores y pizarra">

**Detalle del cálculo:**

<img src="assets/detalle.jpeg" width="300" alt="Detalle del cálculo">

**Mis lotes** — historial de compras evaluadas:

<img src="assets/mis-lotes.jpeg" width="300" alt="Mis lotes">

---

## A qué apunta

- **Uso desde el celular**: una sola pantalla con los datos del lote, el veredicto y la comparación con el mercado de hoy.
- Que **casi todo sea auto-actualizable** (precios de mercado) — objetivo en curso.
- Excel como backend de datos (registro, control por carga). Está en la carpeta del proyecto, no en este repo.

---

## Cómo funciona el modelo

Basado en la hoja **INVERNADA OK** de la planilla de referencia, con valores y estructura alineados al **simulador de recría del portal de la empresa** (v3.3).

**Indiferencia** = precio de compra que hace el resultado por cabeza = 0 (o el objetivo).

```
Resultado = (Venta neta − Compra neta) − Costos de producción [− Costo financiero]
```

### Campo por switches (clave del modelo)
Se elige el tipo de campo con tres botones:

- **Alquiler (campo de terceros)** — excluye a los otros dos. Costo = **75 kg de novillo por cabeza por año × $ novillo de arrendamiento**. No depende de la carga.
- **Verdeo de invierno** — USD/ha = (avión + centeno USD/kg × kg/ha + mantenimientos × (insecticida + fumigada)) × % a cargo de ganadería. Hoy **USD 75,06/ha**.
- **Alfalfa** — USD/ha/año = (siembra + semilla kg × USD/kg + fósforo kg × USD/tn) ÷ años de duración + mantenimientos × (insecticida + herbicida + fumigada). Hoy **USD 196,30/ha/año**.
- **Verdeo + alfalfa** se pueden combinar (el mantenimiento del verdeo no se suma dos veces).

```
campo de terceros: atot = 75 kg nov/cab/año × $ novillo ÷ 365 × días
campo propio:      atot = (55 kg nov/cab/año × $ novillo + USD/ha × dólar ÷ carga) ÷ 365 × días
```

**Tierra del campo propio**: **55 kg de novillo por cabeza por año** × $ novillo de arrendamiento (lo que se dejaría de cobrar si se alquilara), igual que el simulador de la empresa.

**Aumento diario**: **0,50 kg/día a pasto** (como el simulador de la empresa) y **0,65 kg/día los días suplementados**: suplementar engorda más rápido pero cuesta la ración. Los dos valores son editables.

**Carga** (solo campo propio): **3 cab/ha** por defecto, editable en el lote. Reparte la implantación y el mantenimiento de la hectárea; no afecta a la tierra ni al alquiler, que son por cabeza.

### Suplementación (solo con verdeo de invierno solo)
Switch **¿Suplementa?** + **días de suplementación** (0 = todo el ciclo). Ración al **% del consumo a voluntad** (default 100 %) con la dieta de 3 insumos (maíz, silo, núcleo), ponderados por receta y materia seca. **Maíz puesto y silo salen del maíz pizarra del día**: maíz puesto = pizarra − contraflete ($63.181) + flete 90 km ($20.942); silo = pizarra × 0,64. El núcleo se carga a mano.
```
costo dieta $/tonTC = Σ(precio × partes) / Σ(partes)
stot por cabeza = pesoProm × consumoTC/PV × %suplementación × días × (costo dieta/1000) × (1 + markup)
```

### Mortandad
**Mortandad mensual** × meses del ciclo, como **línea de costo**: peso promedio × % del ciclo × promedio de compra neta y venta neta (igual que el simulador de la empresa). Se elige el **campo**: la tasa real de los últimos 12 meses por sexo (foto al 16/12/2026: El Descanso, La Cucuca, El Coloradito; si el dato del sexo es dudoso usa el total del campo) o **Manual** (0,30 %/mes). Los campos sin dato confiable usan la manual. Los datos están en `MORT_CAMPOS` y se editan a mano si cambian.

### Escenarios
Pesimista / base / optimista moviendo solo el **aumento diario ±6,25 %** (a pasto y suplementando): días, resultado, resultado con costo financiero y las dos indiferencias.

### Capa comercial / impuestos / financiera
Comisiones (compra/venta), guías, fletes por km y kg/jaula, IVA, retención de ganancias (RG 830), costo financiero (tasa × días de financiamiento).

### Destinos y precio de salida
- **TRANSFERENCIA** (default): pasa al feedlot propio. Sin comisión, flete ni guías de venta.
- **INVERNADA**: venta a un tercero, con comisión, flete y guías.
- **Precio de salida**: por defecto la **pizarra por peso de salida y categoría**; se puede pisar a mano (precio de transferencia o de venta).

### Consolidado del grupo
Resultado de la ganadería + márgenes propios: comisión de compra, **comisión vendedor (2,5 %)**, comisión de venta, markup de suplementación, **margen sanidad (20 %)** y margen de fletes (20 %), escalados por el % de hacienda propia.

---

## Pizarra de precios (`precios.json`)

La app lee `precios.json` al abrir y actualiza la pizarra y los parámetros de mercado.

| Dato | Fuente | Auto |
|---|---|---|
| Terneros / terneras / vaquillonas (por rango de kg) | Entre Surcos y Corrales | sí (semanal) |
| Maíz | BCR Rosario | sí |
| Novillo gordo / arrendamiento | Mercado Agroganadero Cañuelas | sí |
| Tipo de cambio | Dólar mayorista | sí |
| Silo / núcleo / semilla | Proveedor | manual (no cotizan público) |

---

## La app (PWA)

- Hosteada en **GitHub Pages**, instalable en iPhone/Android (pantalla completa, offline).
- **Service worker v4 "red primero"** para el index → las actualizaciones entran solas al reabrir (no hace falta reinstalar).
- **Flujo de actualización**: editar archivos → **Commit + Push** (GitHub Desktop) → la app se actualiza sola.
- **Una sola pantalla** (desde v3.4): datos del lote, veredicto con las dos indiferencias, indicadores, escenarios, pizarra con el mercado de hoy (rango máx/mín) y, debajo, el desglose por cabeza con la composición de la venta y los valores de indiferencia (v3.6).
- Botón **Generar informe (PDF)**: arma un informe de una carilla con el estilo de la app y lo comparte como archivo.
- Botón **Guardar lote**: guarda la evaluación actual (categoría, peso, destino, pagado, indiferencia, veredicto, fecha) en el dispositivo (`localStorage`), con los valores congelados al momento.
- Pestañas: **Simulador**, **Detalle del cálculo** y **Mis lotes** (historial de lotes guardados en el dispositivo, con filtro buenas/malas y resumen). **Sensibilidad** muestra la indiferencia según carga × suplementación. (La vieja "Análisis de compras" con datos de prueba se reemplazó por "Mis lotes".)

---

## Instalar la app (iPhone, Android, PC)

Link para compartir: **https://harambeiskappa.github.io/Simulador-Recria/**

**iPhone (Safari)** — debe ser Safari, en Chrome no aparece la opción:
1. Abrí el link en Safari.
2. Tocá **Compartir** (el cuadrado con la flecha ↑).
3. **Agregar a pantalla de inicio** → **Agregar**.

**Android (Chrome):**
1. Abrí el link en Chrome.
2. Menú **⋮** → **Instalar app** (o **Agregar a pantalla de inicio**).

**Windows (Chrome o Edge):**
1. Abrí el link.
2. En la barra de direcciones, ícono **Instalar** (monitor con flecha ↓), o menú **⋮ → Apps/Aplicaciones → Instalar este sitio como app**.

**Mac:**
- **Safari**: menú **Archivo → Agregar al Dock**.
- **Chrome**: ícono **Instalar** en la barra de direcciones → **Instalar**.

Una vez instalada queda con ícono propio, abre en pantalla completa y funciona sin internet. Las actualizaciones entran solas al reabrir (gracias al service worker "red-primero").

---

## Archivos del repo

| Archivo | Qué es |
|---|---|
| `index.html` | La app completa (HTML + CSS + JS en un solo archivo). |
| `sw.js` | Service worker (caché offline + red-primero). |
| `manifest.json` | Manifiesto PWA (nombre, ícono, colores). |
| `icon-*.png`, `apple-touch-icon.png` | Íconos de la app (R con barra dorada + semáforo). |
| `precios.json` | Pizarra de precios editable que la app lee. |

---

## Parámetros: básicos vs avanzados

- **Básicos** (panel ⚙, a la vista): aumento diario a pasto y suplementando, mortandad mensual, sanidad, tasa, dólar, campo de terceros y tierra del campo propio (kg nov/cab/año) y $ novillo, carga del campo propio, % de suplementación, contraflete, flete y relación silo/maíz, núcleo.
- **Avanzados** (plegados): financiero fino, verdeo y alfalfa en USD, mantenimientos, receta y %MS de la dieta, comercial, márgenes propios, flete, impuestos.

Los datos provisorios se marcan con un asterisco `*`.

---

## Pendiente de confirmar con la dirección

- Tasa anual (19% capital propio vs ~57% del archivo de la referencia).
- Carga real de los campos de recría (cab/ha) — calibrada a 4,5 según la hoja RECRIA de la referencia.
- Días de suministro reales de suplemento.
- Precios de silo, núcleo y semilla.
- Error en el Excel de la referencia: mantenimiento usaba ×1,7 en vez de × tipo de cambio (corregido en el nuestro).

---

## Pendientes / próximos pasos (roadmap)

- **Auto-update real de precios** (pendiente): GitHub Action programado que lea las fuentes (Entre Surcos para hacienda, BCR maíz, Cañuelas novillo, dólar, y la **TNA de plazo fijo / FIMA**) y reescriba `precios.json` solo. Hoy el `precios.json` se actualiza a mano (Commit + Push). La **TNA FIMA** (tasa de plazo fijo, hoy ~19%) ya está en el feed; falta el scraping automático de la tasa vigente.
- **Validación cruzada** (en pausa) — comparar resultado e indiferencia caso por caso contra las simulaciones de referencia.
- **Mortandad por campo automática**: leer los datos del simulador de la empresa cuando estén publicados en un lugar de lectura pública.
- **Sincronizar "Mis lotes" entre dispositivos** (opcional): hoy es local al dispositivo; sincronizar requeriría un backend.
- **App standalone** (a futuro): el modelo (`calc`) es JS puro y portable; ver "Documentación técnica".

---

## Validación

Validado contra la planilla de la referencia:
- Cascada por hectárea: **$363.701/cab** (= su celda K11).
- Dieta: **$183.547/tonTC** y **56,1% MS** (= C68/C58).
- Suplementación con markup: **$46.192/cab** (= C75).
- Capitalización: **$60.000/cab** (= su K11 de Recria Capt).
- Break-even exacto en 0. Indiferencia decrece monótonamente con el peso.

---

## Documentación técnica (para devs / IA / app standalone)

### Arquitectura
- **Un solo archivo `index.html`**: HTML + CSS (en `<style>`) + JS vanilla, sin frameworks ni build.
- 2 librerías externas por CDN, solo para el informe PDF: **jsPDF** y **html2canvas**.
- PWA: `sw.js` (caché + red-primero) y `manifest.json`.
- Tema "Pampa": verde `#13402c`/`#1f6242`, dorado `#b8862f`, semáforo verde `#1f8a4c` / rojo `#c0392b`. Fuente Inter.

### Estado global (objetos JS)
- **`NEG`** (datos del negocio, input del usuario): `categ` (Machos/Hembras), `campoMort` (Manual o campo de `MORT_CAMPOS`), `modo` (Por peso/Por días), `ent`, `sal`, `dias_in`, `pag` ($/kg pagado), `alq`/`inv`/`alf` (switches de campo), `supl` + `diasSupl` (0 = todo), `car` (0 = carga por defecto), `dest` (TRANSFERENCIA/INVERNADA), `psalin` (0 = pizarra), `objCab` (objetivo $/cab, 0 = sin objetivo), `kmi`/`kms`.
- **`PARAMS`** (supuestos). Defaults v3.3:
  - Financiero: `tasa` 0.19, `base` "Compra + Costos", `plzc` 30, `plzv` 30.
  - Productivo: `aum` 0.5 (a pasto), `aumSupl` 0.65 (días suplementados), `mortMes` 0.003 (manual), `escPct` 0.0625, `san` 7500, `hotel` 0, `tcUSD` 1450.
  - Campo (por cabeza): `alqKg` 75 (terceros, kg nov/cab/año), `oportKg` 55 (tierra del campo propio, kg nov/cab/año), `alqNov` 5300. Cargas campo propio: `carInvSin` 3, `carInvCon` 3, `carAlf` 3.
  - Verdeo (USD): `vAvion` 32, `vCentUSD` 0.656, `vCentKg` 55, `vMant` 1, `vPctGan` 0.75. Alfalfa (USD): `aSiembra` 54, `aSemKg` 22, `aSemUSD` 8.5, `aFosKg` 40, `aFosUSDt` 805, `aDur` 4, `aMant` 2. Mantenimiento: `fumUSD` 5, `insUSD` 27, `herUSD` 32.
  - Suplementación: `pctsupl` 1, `markupSupl` 0.05, `consMS` 0.028; maíz puesto y silo derivados de `PIZ.maiz` con `contraflete` 63181, `flete90` 20942, `relSilo` 0.63945; `pNucleo` 409050, partes 10/85/5, %MS 87/50/97.5.
  - Comercial/flete/impuestos: `comc` 0.03, `comv` 0.03, `gui` 1725, `desb` 0, `desbv` 0, `deco` 0, `tarifa` 3000, `cfijo` 0, `jcomp` 12000, `jvent` 12000, IVA 10,5/10,5/21/21, `mni` 224000, `alic` 0.02.
  - Márgenes propios: `comVend` 0.025, `margSan` 0.20, `margFlete` 0.20, `pctPropia` 1.
- **`PIZ`** (pizarra): `machos`/`hembras` = array de bandas `[pesoDesde, promedio, máx, mín]`; `rosgan`, `novillo`, `maiz` (números). Se completa desde `precios.json`.

### Función central `calc(N, P)` — devuelve todos los resultados
1. `dias`: Por días = `dias_in`; Por peso = `(sal−ent)/aum`.
2. `salef` (peso salida efectivo) = Por días: `ent+aum·dias`; Por peso: `sal`. `kgp = salef−ent`.
3. Fletes: `flei=(kmi·tarifa+cfijo)/jcomp`; `fles=(kms·tarifa)/jvent`.
4. Dieta: `costoDietaTon=Σ(precio·partes)/Σpartes`; `msDieta=Σ(%MS·partes)/Σpartes`; `consTCpv=consMS/(msDieta/100)`.
5. Campo: `campoSw(N)` resuelve los switches; `campoHa` = alquiler (`alqKg·alqNov`) o USD del campo propio × `tcUSD`.
6. Carga: `N.car` si viene; si no, `cargaDef(N,P)` según el tipo.
7. `psal` = `psalin` si se cargó; si no, `vlook(salef)` (pizarra por peso y categoría).
8. `atot=campoHa/car/365·dias`; `stot` solo si suplementa (verdeo solo), con `díasSuministro = diasSupl>0 ? min(diasSupl,dias) : dias`; `hot=dias·hotel`.
9. `cp = atot+stot+hot+san` (costos de producción).
10. Compra: `cnkg=pag·(1+desb+comc)+flei`; `cn=cnkg·ent`.
11. Venta: `mortc = mortMes·dias/30`; `kgv=salef·(1−mortc)·(1−desbv)`; `gv` (gastos venta, 0 en TRANSFERENCIA)=`psal·(comv+deco)+fles+gui/kgv`; `vnkg=psal−gv`; `vn=vnkg·kgv`.
12. **Resultado** = `vn − cn − cp`.
13. Financiero: `díasFin=max(0,dias−plzc+plzv)`; `rf=tasa/365·díasFin`; `fin=rf·capitalBase` (base = cn, o cn+cp); `rescf=res−fin`.
14. **Indiferencias** (con `obj` = objetivo $/cab, 0 si no hay): `indif = ((vn−obj−cp)/ent − flei)/(1+desb+comc)` (veredicto) e `indifcf = ((vn−obj−cp·Kf)/((1+rf)·ent) − flei)/(1+desb+comc)` (cubriendo el costo financiero; `Kf=1+rf` si la base incluye costos).
15. Indicadores: `TEA=(1+res/(cn+cp))^(365/dias)−1`; `resanual=res·365/dias`; `costokg=cp/kgp`; `relrepo=pag/psal`; puntos de equilibrio `ventaInd`, `racionInd`.
16. Consolidado: `hpComCompra`, `hpVendedor`, `hpComVenta`, `hpDieta`, `hpSan`, `hpFletes` × `pctPropia` + `res`.

`vlook(w,tabla)` interpola el promedio por el punto medio de cada banda. `bandOf(w,tabla)` devuelve la banda completa (para el rango máx/mín del mercado de hoy en la pizarra).

### Funciones de UI (usan NEG/PARAMS/PIZ globales)
`renderNegocio`/`renderComercial` (forms), `renderParams` (panel ⚙: `PBASIC` visibles + `PADV` en `<details>`), `renderAll` (resultado/semáforo + KPIs 3+«ver más» + pizarra + detalle + Mis lotes + sensibilidad), `renderDetalle`, `renderPiz`/`curveSVG`, `renderBacktest` (Mis lotes), `renderSens`, `gaugeSVG`, `kpi`/`chip`/`pfield` (helpers), formato `f0`/`f0p`/`f1`/`fp`.

### Mis lotes (localStorage)
Clave `recriaLotes` → array de `{f (fecha), cat, ent, sal, dest, pag, indif, dif, estado}` con valores **congelados** al guardar. Funciones: `saveLote`, `loadLotes`, `persistLotes`, `delLote`, `clearLotes`.

### Informe PDF
`generateReport()` arma un nodo HTML con el estilo de la app → `html2canvas` (imagen) → `jsPDF` (A4) → `navigator.share` (archivo) o descarga.

### Auto-update (`precios.json`)
`{ fecha, machos:[[peso,prom,máx,mín]…], hembras:[…], rosgan, novillo, novilloArr, tcUSD, tnaFima, maiz, pMaiz, pSilo, pNucleo }`. La app lo lee al abrir (`fetch` no-store) y actualiza la pizarra (`PIZ`) **y** los parámetros de mercado (`tcUSD`, `alqNov` desde `novilloArr`, y los precios de la dieta `pMaiz`/`pSilo`/`pNucleo`). Es el único lugar donde se editan los precios.

### PWA
`sw.js` (CACHE `recria-v4`): `index.html` y `precios.json` = **red-primero** (siempre lo último, cae a caché sin internet); resto = caché-primero con guardado oportunista (cachea jsPDF/html2canvas tras el primer uso). Al cambiar `index.html` no hace falta reinstalar; al cambiar `sw.js`, subir el número de versión.

### Notas para una app standalone (futuro)
- El modelo (`calc`) es **JS puro sin dependencias del DOM**: se puede portar tal cual a React Native / Flutter reescribiendo solo la UI.
- "Mis lotes" es local (localStorage); sincronizar entre dispositivos requeriría un backend.
- La pizarra se actualiza por archivo; para auto-update real haría falta un scraper de Entre Surcos (la página renderiza con JS, requiere navegador headless) que escriba `precios.json`.

### Última auditoría (17/06/2026)
Código sin referencias rotas y JS válido. Tests del modelo: break-even = 0; indiferencia monótona con el peso; modos Alquiler/Capitalización OK; los 3 destinos coherentes (Invernada < Transferencia por gastos de venta; Faena no cierra desde terneros comprados); cascada por ha y dieta validadas contra la planilla de la referencia. Modo Feria usa el mismo `calc` que Completo.

---

## Registro de cambios (changelog)

La versión actual se muestra en la cabecera de la app (`v3.x`). La más nueva, arriba.

- **v3.8** (16/12/2026) — **Suplementar engorda más.** El aumento diario de los días suplementados pasa a **0,65 kg/día** (a pasto sigue en 0,50, como el simulador de la empresa). El valor sale de una referencia técnica de abril de 2026 para recría pastoril con suplementación estratégica (0,65–0,70 kg/día). Así la suplementación vuelve a tener su lógica: menos días de campo y de costo financiero, a cambio del costo de la ración. Ejemplo, terneros de Washington con verdeo y 30 % de suplementación todo el ciclo: de 232 a 178 días; la indiferencia pasa de $5.534 a $6.008/kg (verdeo solo: $6.449). Es editable en Parámetros.
- **v3.7** (16/12/2026) — **Campo por cabeza, igual que el simulador de la empresa.** Corrección principal: **el alquiler se cobra por cabeza, no por hectárea**. Campo de terceros = **75 kg de novillo por cabeza por año**; campo propio = **55 kg de novillo por cabeza por año** (tierra) + implantación y mantenimiento en dólares ÷ carga. Antes se tomaban como kg por hectárea ÷ carga (≈ 17 kg por cabeza), lo que abarataba el campo varias veces y subía la indiferencia entre $700 y $1.900/kg. Además, con los parámetros del portal: **aumento diario 0,50 kg/día** (a pasto y suplementando), **carga 3 cab/ha** para verdeo y alfalfa (la carga ya no aplica al alquiler), **guías ($1.725/cab) también en la transferencia** y % MS del núcleo 98. Verificado contra el simulador de la empresa en 16 casos reales: resultados e indiferencias iguales al peso; la única diferencia que queda es el maíz (esta app usa el maíz pizarra del día). Los parámetros guardados en el dispositivo vuelven a los valores nuevos.
- **v3.6** (16/12/2026) — **Desglose por cabeza y valores de indiferencia, como el simulador de la empresa.** Debajo del resultado hay un **desglose por cabeza**: venta neta y compra neta (kg × $/kg), mortandad, campo (tipo y carga), suplementación, sanidad, resultado económico (comercial y productivo), costo financiero y resultado con costo financiero. Suma la **composición de la venta** (barra con el % que se lleva cada costo y el resultado) y una tabla de **valores de indiferencia** con indiferencia, actual y margen: precio de compra (con y sin costo financiero), precio de salida y, si se suplementa, **maíz pizarra** (hasta qué precio de maíz cierra). **Vuelta del año:** ciclos por año, resultado por cabeza-lugar y rentabilidad simple y compuesta. **IVA de la ración** separado de los servicios (10,5 %, solo informativo). **Avisos "⚠"** cuando un dato no cierra (sin precio pagado, días de suplementación de más, carga muy baja, precio de salida muy lejos de la pizarra, ningún precio de compra que cierre). El **informe** suma la mortandad, el aumento diario y la indiferencia de los escenarios.
- **v3.5** (16/12/2026) — **Mortandad real por campo, mortandad como costo y escenarios.** Nuevo selector **Campo (mortandad)** en los datos del lote: usa la mortandad real de los últimos 12 meses del simulador de la empresa (foto al 16/12/2026), **por sexo** según la categoría (si el dato del sexo es dudoso, usa el total del campo): El Descanso 0,29 % machos / 0,26 % total, La Cucuca 1,77 % / 2,02 %, El Coloradito 0,60 % total / 1,14 % hembras. Los campos "a confirmar" no se usan y quedan con la manual (0,30 %/mes). El Haras no aparece porque es el feedlot. **La mortandad pasa a ser una línea de costo** (peso promedio × % del ciclo × promedio de compra neta y venta neta), como en el simulador de la empresa: los kilos vendidos ya no se descuentan, y todas las indiferencias siguen siendo exactas. **Escenarios** pesimista / base / optimista con el aumento diario ±6,25 %: días, resultado, resultado con costo financiero y las dos indiferencias.
- **v3.4** (16/12/2026) — **Una sola pantalla, ración automática y aumento diario con suplementación.** Se **sacó el modo Feria**: la app abre directo en el simulador completo. Lo que tenía de propio pasó a la pizarra de referencia: **mercado de hoy** para el peso de ingreso con su **rango mín–máx**, y una línea **"Indiferencia vs mercado de hoy"** que dice si a precio de mercado la compra cierra. **Ración automática:** maíz puesto (pizarra − contraflete + flete) y silo (pizarra × 0,64) salen del **maíz pizarra del día**, como en el simulador de la empresa; ya no se cargan a mano. **Aumento diario por tipo:** 0,40 kg/día a pasto y **0,50 kg/día los días suplementados** (antes suplementar sumaba costo sin sumar kilos). **Costo de oportunidad del campo propio:** 55 kg de novillo por **hectárea** por año ÷ carga (el simulador de la empresa lo aplica por cabeza; acá se corrigió la unidad). Los parámetros guardados en el dispositivo vuelven a los valores nuevos.
- **v3.3** (16/12/2026) — **Modelo alineado al simulador de recría de la empresa.** Se tomaron los valores y la estructura del simulador del portal, manteniendo lo propio de esta app (modo Feria, veredicto, informe, Mis lotes). **Campo por switches:** Alquiler (excluye los otros) · Verdeo de invierno · Alfalfa (combinables), con carga por defecto según el tipo (4,5 / 3,3 / 11,3 con suplementación / 7,5) y editable en el lote. **Costos del campo como el portal:** verdeo USD 75,06/ha y alfalfa USD 196,30/ha/año desglosados (avión, centeno, siembra, semilla, fósforo, mantenimientos) × dólar $1.450; alquiler **75 kg de novillo por ha por año × $5.300** ÷ carga, sin mantenimiento. **Suplementación** como switch, solo con verdeo solo, con días de suplementación y ración al 100 % del consumo a voluntad. **Dos indiferencias:** la del veredicto (resultado económico = 0, igual que el portal) y la que cubre el costo financiero, con su propio ✓/✗. **Objetivo de ganancia ($/cab)** opcional, reemplaza al coeficiente µ y la TNA FIMA. **Precio de salida:** pizarra por peso por defecto, editable a mano (sirve para cargar un precio de transferencia). **Mortandad mensual** 0,30 %/mes (antes 3 % por ciclo). **Valores del portal:** sanidad $7.500, maíz puesto $227.761, silo $172.652, núcleo $409.050, jaula de venta 12.000 kg. **Consolidado:** suma comisión vendedor (2,5 %) y margen de sanidad (20 %); el margen de flete de venta solo cuenta en Invernada. **Se sacaron:** modo capitalización, destino Faena, selector de fuente del precio y el coeficiente µ. **Mis lotes** pasa a "Dentro / Por encima" (los lotes viejos se convierten solos) y exporta el tipo de campo. **Sensibilidad:** la tabla de carga ahora compara tipos de campo. Al abrir la versión nueva, los parámetros guardados en el dispositivo vuelven a los valores nuevos (los datos del lote se conservan).
- **v3.2** (16/11/2026) — **Veredicto más profesional.** Se reemplazó "Buena compra / Mala compra" (quedaba informal) por **"Dentro de la indiferencia / Por encima de la indiferencia"** en el cuadro de resultado, el informe PDF y el texto para compartir. El semáforo verde/rojo se mantiene; cambia solo la redacción del veredicto, para que suene serio en una herramienta de decisión.
- **v3.1** (13/11/2026) — **Informe como imagen (se comparte mejor que el PDF).** El informe de evaluación antes se compartía como PDF, que en el celular queda raro (WhatsApp lo trata como documento adjunto). Ahora el botón principal **"Compartir informe (imagen)"** genera una **imagen PNG**: en el celular se comparte como imagen (WhatsApp, etc.), en la compu se **copia al portapapeles** para pegar donde quieras (Ctrl+V), y si nada de eso está disponible, se descarga. Se agregó además un botón **"Descargar PDF"** para quien prefiera el PDF. La misma imagen/PDF sale del mismo informe de siempre.
- **v3.0** (13/11/2026) — **Despersonalización (sin nombres de personas).** Se sacaron los nombres de personas del changelog, del README, del informe/libro de cambios y de la app, reemplazándolos por referencias genéricas: "la referencia" (la planilla/Excel base), "la dirección" (quien define ajustes) y "el usuario". Así el simulador no queda atado a personas concretas si el día de mañana se reutiliza en otro lado. Las empresas (la marca Grupo PEGSA & BULL) se mantienen; eso es branding, no datos personales.
- **v2.9** (13/11/2026) — **Tooltips explicativos en el Detalle del cálculo.** Cada fila del Detalle (nombre con subrayado punteado) ahora tiene una explicación que aparece al pasar el mouse por encima: qué es ese dato, qué función cumple y, cuando aplica, si es necesario o no. Son ~40 filas más los dos totales (Resultado económico y Resultado consolidado). En compu aparece con el hover; en el celular, con una pulsación larga. Sirve para entender el modelo sin tener que preguntar.
- **v2.8** (12/11/2026) — **Marca a "Grupo PEGSA & BULL".** El simulador pasó a estar marcado como del **Grupo PEGSA & BULL** (antes "Darwash SA"), ya que es del grupo entero y no solo de la consignataria: se cambió en el título, la cabecera de la app, el informe PDF, el nombre de la app (manifest) y la portada del Libro de cambios. Las menciones a Darwash en el changelog y en la explicación de la estructura se mantienen (ahí es correctamente una de las dos consignatarias, junto con Bulltrade).
- **v2.7** (12/11/2026) — **Texto de ayuda en los destinos de salida.** Debajo del selector de destino hay una línea que explica la opción elegida, reflejando el flujo real del negocio: la invernada casi siempre **se transfiere al feedlot propio** para terminar el engorde y subir de categoría de comercialización (TM→NTO/NOV, TH→VQ, VQ→VA). Invernada = venta a tercero (con comisión/flete/guías); Faena = carne × rendimiento; Transferencia = pizarra sin gastos de venta (movimiento interno). Transferencia sigue siendo el destino por defecto.
- **v2.6** (12/11/2026) — **Objetivo por tasa (µ) o por monto ($) — al estilo la referencia.** En el form del negocio hay un selector **"Objetivo por"**: **"Tasa (µ)"** (lo de siempre: objetivo = capital × plazo fijo × µ) o **"Monto ($/cab)"** (ponés cuánto querés ganar por cabeza y el simulador calcula la indiferencia para alcanzarlo, mostrando además **a qué µ equivale**). Los dos manejan la misma indiferencia de recupero; cambia solo la forma de fijar el objetivo. Verificado: con objetivo $0 la indiferencia es el equilibrio; $50.000/cab equivale a µ ≈ 0,31. En el modo Feria, tocar el µ vuelve al modo tasa.
- **v2.5** (12/11/2026) — **% de hacienda propia ajustable + nombre del feedlot.** El "Consolidado del grupo" ahora tiene un **% de hacienda propia** (en el form Comercial, default 100%) que escala cuánto de los márgenes de comercialización queda en el grupo: a 100% suma todas las comisiones/márgenes; a 0% el consolidado es solo la ganadería; en el medio, parcial. Además se corrigió el nombre del feedlot a **"El Haras"** (estaba "El Aras") en la cabecera de la app y en el informe PDF.
- **v2.4** (12/11/2026) — **Corrección de la estructura del grupo en el consolidado.** El grupo lo forman **Pecuaria El Garabí** (engloba el feedlot "El Haras") y las consignatarias **Darwash SA** y **Bulltrade SRL**. La **hacienda puede ser de cualquiera de las tres**, así que la ganadería no se pincha a una sola; las **comisiones** las cobran las consignatarias (Darwash/Bulltrade). En el Detalle, la sección se llama "Consolidado del grupo (ganadería + consignataria propia)": resultado de la ganadería + comisiones de la consignataria propia = total del grupo.
- **v2.3** (12/11/2026) — **Consolidado del grupo + revisión del coeficiente µ.** Nueva sección en el Detalle: además del resultado de la ganadería (Pecuaria), muestra los márgenes que quedan en el grupo cuando vende por su consignataria propia (Darwash/Bulltrade): comisión de compra y venta, markup de la dieta, margen de fletes 20% → **resultado consolidado**. La comisión de compra calza exacta con la apertura de la referencia ($35.739). Refleja su lógica: aunque la ganadería dé negativa, la casa puede estar positiva por las comisiones. **Revisión de µ:** se confirmó que el coeficiente de recupero (µ × plazo fijo) es un **desarrollo propio de el usuario** — la referencia solo tiene una fila vacía "Res consolidado c/cto oportunidad" en una hoja de feedlot, que nunca completó. Se decidió mantener µ como diferencial.
- **v2.2** (12/11/2026) — **Pasturas y mantenimiento dólar-linkeados (según las notas de costos de la referencia).** Las notas de la referencia confirman que todo el costo de campo se arma en dólares: verdeos 65,75 us (30 us siembra avión + 55 kg × 0,65), pasturas 254,3 us (45 us siembra + 22 kg × 8,05 + 40 kg monoamónico × 0,805) y mantenimiento 122 us (4 fumigadas × 4,5 + 2 insecticidas × 18 + 2 herbicidas × 34), todo × dólar. Verdeos ya estaba dólar-linkeado; ahora **pasturas y mantenimiento también** (se guardan en US y se multiplican por el dólar del feed). Los números de hoy no cambian, pero el costo de campo completo (verdeos + pasturas + mantenimiento + alquiler) se actualiza solo al cambiar el dólar, en vez de quedar congelado en pesos.
- **v2.1** (12/11/2026) — **Corrección del mantenimiento (error de fórmula en el Excel de la referencia).** el usuario detectó que el mantenimiento de $207/ha no cerraba. Revisando las fórmulas: verdeos y pasturas se calculan como *(base) × dólar* (×1515), pero mantenimiento estaba como *(122) × 1,7* — un error: el 1,7 debería ser el dólar. El valor real es **122 USD × dólar = $191.540/ha** (a $1.570), casi el valor que el usuario ya tenía ($176.900). Se corrigió, y de paso se actualizaron las pasturas al dólar de hoy ($399.251). Esto reemplaza el $207 que en v2.0 se había copiado con el error. El costo de campo sube a ~$597/cab/día (más realista).
- **v2.0** (12/11/2026) — **Alineación con la hoja RECRIA del Excel de la referencia (valores reales).** Se reemplazaron los valores estándar (v1.8) por los reales de la hoja RECRIA: aumento diario **0,4** kg/día, carga **4,5** cab/ha, mortandad **3 %**, comisiones **3 %/3 %**, sanidad **$8.000**, dieta (maíz $233.942 / silo $175.849 / núcleo $471.700), dólar **$1.570**, alquiler **55 kg novillo/ha × $5.200**, pasturas **$385.264/ha (duración 1 año)**, mantenimiento **$207/ha**, **suplementación 0** (recría a puro pasto), y lote por defecto 209→300 kg. El costo de campo quedó calzado con la referencia (≈$470/cab/día). **Chequeo de frescura:** el Excel de la referencia está al día (maíz pizarra $275.000 = mercado 11/11; novillito $5.200 ≈ Cañuelas; dólar actualizado a $1.570 de hoy); su **simulador web del portal quedó viejo** (maíz $260.000 / dólar $1.450). El plazo fijo sigue en **19 %** (no se copió la tasa 16 % de la recría de la referencia, que quedó baja vs mercado). Además se puso el **desbaste de venta en 0** (los kg de venta ahora calzan con la referencia: salida − mortandad). **Por qué el resultado final todavía no calza exacto con la referencia (y no son valores, es estructura):** (a) tu simulador toma el precio de venta de la pizarra Entre Surcos en vivo por peso, y la referencia usa un precio fijo manual; (b) el modelo de referencia, al ser la consignataria, NO se descuenta a sí mismo la comisión de venta en el "Resultado Ganadería" (la gana la casa), y tu simulador sí la descuenta como costo — esa es la lógica del **"Consolidado hacienda propia"** que tiene su simulador de engorde y el tuyo todavía no. **A confirmar con la dirección:** duración de pasturas (1 año) y mantenimiento ($207/ha) parecen bajos.
- **v1.9** (24/06/2026) — **Una sola indiferencia (la de µ) + fix de µ negativo.** Antes se mostraban dos indiferencias (equilibrio y recupero) y el número grande era el de equilibrio, que no se mueve con µ → daba la sensación de que µ "no impactaba". Ahora se muestra **una sola indiferencia, la de µ**, como número principal en Feria y en el resultado: al mover µ, el "máximo a pagar" cambia al instante. Veredicto a **2 niveles** (verde/rojo) contra esa indiferencia. El punto de equilibrio puro queda en el Detalle. **Fix:** µ se limita a **≥ 0** (un µ negativo daba una tasa negativa que inflaba la indiferencia por encima del equilibrio y marcaba VERDE sin sentido; ahora µ negativo se trata como 0 = equilibrio).
- **v1.8** (24/06/2026) — **Calibración con valores estándar de referencia.** Como todavía no hay datos reales de los campos de recría, se cargaron valores estándar promediados de fuentes técnicas (INTA/CREA, Cámara/ROSGAN) para no analizar con números de prueba: aumento diario **0,6 kg/día** (pasturas 0,55 / objetivo 0,7–0,8), carga **2,5 cab/ha** (producción 400–500 kg/ha ÷ ganancia individual), mortandad por ciclo **2 %** (~3 %/año nacional prorrateado), comisión de **compra 4 %** y **venta 5 %** (reglamento ROSGAN), merma a la venta **5 %** (transporte >300 km). Todos quedan marcados como orientativos y son editables; la carga y las comisiones dependen del campo y de la feria concretos, a confirmar. (Nota: El Aras es el campo **donde está el feedlot**, no un campo de recría.)
- **v1.7** (22/06/2026) — **El coeficiente µ ahora impacta el veredicto: semáforo de 3 niveles.** Antes µ solo movía indicadores secundarios; el semáforo principal y el modo Feria seguían usando solo la indiferencia de equilibrio (µ "no se veía"). Ahora el veredicto usa dos umbrales — **verde** (pagado ≤ indiferencia de recupero µ: cierra y le gana al plazo fijo ×µ), **amarillo** (entre recupero y equilibrio: cierra pero no le gana al plazo fijo) y **rojo** (por encima del equilibrio: reclamo). El modo Feria muestra el máximo de equilibrio **y** el de recupero (µ), trae su propio campo µ y el plazo fijo × µ anual, y el medidor del cuadro de resultado se mide contra el recupero. El KPI de TEA y el informe PDF comparan contra **plazo fijo × µ** en lugar de la tasa genérica. (Además: se reparó el archivo maestro `Simulador_Recria_Darwash.html`, que había quedado truncado al final de `renderSens`.)
- **v1.6** (18/06/2026) — **Recupero de capital (coeficiente µ), reemplaza el objetivo manual.** El antiguo "Objetivo de resultado ($/cab)" se reemplazó por el coeficiente **µ**: el objetivo ahora se calcula solo = capital inmovilizado (compra + costos) × **TNA FIMA × µ** × días/365. La TNA FIMA es la tasa de los fondos money market / plazo fijo; µ la ajusta a lo que se le exige a la recría. En el formulario se carga µ y debajo aparece el objetivo en $/cab calculado; la "Indiferencia objetivo" pasó a ser la **indiferencia de recupero** (máximo a pagar para recuperar el capital + esa tasa). `µ` en el negocio; `tnaFima` editable y por el feed `precios.json`.
- **v1.5** (18/06/2026) — Todos los precios desde un solo `precios.json`: ahora el feed también trae los insumos de la dieta (maíz puesto, silo, núcleo), no solo la pizarra. Editás un archivo y se actualiza todo (pizarra + costo de suplementación). La fuente de precio de salida pasó a llamarse **"Entre Surcos (por kg)"** (antes "CACG por kilo"), que es de donde sale.
- **v1.4.3** (17/06/2026) — Fix del gráfico de la pizarra y el medidor en modo oscuro (el área bajo la curva y el fondo de la grilla tenían color claro fijo); ahora se adaptan al tema y se refrescan al cambiar de modo.
- **v1.4.2** (17/06/2026) — Más fixes de contraste en modo oscuro: encabezados de tablas, tarjetas de indicadores destacadas y el texto de los carteles informativos tenían fondo/color claro fijo; ahora se adaptan al tema oscuro.
- **v1.4.1** (17/06/2026) — Fix de contraste: en modo oscuro los desplegables (selects) tenían el texto casi invisible (fondo claro fijo). Los campos ahora usan fondo oscuro y texto legible en modo oscuro.
- **v1.4** (17/06/2026) — **Modo oscuro** (botón en la cabecera, recuerda la preferencia y respeta la del sistema) + ajustes de legibilidad (inputs a 16px para evitar el zoom del celular y leer mejor).
- **v1.3** (17/06/2026) — Versión visible en la app + botón **Actualizar** (fuerza el chequeo de nueva versión en apps ya instaladas); **aviso de pizarra desactualizada** (si tiene más de 10 días); **recuerda los últimos datos** cargados (localStorage); **atajos de peso** en modo Feria.
- **v1.2** (17/06/2026) — Capturas + guía de instalación + documentación técnica + roadmap en el README. Defaults realistas (carga 3, suplementación 30 días) + aviso "preliminar". Sensibilidad reconvertida (indiferencia según carga × suplementación). Exportar "Mis lotes" a CSV.
- **v1.1** (17/06/2026) — Modo Feria (categoría/peso/destino → máximo a pagar) con rango máx/mín; parámetros básicos/avanzados; informe PDF; KPIs jerarquizados; "Guardar lote" + pestaña "Mis lotes" (reemplaza la demo "Análisis de compras").
- **v1.0** (16/06/2026) — Base: cascada de costo por hectárea (verdeos voleo/avión + pasturas + mantenimiento + alquiler), dieta de 3 insumos con markup y días de suministro, modos Alquiler/Capitalización, mortandad por ciclo + desbaste, pizarra Entre Surcos, PWA instalable (GitHub Pages).

---

## Regla del proyecto (importante)

**Este README se actualiza con cada cambio del simulador** (qué se agrega, saca o modifica). Es la base de contexto para retomar el trabajo y para asistentes de IA (Copilot). Mantenerlo al día es obligatorio.

_Versión actual: **v3.8**. Cambios registrados por versión en el changelog. Última actualización: 16/12/2026 — aumento diario de 0,65 kg/día los días suplementados._
