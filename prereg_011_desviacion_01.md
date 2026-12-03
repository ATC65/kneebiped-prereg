# Desviación 01 del prerregistro 011: clasificación del periodo en la validez estricta V

**Prerregistro afectado:** `prereg_011.md`, SHA-256 `0ec83627d40b0d28838336164639b6633a18422e07b3b608eee5b640b68638a1`,
etiqueta `prereg-011`, commit `cdf044468f069c9ebaf089ea19222696fee2dd00`.
**Corrida afectada:** `011_KNEE_BIPED_BC_TO_DRL_v3_2.ipynb`, protocolo `ff6495bf7a363345`.
**Fecha de registro:** 3 de diciembre de 2026. Autor: Fidel Trejo Orozco.

Este archivo no modifica `prereg_011.md`, que sigue vigente tal como se etiquetó. Declara un defecto de medición encontrado durante la
corrida, la corrección que se aplicará y cómo se reportarán ambas versiones.

## 1. Qué se conocía al registrar esta desviación

- Referencias BC de las 10 semillas (sin RL).
- Brazo SAC_SCRATCH: 9 de 10 semillas terminadas (V = 0 en las 9).
- **Ningún resultado** de los brazos SAC_BC, SAC_BC_NOANCHOR, PPO_SCRATCH, PPO_BC ni PPO_BC_NOANCHOR, que se ejecutan después de
  SAC_SCRATCH. Las pruebas primarias (X_BC − X_BC_NOANCHOR) dependen solo de brazos aún no observados.

## 2. Defecto

`kb_core.attractor_period(plant, ctrl, x_post, n, tol=1e-6)` itera el mapa de Poincaré y **se detiene en cuanto** se cumple una de dos
pruebas sobre los últimos estados reducidos: diferencias consecutivas < tol (periodo 1) o diferencias alternas < tol (periodo 2).
Cuando la marcha converge al periodo 1 con un multiplicador de Floquet dominante **negativo** de módulo λ > 0.5, las diferencias
alternas decrecen más rápido que las consecutivas (cociente λ / (1 − λ) > 1, con λ el módulo del multiplicador), de modo que la
función declara **periodo 2** mientras la marcha sigue convergiendo, oscilando, al periodo 1. El argumento `n = 300` solo fija el máximo
de iteraciones; el corte temprano decide antes.

El mismo clasificador se usa en `eval_candidate` (condición de periodo 1 de la validez DOE). Por tanto, el defecto afecta a las dos
condiciones de V que dependen del periodo: `period_300 = 1` y `valid = True`.

Evidencia (punto fijo del TEC como estado inicial; iteración del mapa de Poincaré sin corte temprano):

| Política | `attractor_period` (n = 300) | Tras 300 mapas completos | Multiplicador dominante |
|---|---|---|---|
| BC semilla 2024 (referencia de la corrida) | 2 | 1 (diferencia final 10⁻¹⁵) | −0.592 |
| SAC_BC semilla 7 (piloto v3.1) | 2 | 1 (diferencia final 10⁻¹⁵) | −0.852 |
| BC semilla 7 | 1 | 1 | −0.575 |
| SAC_SCRATCH semilla 2024 (corrida) | 2 | 2 (alternas 10⁻¹⁵; consecutivas 0.72) | — (sin punto fijo de periodo 1) |

El defecto no afecta a los periodos 2 genuinos (última fila); sí a las convergencias oscilantes al periodo 1 (primeras dos filas).

**Erratum de los Antecedentes de `prereg_011.md`.** Las menciones a "periodo 2 desde el punto fijo del TEC" de los brazos con arranque BC en
los pilotos v2 y v3/v3.1 provienen de este clasificador y deben leerse como no verificadas: en el caso comprobado (SAC_BC, semilla 7) la marcha
converge al periodo 1. Las predicciones P1–P3 se mantienen tal como se registraron.

## 3. Corrección

**Clasificador corregido `period_full(x0, n, tol = 1e-6)`.**

1. Iterar el mapa de Poincaré de `kb_core` exactamente n veces desde x0, sin corte temprano. Si algún mapa falla o cae: periodo 0.
2. Con los últimos 5 estados reducidos (q1, q̇1, q̇2):
   - periodo 1 si todas las diferencias consecutivas son < tol;
   - si no, periodo 2 si todas las diferencias alternas (r_k − r_(k−2)) son < tol;
   - si no, periodo 0.

**Validez estricta corregida V_c.** V_c = 1 solo si se cumplen a la vez:

1. punto fijo de periodo 1 con residuo ≤ 10⁻⁸ y ρ < 1 (sin cambios);
2. `period_full` = 1 con n = 300 desde el punto fijo del TEC;
3. la condición de tarea `task_ok` de `eval_candidate` sin cambios (viabilidad, velocidad y zancada ≥ 90 % de las del TEC, CoP
   factible, saturación ≤ 5 %), con su condición de periodo reemplazada por `period_full` = 1 con n = 300 desde `sim['x_end']`, el
   estado al final de sus zancadas nominales. Si `eval_candidate` falla (defecto conocido `'list' object has no attribute 'size'`), la condición 3 no se cumple,
   igual que en el prerregistro.

**Cálculo.** A posteriori, sin reentrenar: un cuaderno aparte lee `actor_layers.npz` de cada corrida terminada y las BC de referencia,
verifica sus huellas contra `result.json` y el manifiesto del 011, y calcula `period_full` y V_c para las 10 referencias BC y las
60 corridas. No escribe en la carpeta de la corrida. El código y su resultado se publicarán con el resto del análisis.

## 4. Reporte

- Se reportarán **las dos versiones**, V (prerregistrada) y V_c (corregida), en todas las tablas y en las pruebas primarias y
  secundarias, con las mismas pruebas, familias, corrección de Holm y regla de veredicto de `prereg_011.md`.
- La inferencia sobre V_c se declarará como **desviación del prerregistro**, registrada antes de observar los brazos que la prueba
  primaria compara. Si V y V_c llevan a veredictos distintos, se reportarán ambos y se discutirá la diferencia; no se ocultará ninguno.
- S_state, G, E⊥ y las demás métricas no cambian.
- Las predicciones P1–P3 no se modifican.
