# Cambios de la versión 0.1.2 (integración)

- **Base del fork:** rama `servicios-balance-verifactu` @ **v0.0.7** (`8104107`)
- **Base comparada:** autor @ `3e38a4c` (v0.1.0), `a86ea91` (bump 0.1.0), `ce151bd` (README Linux) y `6ccfd83` (v0.1.1)
- **Fork:** `csjdeacon/CD-Factu`, rama `servicios-balance-verifactu` @ **v0.1.2**
- **Pull Request:** [#1](https://github.com/davidcasascompetenciadigital-prog/CD-Factu/pull/1)
- **Fecha:** 2026-11-30

## Resumen

David publicó **v0.1.0** y **v0.1.1** mientras nuestra rama seguía en **v0.0.7**. Para no reutilizar sus tags,
la integración se publica como **v0.1.2**. El objetivo, igual que en la integración anterior, es que convivan
en un único ejecutable todas las mejoras del autor y todas las del fork.

## Novedades incorporadas del autor

1. **Recargo de equivalencia:** activable en *Mis datos de empresa* y por cliente en la ficha de clientes.
   La ficha de cliente pasa a dos columnas. Los tipos de IVA 21/10/4/0 % reciben los recargos 5,2/1,4/0,5/0 %.
   Al emitir, el recargo se aplica automáticamente si lo tiene activado la empresa o el cliente elegido.
2. **Compatibilidad de campos:** el autor añadió `irpf_porcentaje`, `irpf_importe`, `total_a_pagar`,
   `recargo_importe`, `porcentaje_recargo` y `recargo_linea`. Se conservan como alias del modelo del fork.
3. **Cobros en el PDF y en el visor:** bloque con estado de cobro, pendiente y detalle de cobros, tomado de v0.1.0.
4. **Splash con versión:** v0.1.1 muestra la versión en la pantalla de carga. Se adopta ese detalle, manteniendo
   el `QSplashScreen` del fork sin `WindowStaysOnTopHint` para que no tape avisos ni ventanas.
5. **Documentación Linux:** instrucciones AppImage/`libfuse2` y ejecución desde código fuente, añadidas como
   sección adicional sin sustituir el README Windows del fork.

## Funcionalidad del fork que se conserva

- **Servicios** con título y descripción larga por factura; el salto de línea se respeta en el PDF.
- **Gastos** (facturas recibidas) y **balance trimestral** con hoja de trabajo del modelo 303 en PDF/CSV.
- **Balance anual** con resumen del modelo 390 y previsión de IRPF en PDF/CSV.
- **Retenciones IRPF** propias: selector 0/7/15/19/20/21 % al emitir, y 0/1/2/7/15/19/20/21 % en gastos.
- **Modelo canónico:** `retencion_irpf`, `retencion_pct`, `aplicar_retencion()` y `pendiente`. Los nombres del
  autor son alias sincronizados para no romper facturas ni bases de datos de su rama.
- **Verifactu local:** encadenamiento SHA-256, envío SOAP con certificado, vista previa y botón **Verifactu / AEAT**.
- **Búsqueda inline de clientes** junto al **Listado de clientes** del autor.
- **Submenú de empresa** de tres páginas (datos, notas internas y Datos Verifactu) y copias de seguridad.

## Resolución de conflictos

- `app/db/database.py`: se combinan todas las migraciones (Verifactu, notas, recargo, IRPF, descuento) y se
  reconcilian facturas antiguas de cualquiera de las dos ramas al migrar.
- `app/models/factura.py`: se mantiene el cálculo del fork y se añaden los alias del autor. El total de factura
  incluye ahora el recargo de equivalencia, que antes se sumaba a la línea pero no al total de la factura.
- `app/services/pdf_generator.py`: recargo y retención se muestran una sola vez; se conserva el bloque de cobros
  del autor y el formato multilínea de conceptos del fork.
- `app/ui/tab_empresa.py`: se integra `chk_recargo` en la página de datos y se actualizan los tipos de IVA.
- `app/ui/tab_clientes.py`: se conservan la ficha a dos columnas y el recargo por cliente.
- `app/ui/tab_emitir.py`: se eliminan el campo libre de IRPF del autor para evitar duplicidades; se conserva
  `cmb_retencion`, la búsqueda inline, servicios, Verifactu y la tabla de 7 columnas. Se corrige además que el
  recargo y el descuento se recalculen después de asignar el porcentaje y se persistan en la base de datos.
- `app/ui/tab_facturas.py`: el visor muestra recargo, retención y cobros usando el modelo del fork con alias.
- `README.md`: documento Windows del fork + sección Linux/AppImage del autor, versión 0.1.2 y changelog.
- `main.py` y `app/version.py`: splash con versión dinámica; `VERSION` y `APP_VERSION` a 0.1.2.

## Validación realizada

- `git diff --check`, `python -m compileall` de `app/` y `main.py`.
- Apertura headless (`QT_QPA_PLATFORM=offscreen`) de `MainWindow` y comprobación de las diez pestañas y widgets clave.
- Migración sobre una base de datos nueva y comprobación de las columnas de empresa, clientes, tipos de IVA,
  facturas, líneas y gastos.
- Cálculo con descuento, recargo y retención: base 180,00 €, IVA 37,80 €, recargo 9,36 €, total 227,16 €,
  retención 27,00 € y a cobrar 200,16 €; comprobación de los alias del autor.
- Generación de QR, PDF de factura y exportaciones PDF/CSV de los balances trimestral y anual.
- Ejecutable Windows generado con PyInstaller y `cryptography==44.0.3`.

## Aviso fiscal

La previsión de IRPF es una estimación con un tipo efectivo simplificado. La cuota real depende de la escala de la
Comunidad Autónoma, la situación personal, reducciones y regímenes especiales. El recargo de equivalencia solo debe
activarse en comercios minoristas sujetos a ese régimen. El envío real a la AEAT tiene efectos fiscales: prueba
siempre en el entorno de pruebas. El software se ofrece sin garantía y no sustituye el asesoramiento profesional.
