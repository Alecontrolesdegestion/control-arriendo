# Gestión de Arriendos y Servicios · Grupo Terracop

Resumen del proyecto para retomarlo en otra conversación. Al abrir una conversación nueva, pedir: *"lee CONTEXTO.md del repo Aleterracop/control-arriendo"*.

## Qué es
- **index.html**: panel gerencial (solo lectura) para don Nelson, gerente de Finanzas. Lee los datos EN VIVO desde la app mediante la función `resumen_gerencial()` (sin costos ni utilidades). Si la función no existe, usa el último Excel publicado (snapshots).
- **app.html**: app de gestión para Alejandro Osorio Correa (Encargado de Gestión Comercial y Control). Solo admin (`es_admin()`).
- Hosting: GitHub Pages (`alecontrolesdegestion.github.io/control-arriendo/`; la cuenta Aleterracop se renombró a Alecontrolesdegestion el 10-12-2026). Base de datos y login: Supabase (proyecto `noauwcqdxkvnbnyhqhed`), RLS en todas las tablas.

## Scripts SQL (ejecutar en orden en el SQL Editor de Supabase)
1. `sql/01_estructura.sql`: tablas mandantes, equipo_tipos, personal, materiales, parametros, flota, arriendos, periodos, horometros, edps.
2. `sql/02_datos.sql`: datos iniciales (80 equipos de flota, catálogo, 5 arriendos Fenix, horómetros, EDP).
3. `sql/03_cotizador.sql`: tablas cotizaciones y ajustes (firma, datos de empresa) + cotizaciones 1265 y 1322.
4. `sql/04_cotizaciones_historicas.sql`: crea cotizaciones adjudicadas desde los arriendos (1248, 1296, 1307, 1310).
5. `sql/05_conteo_dias.sql`: columna `arriendos.conteo_dias` (corridos | reportados).
7. `sql/07_estado_dia.sql`: columna `horometros.estado` (operativo, sin_operacion, mantencion, falla_terracop, falla_mandante, taller).
8. `sql/08_ajuste_horometros.sql`: ajuste HYPS-60 según reportes (10-09 = 7321, report 09-11, corte EDP 2 al 17-10).
9. `sql/09_flota_planilla.sql`: flota con año, patente, modelo, propiedad (propio/leasing/arriendo) y tarifas de lista sin/con operador.
10. `sql/10_costos_provisorios_y_1221.sql`: costo provisorio del catálogo = lista sin operador ÷ 1,2; HYPS-60 = cotización 1221.
11. `sql/11_equipos_proveedores.sql`: catálogo de equipos de proveedores (Rental, etc.) con costo en UF o $.
6. `sql/06_resumen_gerencial.sql`: función security definer `resumen_gerencial()` que alimenta el panel gerencial en vivo.

## Funciones de app.html
- **Inicio**: KPI y avisos "Qué hacer hoy":
  - 85% y 100% de la base de horas;
  - término a 5 días o menos;
  - prórroga sin OC;
  - EDP por enviar;
  - HES pendiente;
  - entregar a Finanzas;
  - desmovilización sin cobrar.
- **Cotizar**:
  - editor de ítems agrupados (A, A.1…);
  - asistente "+ Equipo del catálogo" (equipo + operador + alimentación + alojamiento + combustible + utilidad → precio sugerido);
  - APU por ítem (🧮);
  - neto, IVA, costo y utilidad, con opción de ocultarlos;
  - "Oferta para el cliente": solo la tabla de oferta económica con firma, para pegar en el informe propio (copiar como imagen o tabla, PNG o PDF);
  - descripción con sugerencias del catálogo: al elegir, se llenan solos la unidad, el costo y un precio sugerido (editables);
  - botón 👁 por ítem: "costo interno" (no se cobra ni aparece en la oferta, pero descuenta de la utilidad). Ej.: movilización no cobrada;
  - aviso "Antes de enviar, revise": UF, dólar, diésel, IVA (editables) y costos del catálogo antiguos (>90 días) o ítems sin costo;
  - "Pasar a arriendo o prórroga";
  - "Crear extensión": nueva cotización "– Extensión N", sin movilización, enlazada al mismo arriendo.
- **Arriendos**:
  - estados cotizado / palabra (adjudicado sin OC) / con_oc / terminado / cerrado;
  - pestañas Resumen, Horómetros o "Días y reportes", Períodos, EDP y HES;
  - botones Prorrogar, Registrar OC, Terminar servicio (EDP final con desmovilización), Nuevo EDP.
- **Flota**: agregar, editar y dar de baja equipos.
- **Catálogo**: equipos (tarifa vacía = pendiente de precio), personal, materiales, parámetros, Empresa y firma.
- **Mandantes**: `requiere_hes` (mineras sí; particulares no, se registra la aprobación).

## Reglas de negocio acordadas
- Equipos subarrendados (Rental, etc.): el proveedor cobra en UF + IVA (IVA recuperable, el costo es neto), solo equipo. Terracop agrega operador (2 en 14x14), alimentación, alojamiento y combustible si corresponde. La oferta al cliente va siempre en PESOS. En el asistente: Origen = Subarrendado, costo en UF con valor UF editable; el ítem queda marcado "Subarrendado · proveedor" (solo interno).
- Cotizaciones con la palabra "prueba" (referencia, notas o cliente) quedan moradas, no cuentan en totales ni en el panel gerencial, y la oferta lleva sello "PRUEBA – NO ENVIAR".
- Tarifas de lista (planilla 16-11): "tarifa máquina" = precio sin operador; "con operador" = precio con operación continua turno día (2 operadores en rotación, mes completo c/u). Siempre conviene más con operador.
- Patente confirmada: HSZC-48 (EXC-206). HYPS-60 = EXC-209, cotización 1221.
- Costos del catálogo son PROVISORIOS (lista sin operador ÷ 1,2; martillo 2.875.000) hasta tener costos reales del taller (mantención, desgaste, seguro, reposición; leasing: cuota mensual). Todo precio y costo debe poder editarse a mano.
- Base de horas por EDP: 180 h (mínimo mensual). Prórrogas normalmente de 180 h; Fenix exige cotización por cada extensión.
- La movilización se cobra en el 1er EDP; las extensiones no la cobran; la desmovilización va en el EDP final.
- La HES la emite el mandante al aprobar el EDP. Con N° de HES (o aprobación, si es particular), el EDP pasa a Finanzas. La facturación no es del área.
- Horas trabajadas sobre lo cobrado en un EDP se arrastran al período siguiente; si se trabajó menos (mínimo), no se descuenta. El historial de horómetros muestra los cortes de cada EDP y marca saltos de horómetro o de report (se guarda lo que envía faena). Exporta a Excel el respaldo "REGISTRO DIARIO DE HORAS MÁQUINA".
- Días con falla del equipo (Terracop) o en taller no se cobran en arriendos por día.
- Cobro por hora (hm/hh) usa horómetro obligatorio. Cobro por día o mes cuenta días corridos o días con reporte; el horómetro es opcional (el martillo no tiene).
- Cotizaciones en neto; el EDP agrega IVA 19%.
- La movilización la ejecuta Transporte Terracop y la factura internamente a Terracop: su tarifa interna es el costo (catálogo "Flete Transporte Terracop – …"). Lo mismo con Maestranza Terracop. A veces se cobra solo la movilización, se rebaja o se absorbe en el precio del equipo.
- El precio sugerido se calcula como costo × (1 + GG) × (1 + utilidad). Utilidad por defecto: 20%.

## Pendiente
- EDP automático con formato Fenix: portada + "Estado Pago Contratista" (contrato, avance anterior, avance del período, acumulado, IVA) + respaldo de horómetros. Ejemplo recibido: EDP N°00001 OC 4300002595.
- Avisos diarios por correo.
- Respaldo del EDP N°1 con posibles errores de tipeo:
  - 05-11: horómetro inicial 6803 → ¿6903?
  - report 27654 → ¿27564?
  - salto entre 6792 y 6800 (22-23 oct).

## Oferta completa (17-11-2026)
- SQL 12: `cotizaciones.faena`, `cotizaciones.doc` (jsonb: plantilla, agrupar, txt = bloques corregidos a mano) y `ajustes.empresa_rut`. Contacto y cargo usan `atencion` / `atencion_cargo` (ya existían).
- Ruta `#cp-<id>`: documento de 5 páginas formato TEMTPRCO (portada, carta, alcance, exclusiones y aportes, oferta + consideraciones), firmado por el firmante de "Empresa y firma".
- Datos vivos: tabla, totales y spans `data-v` (cliente, días, horas, faena, validez, RUT) se recalculan desde la cotización; los bloques editados quedan en `doc.txt`.
- Revisión antes de enviar (contacto, faena, precios, costos, precios distintos en equipos iguales, utilidad baja, prueba). PDF por imprimir (carta, nombre "Cotización N° ddmmaaaa") y Word .docx propio.
- Asistente: turno "Continuo · horario libre" (1 operador) y `meta` por ítem (turno, días, horas, operador, alimentación, combustible).
- 17-11 tarde: precio único/recomendado por grupo de equipos (meta de ganancia por hora en `parametros.meta_ganancia_hora`, meta sugerida, precio automático `item.pauto` = min/reco, alerta si precio < mínimo). Turno 8x6 en asistente.
- SQL 13: costo interno de cada tipo = "Tarifa Máquina" (sin operador) de la planilla, ya no lista ÷ 1,2 (el 33.333 causó confusión). Catálogo → Equipos muestra y edita tarifa sin operador y con operador (actualiza todas las unidades del tipo en flota) + costo interno.
- 18-11: Registro comercial (SQL 14): tabla `licitaciones` importada del Excel "Control Licitaciones Terracop 2026" (70 procesos; 1321 enviada, 1322 adjudicada). Vista "📊 Gestión" en la app (vendido = adjudicado por mes de adjudicación, ofertas enviadas, en espera, tasa, mes a mes). Las cotizaciones de la app se sincronizan solas (`syncLic`, codigo = N°). Panel de don Nelson: sección "Gestión comercial" vía `rpc/gestion_comercial` (sin costos ni responsables; Alejandro es el responsable de la cartera). SQL 06 actualizado: cartera incluye "Adjudicado por iniciar". `cotizaciones.fecha_adjudicacion`.
- 19-11: Asistente con "Operadores por equipo" (1/2, por turno: 7x7/14x14/4x4/10x10/8x6 = 2) y "Pago" (mes completo c/u u horas repartidas); aviso en 🧮 si hay dos líneas de operador. Nueva revisión enviada anula la anterior (estado 'anulada'). SQL 15: `cotizaciones.compartidos` = costos compartidos (supervisor, prevencionista, chofer, camioneta propia/arrendada, combustible, radio, Starlink, oxígeno, container, faena…) que se prorratean en el costo de los equipos (por horas, iguales o monto) vía `aplicarCompartidos` (fila APU cc:true / `cc_share`).
- 19-11 tarde: arriendos por día/mes sin horómetro (accesorios como el martillo): se ocultan campos/columnas de horómetro (toggle por arriendo en localStorage); resumen muestra "mínimo por período"; EDP final propone cobrar el mínimo (máx. entre uso real y base) con enlaces "Cobrar solo lo real" / "Cobrar el mínimo".
- Estado al 10-12-2026: SQL 15 y el app.html del 19-11 (`aplicarCompartidos`, "Cobrar el mínimo") ya están en producción. Queda pendiente solo: SQL 16 (precios base de las planillas de Remuneraciones e Insumos que devolverán las áreas) y marcar el martillo con "Terminar servicio" y su fecha real de retiro.

## Rediseño visual (10-12-2026)
- Solo cambia la apariencia; la lógica, las rutas (`#inicio`, `#flota`, `#a-<id>`, `#c-<id>`…), los ids y los íconos de máquinas son los mismos. No toca Supabase ni los datos.
- app.html: encabezado blanco con logo Terracop + usuario + Salir; menú lateral agrupado (Inicio · GERENCIA: Gestión, Ubicación, Panel gerencial · OPERACIÓN: Arriendos, Flota, Taller · COMERCIAL: Cotizar · CONFIGURACIÓN: Catálogo, Mandantes, Papelera). En teléfono el menú se abre con ☰ e incluye "Salir". Perfil taller (planificacion@ / jhidalgo@) sin menú lateral: entra directo a Taller, igual que antes.
- index.html (panel gerencial): mismo estilo; menú de secciones automático con las secciones que ese usuario ya ve (Resumen, Proyección, Ubicación, Taller, Gestión comercial, EDP/HES); en teléfono queda como barra deslizable.
- Fuente Inter (Google Fonts); si no carga, usa Segoe UI/Arial.
- Probado con navegador automático y datos del respaldo 10-12: mismas vistas, mismos botones y campos que la versión anterior, formularios de agregar (equipo, mandante, arriendo, cotización, taller) guardan igual, sin errores en consola.
- Pantalla de dueño `portal.html` ("Mis empresas", marca Control de Gestión, logo CG): solo para el admin (rpc es_admin). Al iniciar sesión el admin pasa primero por ahí (flag `sessionStorage.cg_empresa`; enlaces directos como `#c-<id>` no redirigen). Tarjeta Terracop con arriendos en curso, flota, taller y licitaciones en curso; botones Entrar a Terracop y Panel gerencial. Botón "🏠 Mis empresas" en el menú de la app y del panel (solo admin). Los demás perfiles entran directo a Terracop/Taller; si abren portal.html vuelven a app.html. "Agregar empresa" es informativo: para otra empresa falta `empresa_id` en las tablas + RLS por empresa.
- Logo del dueño: búho (dibujo SVG basado en el búho del usuario: ojos ámbar, pupila negra, pico oscuro, cara café; opción A "corporativa") en `portal.html` y en la pantalla de ingreso de app/panel solo en el equipo donde entró el admin (`localStorage.cg_owner`); en los demás equipos/usuarios el ingreso muestra el logo Terracop.
- Dueño del sistema = cuenta personal `linkleya@gmail.com` (constante `DUENOS` en app.html, index.html y portal.html; además debe estar en la tabla `admins`). Solo esa cuenta ve "Mis empresas" y el búho en el ingreso. `aosorio@terracop.cl` sigue como admin de Terracop pero entra directo a la app de Terracop.
- Costos compartidos (14-12-2026): dos listas desplegables con subtotal: "🧩 Costos compartidos" (agrupados por Personal, Vehículos y traslados, Faena e instalaciones, Seguridad y salud, Mantención, Otros; grupos plegables) y "🧯 Adicionales incluidos en el precio". Botón "＋ Agregar costos" abre ventana con filtros por grupo, buscador y checks (marca ✓ los ya agregados; incluye catálogo de personal). Ventana de Adicionales: cada adicional en una línea que se despliega al marcarlo (equipos como botones, valor, visible/incluido) con filtros Seguridad/Mantención/Otros. El reparto (según horas / partes iguales / según monto) y los cálculos no cambian. Filas nuevas guardan `g` (grupo); las antiguas se agrupan por nombre.
- Costos compartidos y adicionales (14-12-2026): accesos por grupo con íconos (👷 Personal, 🚙 Vehículos y traslados, 🏕️ Faena e instalaciones, 🦺 Seguridad y salud, 🔧 Mantención; adicionales: 🦺 Seguridad, 🔧 Mantención, 📦 Otros); el detalle solo aparece al pinchar o con "＋ Agregar". Cada ítem lleva ícono (CC_ICO, adIco).
- Inicio (14-12-2026): "Qué hacer hoy" agrupado por tipo (OC por pedir, EDP, HES y aprobaciones, Cotizaciones por cerrar, Respaldo de datos, Horómetros, Taller, Otros), con etiquetas de prioridad; grupos urgentes abiertos e informativos cerrados (se recuerda en `localStorage.ini_plegados`); avisos en filas blancas con borde de color. Si el respaldo tiene más de 30 días aparece aviso "💾 Respaldo de datos" con enlace que lleva al cuadro de respaldo (#respCard). KPIs en una fila.
