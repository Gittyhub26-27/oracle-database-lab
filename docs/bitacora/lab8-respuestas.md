# Laboratorio 8 · Respuestas · E008

## Parte B · C01 · La sesión bloqueadora
1. En `docs/bitacora/lab8/evidencia/casos/20261202T175828Z_C01_diagnosticar.txt`, bloqueaba SID 47, SERIAL# 34074 (U8, `pantalla-ana`), en estado `INACTIVE` desde hacía 28 s (`LAST_CALL_ET = 28`), con bloqueo `TX` `X(6)` sobre la fila `id_cuenta = 1` (Ana). Esperaban 3 sesiones (SID 57, 223 y 226) en `enq: TX - row lock contention`.
2. Subir el aislamiento no permite escribir sobre filas bloqueadas y reiniciar tumba la BD. `MAX_IDLE_BLOCKER_TIME` limita los minutos que una sesión inactiva retiene bloqueos; se fijó a 5 minutos (`docs/bitacora/lab8/evidencia/casos/20261202T175836Z_C01_solucionar.txt`).

## Parte B · C02 · El interbloqueo (ORA-00060)
1. En `FREE_ora_2716.trc` (`docs/bitacora/lab8/evidencia/casos/20261202T180158Z_C02_diagnosticar.txt`), la sesión 220 (serial 21536) retenía `TX-00010020...` (X) y pedía `TX-0006001B...` (X), mientras la sesión 16 (serial 62676) retenía `TX-0006001B...` (X) y pedía `TX-00010020...` (X).
2. Oracle deshace solo la sentencia que detectó el deadlock (no toda la transacción). Bloquear en orden fijo (`ORDER BY id_cuenta FOR UPDATE`, `20261202T180204Z_C02_solucionar.txt`) evita ciclos.

## Parte B · C03 · La clave ajena sin índice
1. En `20261202T180446Z_C03_diagnosticar.txt`, el DELETE (SID 17) esperaba en `enq: TX - row lock contention` pidiendo `REQUEST = S(4)` con `ROW_WAIT_OBJ#` apuntando a la tabla hija `MOVIMIENTO`.
2. Antes del índice quedaba bloqueado indefinidamente; tras crear `IX_MOV_CUENTA` en 3.43 s (`20261202T180501Z_C03_solucionar.txt`), tardó `00:00:00.00` (`20261202T180516Z_C03_validar.txt`). Se usó `ONLINE` para no bloquear DML concurrentes.

## Parte B · C04 · La actualización perdida
1. Saldo esperado: 1300; obtenido: 1200 (`20261202T180725Z_C04_diagnosticar.txt`). Secuencia: T1 lee 1000 -> T2 lee 1000 -> T1 escribe 1100 (COMMIT) -> T2 escribe 1200 (COMMIT, pisa T1).
2. `FOR UPDATE` serializa desde la lectura (tardó 3 s en 3 ingresos, `20261202T180739Z_C04_validar.txt`); `UPDATE` atómico evita bloqueos largos; control optimista no bloquea al leer pero exige reintentos.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. SID 38 (`L8-C09`, `cobros`, `INACTIVE` 13 s) tenía bloqueo `RX(3)` en `PAGO_PENDIENTE` y `DDL_LOCK_TIMEOUT = 0` (`20261202T181136Z_C09_diagnosticar.txt`).
2. `SKIP LOCKED` tomó filas 3, 4, 5 y 6 (4 filas); con `DDL_LOCK_TIMEOUT = 60` esperó 5.61 s (`20261202T181147Z_C09_solucionar.txt`). `NOWAIT` falla al instante, `WAIT n` espera `n` s y `SKIP LOCKED` salta filas bloqueadas.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. En `20261202T175250Z_C13_diagnosticar.txt`, tras `ROLLBACK TO` quedaron 501=900 y 502=1000; tras el arreglo (`20261202T175257Z_C13_validar.txt`), 501=900, 502=1100 y 503=0. `ROLLBACK TO` deshace solo lo posterior y mantiene la transacción abierta (`10.0.706`).
2. S2 (SID 223) ya esperaba el TX de S1 y no despierta hasta fin de transacción; S3 entró después y obtuvo la fila 502. `UPDATE` toma `RX(3)`, incompatible con `SHARE` (`S(4)`, `ORA-00054`) y compatible con `ROW SHARE` (`RS(2)`).

## Parte B · C14 · Lectura consistente del cuadre
1. Con `READ COMMITTED` cambia por consistencia a nivel de sentencia; con `SERIALIZABLE` (`20261202T182039Z_C14_diagnosticar.txt`) y `READ ONLY` (`20261202T182052Z_C14_validar.txt`) dio `DIFERENCIA=0`.
2. El `UPDATE` dio `ORA-01456`. Alargar `READ ONLY` retiene reconstrucción de undo y arriesga `ORA-01555`.

## Parte C · C05 · ORA-01555
1. `UNDO_L8` tenía 10 MB, `AUTOEXTENSIBLE = NO`, `UNDO_RETENTION = 900` s; en `V$UNDOSTAT` `TUNED_UNDORETENTION` bajó a 70 s y `SSOLDERRCNT = 1`, fallando a las 18:30:45 con `ORA-01555` (`20261202T183118Z_C05_diagnosticar.txt`).
2. Lo sufre el lector largo y lo provocan los DML que sobrescriben undo `UNEXPIRED`. `RETENTION GUARANTEE` impediría reutilizar undo y provocaría `ORA-30036` al llenarse.

## Parte C · C06 · ORA-30036
1. En `20261202T183516Z_C06_diagnosticar.txt`, `UNDO_L8` tenía 10 MB (`8.4 MB` `UNEXPIRED`, `NOSPACEERRCNT = 1`). Tras ampliar, la carga usó `USED_UBLK = 5651` bloques (`44.1 MB`, `20261202T183554Z_C06_validar.txt`).
2. Hacer `COMMIT` por lotes rompe la atomicidad y favorece `ORA-01555`; solo es aceptable en procesos batch reanudables e idempotentes.

## Parte C · C12 · Recuperación de la instancia
1. Tras `SHUTDOWN ABORT`, cuenta 1 quedó en 1111 (confirmada) y cuenta 2 en 1000 (deshecha) (`20261202T185432Z_C12_validar.txt`). Alert log (`20261202T185423Z_C12_solucionar.txt`): `Started redo application at` / `Completed redo application of 0.02MB` / `Completed crash recovery at`.
2. Roll forward aplica redo desde el último checkpoint y rollback deshace transacciones sin commit usando undo. No hizo falta restaurar backups porque los ficheros estaban íntegros.

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN: `15518791`; filas cuenta 77 antes: 20, después: 0, recuperadas `AS OF SCN`: 20 (`20261202T184401Z_C15_diagnosticar.txt`). Recuperable mientras el undo no se sobrescriba (`UNDO_RETENTION = 900` s).
2. Redo en `U8.L8_TMP`: `124776` bytes con `TEMP_UNDO_ENABLED = FALSE` frente a `280` bytes con `TRUE`. Al cambiar a `UNDO_L8B`, sus 10 segmentos pasaron a `ONLINE` y los 10 de `UNDOTBS1` a `OFFLINE`.

## Parte D · Incidente 1 · INC-807
- **Síntoma (con números):** `ALTER TABLE pago_pendiente MODIFY (estado VARCHAR2(15))` fallaba con `ORA-00054`; `ESTADO` seguía en 10 y había 1 sesión bloqueando (`docs/bitacora/lab8/evidencia/incidentes/20261203T123318Z_INC-807_verificar.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** `t8.sh locks PAGO_PENDIENTE`, `V$LOCKED_OBJECT`, `V$SESSION` y `V$PARAMETER`, detectando SID 20, SERIAL# 32792 (`U8`, `INC-807`, `INACTIVE`, `LAST_CALL_ET = 765` s).
- **Causa raíz:** `ddl_lock_timeout = 0` y una sesión inactiva huérfana reteniendo bloqueo DML sobre `PAGO_PENDIENTE`.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER SYSTEM KILL SESSION '20,32792' IMMEDIATE;` para liberar el bloqueo huérfano, seguido de `ALTER SESSION SET ddl_lock_timeout = 60;` y `ALTER TABLE pago_pendiente MODIFY (estado VARCHAR2(15));`.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261203T124014Z_INC-807_verificar.txt` (ESTADO a 15 y 0 sesiones bloqueando).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** `MAX_IDLE_BLOCKER_TIME = 5` y `DDL_LOCK_TIMEOUT = 60` en despliegues; se acepta deshacer transacciones inactivas tras 5 min.

## Parte D · Incidente 2 · INC-808
- **Síntoma (con números):** `SELECT COUNT(*) FROM u8.v_campana;` devolvía 0 filas sin error (`docs/bitacora/lab8/evidencia/incidentes/20261203T124137Z_INC-808_romper.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** Consulta de `U8.SEGMENTO_VETADO` (PREMIUM: 1, NULL: 1) y revisión de `USER_VIEWS` para `V_CAMPANA`.
- **Causa raíz:** `NOT IN (SELECT segmento FROM u8.segmento_vetado)` evalúa a `UNKNOWN` en SQL cuando la subconsulta devuelve un `NULL`.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `CREATE OR REPLACE VIEW u8.v_campana AS SELECT c.id_cliente, c.nombre FROM u8.cliente c WHERE c.segmento IS NOT NULL AND NOT EXISTS (SELECT 1 FROM u8.segmento_vetado sv WHERE sv.segmento = c.segmento);` para evitar el `NULL` sin borrar datos.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261203T124323Z_INC-808_verificar.txt` (1200 clientes y 1 NULL preservado).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Usar siempre `NOT EXISTS` en lugar de `NOT IN` sobre columnas anulables; se acepta mayor verbosidad SQL a cambio de evitar resultados vacíos silenciosos.

## Parte E · Reflexión
1. El caso más frecuente en aplicaciones reales es C04 (actualización perdida) junto con C01 (sesiones bloqueadoras inactivas); ahora aplicaría `UPDATE` atómicos o `SELECT ... FOR UPDATE` con `MAX_IDLE_BLOCKER_TIME` activo.
2. En C07 / INC-808 (`NOT IN` y `NULL`) se comprueba cómo la lógica trivaluada de SQL vacía una vista sin lanzar errores cuando entra un `NULL`, y cómo `NOT EXISTS` lo resuelve.
