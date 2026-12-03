He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E066

## Entrada 1
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
vamos a comprobar que todo este correcto antes de empezar el laboratorio
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
SELECT status, version_full, TO_CHAR(startup_time,'YYYY-MM-DD HH24:MI') arranque FROM v$instance;
SELECT name, open_mode FROM v$pdbs;
SELECT log_mode FROM v$database;
SELECT ROUND(NVL(SUM(percent_space_used),0)) fra_pct FROM v$recovery_area_usage;
ALTER SESSION SET CONTAINER = FREEPDB1;
SELECT name, value FROM v$parameter WHERE name IN ('undo_tablespace','undo_retention','max_idle_blocker_time','ddl_lock_timeout','optimizer_index_cost_adj','shared_pool_size');
SELECT COUNT(*) sesiones_t6 FROM v$session WHERE username IN ('T6','T6_APP');
SELECT COUNT(*) disparadores_t6 FROM dba_triggers WHERE owner IN ('T6','T6_APP') AND trigger_name LIKE 'TRG_SESION%';
```
Además de las comprobaciones de Git y del entorno (tags, git status, archivos de agente, ESTUDIANTE, .env ignorado, espacio en disco y docker ps), que están en el mismo archivo de evidencia.
- **Dónde lo usé (parte, script o pregunta):** antes de la Parte A, apartado 2 (prerrequisitos)
- **Propósito (para qué lo necesitaba):** asegurarme de que partía de un estado limpio: el Lab 7 cerrado en Git y la base sin restos del Lab 7 que pudieran estorbar a los casos de bloqueos y undo
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** la primera consulta mira si la instancia está abierta, la versión y cuándo arrancó; la segunda, si FREEPDB1 está en READ WRITE; la tercera, si estoy en ARCHIVELOG o NOARCHIVELOG; la cuarta, cuánto ocupa la FRA. Luego me cambio a la PDB y miro los parámetros que usa el Lab 8 (el undo, la retención, MAX_IDLE_BLOCKER_TIME y DDL_LOCK_TIMEOUT, que tienen que estar a 0) y dos que toqué en el Lab 7 (optimizer_index_cost_adj y shared_pool_size). Las dos últimas cuentan si quedan sesiones o el disparador del banco T6 del Lab 7. La primera vez me falló porque Docker Desktop no estaba arrancado; lo arranqué y lo repetí guardando la salida.
- **Evidencia de ejecución:** docs/bitacora/lab8/evidencia/herramientas/20261203T142740Z_comprobacion-inicial.txt

## Entrada 2
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
e0d9f39 (HEAD -> conc/14-concurrencia, origin/conc/14-concurrencia) conc(t8): Part C - C05, C06, C12 and C15 with evidence
12fc5dd conc(t8): Part B - C13, C01-C04, C09 and C14 with evidence
fc1396c chore(conc): add Lab 8 kit
749f627 (tag: lab7-final, origin/main, origin/HEAD, main) Merge pull request #13 from Ireneyss/perf/12-optimizacion
irene@Irene:~/oracle-database-lab$ incidente8 --mios
Alumno E066 (semilla 66). Tus incidentes del Laboratorio 8:
   INC-806  Los ingresos simultáneos en una cuenta no cuadran   (prepara: C04 · 8.3.3 · 8.4.1)
   INC-805  La carga masiva falla con ORA-30036   (prepara: C06 · 8.5.3)
irene@Irene:~/oracle-database-lab$ incidente8 INC-806 romper
incidente8 INC-806 pistas
incidente8 INC-806 verificar
== INC-806 · romper · alumno E066 · semilla 66
Tres ingresos de 100 sobre 1000 en la cuenta 466: saldo 1100 (debe ser 1300)
Roto: el procedimiento U8.INGRESAR está en producción y la cuenta 466 no cuadra.
   evidencia: docs/bitacora/lab8/evidencia/incidentes/20261203T151829Z_INC-806_romper.txt
   Lee el ticket:  incidente8 INC-806 pistas
# INC-806 · Los ingresos simultáneos en una cuenta no cuadran

**Ticket (Atención al cliente, prioridad crítica).** «El cliente de la cuenta 466 recibió tres ingresos de 100 € a la vez y el saldo solo subió 100. No hay ningún error en los registros. El procedimiento en producción es U8.INGRESAR.»

**Lo que ve el usuario.** Saldo final 1100 en lugar de 1300. Ningún error, ninguna espera.

**Por dónde empezar (sin la solución).**
1. Lee el procedimiento: `SELECT text FROM user_source WHERE name = 'INGRESAR' ORDER BY line;`
2. ¿Qué anomalía es? Lee y escribe con un hueco en medio (Tema 8, 8.3.3).
3. Hay al menos dos arreglos correctos: bloquear la fila al leer o que la escritura no dependa de un valor leído antes. Elige uno y explica qué pierdes.
4. Subir a SERIALIZABLE no es gratis: si lo eliges, explica qué hará la aplicación con ORA-08177.

**Hecho cuando** `incidente8 INC-806 verificar` repita los tres ingresos simultáneos y la cuenta 466 termine en 1300.

**Caso que lo prepara:** C04 (actualización perdida).
== INC-806 · verificar · alumno E066 · semilla 66
OK    Incidente INC-806 roto para E066 (semilla 66) el 2026-12-03 15:18 · cuenta 466
   Tres ingresos de 100 sobre 1000 en la cuenta 466: saldo 1200 (debe ser 1300)
FALLO saldo de la cuenta 466 tras tres ingresos simultáneos de 100: hay '1200', se esperaba '1300'
   evidencia: docs/bitacora/lab8/evidencia/incidentes/20261203T151833Z_INC-806_verificar.txt
!! Aún hay comprobaciones en FALLO: sigue el playbook PB-8
irene@Irene:~/oracle-database-lab$ { bash scripts/ops/cabecera.sh INC-806_diagnostico
docker exec -i oralab-26ai sqlplus -s / as sysdba <<'SQL'
SET LINES 150 PAGES 100 FEEDBACK OFF
COL text FORMAT A110
ALTER SESSION SET CONTAINER = FREEPDB1;
SELECT COUNT(*) AS esperando_tx FROM v$session WHERE username = 'U8' AND event LIKE 'enq: TX%';
SELECT line, RTRIM(text, CHR(10)) AS text FROM dba_source WHERE owner = 'U8' AND name = 'INGRESAR' ORDER BY line;
SELECT id_cuenta, saldo, ORA_ROWSCN FROM u8.cuenta WHERE id_cuenta = 466;
EXIT
SQL
} | tee "docs/bitacora/lab8/evidencia/herramientas/$(date -u +%Y%m%dT%H%M%SZ)_INC-806_diagnostico.txt"
== EVIDENCIA alumno=E066 hora=2026-12-03T15:18:36Z origen=INC-806_diagnostico
== EVIDENCIA contenedor=8b68d5c7389b dbid=1509902213 arranque=2026-12-03T15:13:11 scn=8473415

ESPERANDO_TX
------------
           0

      LINE TEXT
---------- --------------------------------------------------------------------------------------------------------------
         1 PROCEDURE    ingresar (p_cuenta NUMBER, p_importe NUMBER) AS
         2   v_saldo NUMBER;
         3 BEGIN
         4   SELECT saldo INTO v_saldo FROM u8.cuenta WHERE id_cuenta = p_cuenta;
         5   DBMS_SESSION.SLEEP(1);                      -- validaciones de la aplicacion (antifraude, limites...)
         6   UPDATE u8.cuenta SET saldo = v_saldo + p_importe WHERE id_cuenta = p_cuenta;
         7   COMMIT;
         8 END;

 ID_CUENTA      SALDO ORA_ROWSCN
---------- ---------- ----------
       466       1200    8473411
irene@Irene:~/oracle-database-lab$
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
CREATE OR REPLACE PROCEDURE u8.ingresar (p_cuenta NUMBER, p_importe NUMBER) AS
  v_saldo NUMBER;
BEGIN
  SELECT saldo INTO v_saldo FROM u8.cuenta WHERE id_cuenta = p_cuenta FOR UPDATE;
  DBMS_SESSION.SLEEP(1);
  UPDATE u8.cuenta SET saldo = v_saldo + p_importe WHERE id_cuenta = p_cuenta;
  COMMIT;
END;
/
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidente INC-806
- **Propósito (para qué lo necesitaba):** arreglar la actualización perdida del procedimiento U8.INGRESAR, que hacía que tres ingresos simultáneos de 100 dejaran la cuenta 466 en 1100 o 1200 en lugar de 1300
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** vuelve a crear el procedimiento con los mismos parámetros (la cuenta y el importe). La primera línea del cuerpo lee el saldo de la cuenta y, con FOR UPDATE, bloquea esa fila, así que otro ingreso a la misma cuenta tiene que esperar a que este termine. La segunda es la pausa de 1 s que simula las validaciones (antifraude, límites). La tercera escribe el saldo leído más el importe; como nadie ha podido cambiarlo mientras tanto, ya no pisa a nadie. El COMMIT confirma y suelta la fila para el siguiente ingreso. Es el mismo arreglo que el de C04: cambia una sola línea respecto al original.
- **Evidencia de ejecución:** docs/bitacora/lab8/evidencia/herramientas/20261203T151912Z_INC-806_arreglo.txt y docs/bitacora/lab8/evidencia/incidentes/20261203T151917Z_INC-806_verificar.txt
