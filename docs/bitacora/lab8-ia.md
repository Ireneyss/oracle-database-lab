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
