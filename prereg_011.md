# Prerregistro — 011_BC_TO_DRL (corrida v2.4, kb_core 2.3.1-B, kb_cov 1.0, kb_drl 1.1)

Ajuste fino por aprendizaje por refuerzo (SAC y PPO) de las políticas BC DART 5 % del 004, con y sin ancla a la BC, frente a
aprendizaje desde cero. Cuaderno: `011_KNEE_BIPED_BC_TO_DRL_v3_2.ipynb`.

Este archivo se versiona en GitHub y se etiqueta `prereg-011` **antes** de la corrida completa. Después no se modifica.

## Antecedentes (ya conocidos al redactar; no forman parte de la prueba)

- 010/010b: la estabilidad orbital de la BC viene de la cobertura fuera de la órbita; la robustez, de la ganancia correctiva.
  La ganancia de realimentación G (TEC = 1) de las BC robustas está en 0.03–0.27; DAgger la lleva a 0.32–0.61 y pierde robustez.
- Pruebas de humo de kb_drl 1.0 (una semilla, ~5–20 mil pasos): sin ancla, SAC y PPO destruyen la BC.
- Pilotos del 011 v2 (2 semillas, 1 500–4 096 pasos; cifras sin valor inferencial): con ancla, G se mantuvo en 0.08–0.12, pero
  ρ subió a 0.58–0.97 y desde el punto fijo del TEC aparecieron órbitas de periodo 2 o aperiódicas en 3 de 4 brazos anclados.
- Pilotos del 011 v3/v3.1 (1-dic-2026; semillas BC 7 y 13; SAC 1 500 y PPO 4 096 pasos; S_state con N = 30, H = 10;
  cifras sin valor inferencial; protocolo fba6dceec00b4d53). Validez estricta V por brazo:
  - Colab (torch 2.14.1): BC 2/2; SAC_BC 0/2 (periodo 2 desde el punto fijo del TEC); SAC_BC_NOANCHOR 0/2 (cae; G 0.36–0.41);
    PPO_BC 2/2; PPO_BC_NOANCHOR 2/2; SCRATCH 0/4. G de los brazos con arranque BC: 0.08–0.13.
  - Entorno de Claude (torch 2.15.0), mismo protocolo: igual salvo PPO_BC 0/2 y PPO_BC_NOANCHOR 1/2.
    V en PPO con arranque BC cambia con la versión de las bibliotecas.
- Las semillas 7 y 13 son también las dos primeras de la corrida confirmatoria.
- **No se conoce** ningún resultado con el presupuesto completo.

## Diseño

- **Brazos (6):** SAC_SCRATCH, SAC_BC (ancla β = 2.5), SAC_BC_NOANCHOR, PPO_SCRATCH, PPO_BC (ancla β = 10), PPO_BC_NOANCHOR.
  Referencia: la BC del 004 sin RL. Parámetros en `kb_drl.ARMS` y `kb_drl.HP` (huella del protocolo registrada en el manifiesto).
- **Semillas:** las 10 semillas finales del 004 (`selected_experiment.json`); semilla de RL = 1000 + semilla de la BC. Diseño pareado.
- **Presupuesto:** SAC 150 000 pasos de control (5 ms); PPO 500 000.
- **Recompensa:** progreso por zancada, supervivencia, esfuerzo y caída (`kb_drl.DRL`); no contiene ningún término de imitación del TEC.
- **Métricas finales** (control continuo, mismas funciones y semillas del pipeline): ρ, periodo de la órbita a 300 mapas desde el
  punto fijo del TEC, validez del DOE, S_state (semilla 2026, N = 500, H = 30), G y E⊥ (estados retenidos del 010).

## Resultados primarios

- **V (validez estricta), binaria por política:** punto fijo con residuo ≤ 1e-8 y ρ < 1, **y** periodo 1 a 300 mapas desde el punto
  fijo del TEC, **y** validez del DOE (`K.eval_candidate`).
- **S:** S_state en el conjunto de estabilidad.

## Contrastes primarios (familia de 4, corrección de Holm)

Efecto del ancla, por algoritmo: **SAC_BC − SAC_BC_NOANCHOR** y **PPO_BC − PPO_BC_NOANCHOR**, en V y en S.

- V: prueba exacta de McNemar bilateral (binomial sobre pares discordantes).
- S: Wilcoxon pareado bilateral; diferencia mediana con IC bootstrap del 95 % (5000 remuestreos).
- **Efecto positivo** si p_Holm < 0.05 y la diferencia favorece al brazo con ancla en al menos 8 de 10 semillas (en V: al menos 8
  pares discordantes, todos a favor); **efecto negativo** con la misma regla en sentido opuesto; **no detectado** en otro caso.

## Contrastes secundarios (familia de 8, Holm aparte; misma regla)

- Beneficio del arranque desde la BC: X_BC − X_SCRATCH, en V y S, para SAC y PPO.
- Conservación frente a la BC sin RL: X_BC − BC, en V y S, para SAC y PPO. Un resultado "no detectado" aquí **no** demuestra
  equivalencia; se reporta el IC de la diferencia.

## Análisis mecanístico (prerregistrado, descriptivo)

- G y E⊥ finales por brazo y su trayectoria en la curva de aprendizaje.
- Conteo de políticas con G final en el rango de las BC (≤ 0.27) y en el de DAgger (≥ 0.32).
- Contraste pareado X_BC − X_BC_NOANCHOR en G (Wilcoxon), reportado sin regla de decisión.

## Integridad (si falla alguna, la corrida se detiene o el dictamen es NO CONCLUYENTE)

1. Compuertas G1–G6 del cuaderno (entorno = kb_core; transferencia exacta; G y E⊥ reproducen el 010; G del actor = G de la BC).
2. Las 10 BC coinciden con las huellas de sus manifiestos del 004.
3. Todas las corridas tienen la huella de protocolo de este prerregistro.
4. La huella SHA-256 de este archivo queda bloqueada en la primera ejecución completa.

## Predicción declarada (la completa el autor antes de etiquetar)

Marque **una sola** opción en cada pregunta cambiando `[ ]` por `[x]`, escriba la razón y la fecha. No modifique nada más.

**P1. Efecto del ancla en la validez estricta (V)**
- [X] P1-a: positivo en SAC y en PPO
- [ ] P1-b: positivo solo en uno de los dos algoritmos
- [ ] P1-c: no detectado en ninguno

**P2. Efecto del ancla en S_state (S)**
- [X] P2-a: positivo en SAC y en PPO
- [ ] P2-b: positivo solo en uno de los dos algoritmos
- [ ] P2-c: no detectado en ninguno

**P3. Ganancia G final de los brazos con ancla**
- [X] P3-a: al menos 8 de 10 políticas con G ≤ 0.27 en ambos algoritmos
- [ ] P3-b: al menos una de las dos familias con 3 o más políticas en G ≥ 0.32
- [ ] P3-c: ninguna de las anteriores

Razón: Dada la evidencia de trabajo, espero que, con el presupuesto completo, el ancla permita al SAC recuperar periodo 1 y que los brazos sin ancla se alejen de la BC y pierdan validez y supervivencia, por ello espero este resultado.

Fecha: 2-dic-2026  Autor: Fidel Trejo Orozco
