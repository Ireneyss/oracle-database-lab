# Laboratorio 8 · Respuestas · E066

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?
2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

**Respuesta 1.** En el árbol de t8 bloqueos la raíz era la sesión 62,42164 (U8, módulo L8-C01, acción pantalla-ana), en estado INACTIVE desde hacía 584 s y con el evento SQL*Net message from client: no estaba haciendo nada, solo esperaba a que el usuario volviera. Su última sentencia fue el UPDATE cuenta SET saldo = saldo - 10 de Ana, que nunca se confirmó (en el diagnóstico, LAST_CALL_ET = 529 s). Debajo esperaban 3 sesiones (55, 199 y 221, las tres transferencias) en enq: TX - row lock contention sobre CUENTA, en la fila de la cuenta 1. En V$LOCK la 62 tenía el TX en X(6) con BLOCK = 1 y las otras tres lo pedían en X(6) (docs/bitacora/lab8/evidencia/herramientas/20261203T144936Z_t8_bloqueos.txt y docs/bitacora/lab8/evidencia/casos/20261203T144842Z_C01_diagnosticar.txt).

**Respuesta 2.** No es un problema de aislamiento: cualquier escritor toma el bloqueo TX de la fila en cualquier nivel, y subirlo a SERIALIZABLE no hace que la fila se libere antes, porque solo se libera cuando la transacción de Ana termina. Reiniciar la base sí soltaría el bloqueo, pero tirando a todos los usuarios y deshaciendo todo lo que estuviera en marcha, cuando el problema era una sola sesión abandonada. Lo correcto fue terminar solo esa sesión (ALTER SYSTEM KILL SESSION '62,42164' IMMEDIATE): las tres transferencias confirmaron y la cuenta 1 quedó en 1015 = 1000 + 3 × 5, porque el −10 de Ana se deshizo (y hay que avisarla). La causa real es tener una transacción abierta mientras el usuario piensa. MAX_IDLE_BLOCKER_TIME (26ai, en minutos) termina automáticamente una sesión INACTIVE que lleva más de ese tiempo bloqueando a otras; puse 5 minutos y validar lo dio por bueno (docs/bitacora/lab8/evidencia/casos/20261203T144956Z_C01_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261203T144957Z_C01_validar.txt). Después observar lo devolvió a 0 para que los demás casos puedan provocar sus bloqueos.

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.
2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

**Respuesta 1.** Las dos filas del grafo fueron:
`TX-0002001F-00000384-CE1992F3-00000000  82  62  X  24002  83  221  X  30620`
`TX-00060006-00000316-CE1992F3-00000000  83  221  X  30620  82  62  X  24002`
Cada fila es el bloqueo TX de una transacción. En la primera, la sesión 62 tenía la fila (holds X) y la 221 la esperaba (waits X); en la segunda, al revés: la 221 tenía la otra fila y la 62 la pedía. Es justo el cruce del lote: L1 bloqueó la 201 y quería la 202, y L2 bloqueó la 202 y quería la 201, así que ninguna podía seguir. Oracle detectó el ciclo y L1 recibió el ORA-00060 en su segundo UPDATE (línea 5 de L8_TRANSFERIR); el alert log lo registra a las 14:51:32 con la traza FREE_ora_3089.trc (docs/bitacora/lab8/evidencia/casos/20261203T145132Z_C02_provocar.txt y docs/bitacora/lab8/evidencia/casos/20261203T145134Z_C02_diagnosticar.txt).

**Respuesta 2.** Oracle deshace solo la sentencia de la víctima que se quedó en el ciclo (el segundo UPDATE de L1), no su transacción entera: el primer UPDATE de L1 seguía pendiente y fue el manejador del lote el que hizo ROLLBACK. Por eso quedaron 201 = 1020 y 202 = 980 (solo se aplicó la transferencia de L2) y la suma seguía en 2000, pero faltaba una transferencia (docs/bitacora/lab8/evidencia/casos/20261203T145133Z_C02_entender.txt). El orden fijo lo evita porque con el cursor ORDER BY id_cuenta FOR UPDATE las dos transferencias bloquean primero la 201 y después la 202: la segunda se queda esperando en la 201 sin tener nada bloqueado, así que no se puede cerrar un ciclo, solo se forma una cola corta. Al repetir el lote no hubo ningún ORA-00060, las dos terminaron en OK (la segunda unos 2 s después de la primera) y quedaron 201 = 1010 y 202 = 990 (docs/bitacora/lab8/evidencia/casos/20261203T145239Z_C02_validar.txt).

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?
2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

**Respuesta 1.** El DELETE de la cuenta 10003 (que tenía 0 movimientos) estaba en enq: TX - row lock contention esperando a la sesión 207, la cafetería, que estaba INACTIVE con un INSERT de la cuenta 55 sin confirmar. En V$LOCK, la sesión de la baja (62) pedía el TX de la cafetería en modo S(4) (REQUEST = S(4)), y su ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, una tabla en la que el DELETE no toca ninguna fila. La cafetería tenía MOVIMIENTO en RX(3) por su INSERT. La consulta de claves ajenas lo confirmó: FK_MOV_CUENTA (MOVIMIENTO.ID_CUENTA hacia PK_CUENTA) no tenía índice. En versiones anteriores la misma causa se vería como enq: TM - contention (docs/bitacora/lab8/evidencia/casos/20261203T145457Z_C03_entender.txt y docs/bitacora/lab8/evidencia/casos/20261203T145459Z_C03_diagnosticar.txt).

**Respuesta 2.** Sin el índice, el DELETE no terminaba: seguía esperando más de un minuto, todo el rato que la cafetería tuvo su transacción abierta, hasta que solucionar terminó las dos sesiones. Con el índice IX_MOV_CUENTA, el mismo DELETE, con el INSERT de la cafetería todavía abierto, tardó 0,01 s y no quedó nadie esperando (docs/bitacora/lab8/evidencia/casos/20261203T145613Z_C03_validar.txt). Con el índice, Oracle comprueba si la cuenta tiene hijos mirando el índice y no necesita esperar a las transacciones abiertas en MOVIMIENTO. Lo creé ONLINE porque un CREATE INDEX normal bloquea la tabla para DML mientras se construye, y en producción eso pararía todos los apuntes de movimientos; con ONLINE la aplicación sigue escribiendo (solo espera a que terminen las transacciones que ya estaban abiertas). Aquí tardó 1,20 s (docs/bitacora/lab8/evidencia/casos/20261203T145605Z_C03_solucionar.txt).

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.
2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

**Respuesta 1.** Esperaba 1300 (1000 + 3 × 100) y obtuve 1100, sin ningún error ni ninguna espera (docs/bitacora/lab8/evidencia/casos/20261203T145702Z_C04_entender.txt). El procedimiento lee el saldo sin FOR UPDATE, espera 1 s de antifraude y escribe un valor absoluto (v_saldo + 100). La secuencia fue:
- 0,4 s: I1 lee 1000
- 0,9 s: I2 lee 1000
- 1,3 s: I3 lee 1000 (I1 todavía no ha confirmado)
- 1,4 s: I1 escribe 1000 + 100 = 1100 y confirma
- 1,9 s: I2 escribe 1000 + 100 = 1100 y confirma, pisando a I1
- 2,3 s: I3 escribe 1000 + 100 = 1100 y confirma, pisando a I2

En el diagnóstico había 0 sesiones esperando un TX y ORA_ROWSCN = 7466856 (14:57:01) señalaba el último ingreso, el que «ganó». Las vistas de bloqueos no lo ven porque nadie esperó a nadie: el fallo está en el código (docs/bitacora/lab8/evidencia/casos/20261203T145703Z_C04_diagnosticar.txt).

**Respuesta 2.** Con SELECT ... FOR UPDATE (bloqueo pesimista) cada ingreso bloquea la fila al leerla, así que el siguiente espera y lee el saldo ya actualizado: el resultado es correcto aunque haya que decidir algo con el valor leído, como el antifraude. Lo que pierdo es concurrencia: los tres ingresos se pusieron en cola y tardaron 3 s en total, y si la transacción se alarga puede acabar como en C01 (docs/bitacora/lab8/evidencia/casos/20261203T145744Z_C04_validar.txt). El UPDATE atómico (saldo = saldo + 100) es el más simple y rápido, porque el bloqueo solo dura el UPDATE, pero solo sirve si no hace falta mirar el saldo antes de decidir. El control optimista con versión no bloquea mientras se piensa (va bien para pantallas web): el UPDATE lleva WHERE version = :v_leida y, si devuelve 0 filas, es que alguien cambió la fila antes. A cambio, hay que programar los reintentos, y con mucha contención se reintenta mucho.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?
2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

**Respuesta 1.** Cuando falló el ALTER TABLE, PAGO_PENDIENTE la tenía la sesión 54 (MODULE = L8-C09, ACTION = cobros), en estado INACTIVE desde hacía 5 s y con LOCKED_MODE = RX(3): era el proceso de cobros, que había reservado los pagos 1 y 2 con SELECT ... FOR UPDATE y no había terminado. DDL_LOCK_TIMEOUT valía 0, así que el DDL no esperó nada: falló al instante con ORA-00054 sobre el TM de la tabla (objeto 74596). El segundo trabajador también falló al momento, porque usaba NOWAIT: ORA-00054 sobre el TX de la fila, con ORA-40097 y la transacción 2.8.904 que la tenía (docs/bitacora/lab8/evidencia/casos/20261203T145849Z_C09_entender.txt y docs/bitacora/lab8/evidencia/casos/20261203T145850Z_C09_diagnosticar.txt).

**Respuesta 2.** Con SKIP LOCKED, el segundo cobrador cogió los pagos 3, 4, 5 y 6 (de 30, 40, 50 y 60 €) y saltó el 1 y el 2, que estaban ocupados, sin esperar ni fallar. El ALTER TABLE, con DDL_LOCK_TIMEOUT = 60 en su sesión, esperó 5,10 s hasta que terminó el cobro y entonces cambió la columna (docs/bitacora/lab8/evidencia/casos/20261203T150109Z_C09_solucionar.txt). Al validar, ESTADO era VARCHAR2(12) y ninguna sesión tenía PAGO_PENDIENTE bloqueada (docs/bitacora/lab8/evidencia/casos/20261203T150110Z_C09_validar.txt). Las diferencias: NOWAIT falla al instante con ORA-00054 si la fila está ocupada; WAIT n espera como mucho n segundos y luego falla (como el WAIT 5 de C01); SKIP LOCKED no espera ni falla, devuelve solo las filas libres, que es lo que necesita una cola de trabajo con varios trabajadores. Las tres son de SELECT ... FOR UPDATE; para un DDL lo que sirve es DDL_LOCK_TIMEOUT.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?
2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

**Respuesta 1.** Antes del arreglo, la comisión falló con ORA-02290 (CK_SALDO_NO_NEGATIVO) porque la 503 estaba a 0, y el ROLLBACK del manejador se llevó también el pago: los saldos se quedaron en 501 = 1000, 502 = 1000 y 503 = 0 (docs/bitacora/lab8/evidencia/casos/20261203T143258Z_C13_entender.txt). Con el SAVEPOINT antes de la comisión quedaron 501 = 900, 502 = 1100, 503 = 0 y una comisión pendiente de 2 € (docs/bitacora/lab8/evidencia/casos/20261203T143633Z_C13_validar.txt). ROLLBACK TO SAVEPOINT deshace solo lo que se hizo después del savepoint y suelta esos bloqueos; lo de antes sigue pendiente (en el diagnóstico, el cargo a la 501 se quedó en 900 y la 502 volvió a 1000). La transacción sigue abierta porque ROLLBACK TO no la termina: después de hacerlo, LOCAL_TRANSACTION_ID seguía devolviendo 9.26.866. Solo un COMMIT o un ROLLBACK la cierran (docs/bitacora/lab8/evidencia/casos/20261203T143358Z_C13_diagnosticar.txt).

**Respuesta 2.** S2 (SID 221) se puso a esperar la 502 antes del ROLLBACK TO, y en el segundo 6,5, con el ROLLBACK TO ya hecho, seguía en enq: TX - row lock contention con BLOCKING_SESSION = 222 (S1). No estaba esperando la fila en sí, sino a que terminara la transacción de S1, y esa seguía abierta; por eso no avanzó hasta el segundo 10,7, cuando S1 terminó. S3 llegó después, con la fila ya liberada, y la cogió al instante con FOR UPDATE NOWAIT. El UPDATE dejó la tabla CUENTA en TM RX(3). SHARE (S(4)) no deja que nadie más modifique la tabla, así que choca con RX y con NOWAIT dio ORA-00054; ROW SHARE (RS(2)) sí convive con RX y lo consiguió sin esperar (docs/bitacora/lab8/evidencia/casos/20261203T143358Z_C13_diagnosticar.txt).

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?
2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

**Respuesta 1.** Con READ COMMITTED salió DIFERENCIA=500; con SERIALIZABLE, DIFERENCIA=0; y con READ ONLY, también DIFERENCIA=0 (docs/bitacora/lab8/evidencia/casos/20261203T150150Z_C14_entender.txt, docs/bitacora/lab8/evidencia/casos/20261203T150155Z_C14_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261203T150601Z_C14_validar.txt). Cambia porque en READ COMMITTED la consistencia es por sentencia: cada SELECT ve lo confirmado cuando empieza esa sentencia. La primera suma se hizo antes del ingreso y la segunda después de que se confirmara (en el segundo 1,5), así que la segunda ya veía los 500 €: cada suma es correcta por separado, pero el informe junta dos fotos distintas (lectura no repetible). Con SERIALIZABLE y con READ ONLY la consistencia es por transacción: todas las consultas ven la foto del principio de la transacción, y Oracle reconstruye con el undo (UNDOTBS1, retención de 900 s) los bloques que cambiaron después.

**Respuesta 2.** El UPDATE dentro de la transacción READ ONLY dio ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction (docs/bitacora/lab8/evidencia/casos/20261203T150155Z_C14_diagnosticar.txt). Por eso elegí READ ONLY para el informe y no SERIALIZABLE: da la misma foto y además deja claro que el informe no escribe. No bloquea a nadie: en validar el ingreso se confirmó igual (la cuenta 1 quedó en 1500) y no hubo ninguna sesión esperando. El precio de alargar una transacción de solo lectura es el undo: cuanto más dura, más antigua es su foto y más tiempo hay que conservar el undo de todo lo que cambian los demás para poder reconstruirla. Si ese undo se reutiliza antes de que termine, la consulta falla con ORA-01555 (como en C05). Por eso el informe tiene que ser corto, la retención tiene que cubrir lo que dura, y hay que cerrarlo con COMMIT.

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

**Respuesta 1.** El undo de la PDB era UNDO_L8, de 10 MB y con AUTOEXTENSIBLE = NO (MAX_MB = 0, no podía crecer), y UNDO_RETENTION = 900 s (docs/bitacora/lab8/evidencia/casos/20261203T150743Z_C05_provocar.txt). Los lotes terminaron en 1,06 s y el informe, que había leído 1 fila y se paró 20 s, falló con ORA-01555 a los 20,19 s (segmento _SYSSMU18_2000291768$) (docs/bitacora/lab8/evidencia/casos/20261203T150805Z_C05_entender.txt). En V$UNDOSTAT, la franja de las 15:07 tenía SSOLDERRCNT = 1 (el ORA-01555 del informe), NOSPACEERRCNT = 0 y 6170 bloques de undo generados, unos 48 MB en un tablespace de 10 MB, con los 9 MB en UNEXPIRED. MAXQUERYLEN salió 0 porque el informe falló antes de terminar y no llegó a registrarse como consulta larga. Lo que más lo explica es TUNED_UNDORETENTION: en esa franja bajó a 9 s. Con el fichero fijo, Oracle solo podía guardar unos 9 s de undo, aunque la retención fuera 900, y el informe necesitaba 20 (docs/bitacora/lab8/evidencia/casos/20261203T150806Z_C05_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261203T150916Z_C05_observar.txt).

**Respuesta 2.** El error lo sufre el lector, el informe: su cursor lee la foto del SCN en el que se abrió y, para reconstruir los bloques que los lotes iban cambiando, necesita el undo de esos cambios. Lo provocan los escritores, los lotes, que generaban undo y confirmaban cada 1000 filas, junto con un undo demasiado pequeño: al confirmar, ese undo deja de ser necesario para ellos y, como no cabía, Oracle lo reutilizó antes de que el informe lo leyera. Confirmar más a menudo lo empeora. Lo arreglé dando espacio para cumplir la retención (200 MB con autoextensión) y subiendo UNDO_RETENTION a 1800 s: con los mismos lotes, el informe terminó con 200000 filas leídas (docs/bitacora/lab8/evidencia/casos/20261203T150852Z_C05_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261203T150914Z_C05_validar.txt). RETENTION GUARANTEE no es gratis porque obliga a Oracle a no reutilizar nunca el undo UNEXPIRED: protege al lector, pero si el undo se llena, los que escriben fallan con ORA-30036 (como en C06).

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

**Respuesta 1.** La carga necesitaba 5651 bloques de undo (V$TRANSACTION.USED_UBLK), que son 44,1 MB (docs/bitacora/lab8/evidencia/casos/20261203T151037Z_C06_validar.txt). Cuando falló, el undo de la PDB era UNDO_L8, de 10 MB fijos (AUTOEXTENSIBLE = NO), y estaba casi lleno: 8,4 MB UNEXPIRED y solo 0,6 MB EXPIRED. El UPDATE de las 200000 filas falló a los 0,57 s con ORA-30036: unable to extend segment by 8 in undo tablespace 'UNDO_L8', y V$UNDOSTAT lo contó en NOSPACEERRCNT = 1. La retención era NOGUARANTEE; con GUARANTEE ni siquiera se habría podido reutilizar el UNEXPIRED (docs/bitacora/lab8/evidencia/casos/20261203T151004Z_C06_entender.txt y docs/bitacora/lab8/evidencia/casos/20261203T151005Z_C06_diagnosticar.txt). Es decir, la transacción necesitaba más de cuatro veces el undo que había. Con 200 MB y autoextensión cupo (docs/bitacora/lab8/evidencia/casos/20261203T151035Z_C06_solucionar.txt).

**Respuesta 2.** Ahora la carga es atómica: si falla, la sentencia se deshace entera y no queda nada a medias (en entender, después del ORA-30036, la tabla seguía como estaba). Si la partiera en lotes con COMMIT, cada lote ya confirmado se quedaría hecho aunque fallara uno posterior, y la tabla podría quedar medio actualizada. Habría que saber hasta dónde llegó y relanzar desde ahí. Además, cada COMMIT deja libre ese undo, y eso es justo lo que hacía fallar al informe de C05 con ORA-01555: el problema pasa a los lectores. Lo aceptaría si la carga se puede reanudar (por ejemplo, por rangos de id, apuntando el último lote hecho en una tabla de control), si a nadie le importa ver la tabla a medias mientras dura (en una ventana de mantenimiento sin informes largos), o si la transacción es tan grande que no es razonable dimensionar el undo para ella.

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

**Respuesta 1.** Antes de la caída, la cuenta 1 se puso a 1111 con COMMIT y la cuenta 2 a 2222 sin COMMIT (docs/bitacora/lab8/evidencia/casos/20261203T151244Z_C12_provocar.txt). Después del STARTUP, la cuenta 1 seguía en 1111 y la cuenta 2 había vuelto a 1000 (docs/bitacora/lab8/evidencia/casos/20261203T151320Z_C12_validar.txt). La 1 sobrevive porque el COMMIT no termina hasta que LGWR escribe su redo en los ficheros de redo en línea: eso es la durabilidad. La 2 no tenía COMMIT, así que en la recuperación se deshizo con el undo: eso es la atomicidad. Las líneas del alert log que lo prueban son, de la caída, «Shutting down Oracle instance (abort) (OS id: 7085)» e «Instance terminated by USER, PID = 7085» (docs/bitacora/lab8/evidencia/casos/20261203T151247Z_C12_diagnosticar.txt); y del arranque, «Crash Recovery excluding pdb 2 which was cleanly closed», «15:13:14 Started redo application at», «15:13:14 Completed redo application of 53.54MB» y «15:13:14 Completed crash recovery at» (docs/bitacora/lab8/evidencia/casos/20261203T151318Z_C12_solucionar.txt).

**Respuesta 2.** El roll forward usa el redo: Oracle aplica todo el redo en línea desde el último checkpoint (aquí 53,54 MB, porque antes había hecho las cargas de C05 y C06), y rehace también lo no confirmado, incluidos el 2222 de la cuenta 2 y los propios bloques de undo. Con eso la base queda como estaba justo antes de la caída y se puede abrir. Después viene el rollback con el undo: SMON, y las sesiones que se encuentran esas filas, deshacen las transacciones que no tenían COMMIT, y por eso la cuenta 2 volvió a 1000. No hubo que restaurar nada porque no se perdió ni se dañó ningún fichero: solo murió la instancia (la memoria y los procesos), y los ficheros de datos y los redo en línea estaban enteros. Restaurar haría falta si se perdiera un fichero (recuperación del medio, Tema 9). En observar, FAST_START_MTTR_TARGET estaba a 0 y ESTIMATED_MTTR era de 3 s (docs/bitacora/lab8/evidencia/casos/20261203T151321Z_C12_observar.txt).

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

**Respuesta 1.** El SCN anotado antes del borrado fue 8472825, y en ese momento la cuenta 77 tenía 20 movimientos (docs/bitacora/lab8/evidencia/casos/20261203T151405Z_C15_provocar.txt). Después del DELETE confirmado tenía 0, y ROLLBACK ya no servía (docs/bitacora/lab8/evidencia/casos/20261203T151407Z_C15_entender.txt). La consulta AS OF SCN 8472825 seguía viendo las 20 filas, porque las leía del undo (docs/bitacora/lab8/evidencia/casos/20261203T151410Z_C15_diagnosticar.txt). Recuperé las 20 con INSERT ... SELECT ... FROM movimiento AS OF SCN 8472825 WHERE id_cuenta = 77, con sus importes, conceptos y fechas (el ID se genera de nuevo porque es IDENTITY), y validar dio 20 (docs/bitacora/lab8/evidencia/casos/20261203T151458Z_C15_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261203T151500Z_C15_validar.txt). Las habría podido recuperar mientras el undo de ese DELETE siguiera en el tablespace: con UNDO_RETENTION = 900 s, unos 15 minutos desde el COMMIT del borrado. Como la retención es NOGUARANTEE, podría ser menos si el undo necesitara ese espacio. Pasado ese tiempo, la consulta flashback daría ORA-01555 y ya habría que restaurar.

**Respuesta 2.** La misma carga de 20000 filas en la tabla temporal L8_TMP generó 124816 bytes de redo con TEMP_UNDO_ENABLED = FALSE y solo 280 bytes con TEMP_UNDO_ENABLED = TRUE. Con TRUE, el undo de la tabla temporal se guarda en el tablespace temporal en lugar de en el undo normal, y como TEMP no genera redo, casi desaparece. Al cambiar UNDO_TABLESPACE a UNDO_L8B en caliente, los 10 segmentos de UNDOTBS1 pasaron a OFFLINE y los 10 de UNDO_L8B a ONLINE: solo hay un undo activo por PDB (docs/bitacora/lab8/evidencia/casos/20261203T151410Z_C15_diagnosticar.txt). No salió PENDING OFFLINE porque no había transacciones abiertas en UNDOTBS1; si las hubiera, sus segmentos se quedarían en PENDING OFFLINE hasta que terminaran, y hasta entonces no se podría borrar ese tablespace. Después volví a UNDOTBS1 y se borró UNDO_L8B (docs/bitacora/lab8/evidencia/casos/20261203T151458Z_C15_solucionar.txt).

## Parte D · Incidente 1 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte D · Incidente 2 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
