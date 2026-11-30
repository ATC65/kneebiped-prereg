# Prerregistro — 010b_E3_GAIN (corrida v2.4, kb_core 2.3.1-B, kb_cov 1.0)

Análisis complementario del E3 del 010. **No entrena nada:** mide el jacobiano de realimentación de las 50 políticas ya evaluadas en E3
(BASE, FT, FT_eq, DAGGER, DAGGER_filt × 10 semillas) sobre los mismos estados retenidos del 010.

Este archivo se versiona en GitHub y se etiqueta `prereg-010b` **antes** de ejecutar el cuaderno. Después no se modifica.

## Antecedentes (ya conocidos al redactar; no forman parte de la prueba)

- E3 del 010 (veredictos prerregistrados): DAGGER − FT_eq = −27.7 pp en S_state; DAGGER_filt − FT_eq = −42.0 pp; FT_eq − FT no apoyado;
  DAGGER_filt − DAGGER = −13.2 pp. Todos los S_state de E3 ya se conocen.
- Secundarias del 010 (semilla 2026): entre las 50 políticas estables de E1/E2, S_state crece con el cociente de ganancia
  (Spearman 0.66) y no con ρ (0.14). Cociente de ganancia mediano: NN 0.035, σ = 1 % 0.054, DART 5 % 0.116 (= BASE de E3).
- El cociente de ganancia del TEC es 1 por definición. Todas las BC medidas están entre 0.03 y 0.15, muy por debajo del TEC.
- **No se conoce** ninguna métrica de jacobiano de FT, FT_eq, DAGGER ni DAGGER_filt.

## Métricas (idénticas a `kb_cov.Heldout.metrics`, mismos estados retenidos que el 010)

- **G** = mediana sobre 400 estados de la órbita de ‖J_BC‖ / ‖J_TEC‖ (cociente de ganancia).
- **E⊥** = mediana de ‖(J_BC − J_TEC) P⊥‖ / ‖J_TEC P⊥‖ (error relativo del jacobiano transversal; P⊥ quita la dirección del flujo).
- Secundarias: RMSE sobre y fuera de la órbita (N·m), error relativo del jacobiano fuera de la órbita.

## Hipótesis en competencia (y resultado nulo)

- **H1, acercamiento al TEC:** las etiquetas del TEC llevan la realimentación de la BC hacia la del TEC. Predice, en DAGGER y DAGGER_filt
  frente a FT_eq: **E⊥ menor y G mayor**.
- **H2, pérdida de ganancia correctiva:** el agregado reduce la ganancia de realimentación, como en el brazo NN de E2. Predice, en DAGGER y
  DAGGER_filt frente a FT_eq: **G menor, sin descenso de E⊥**.
- **NO CONCLUYENTE:** ninguno de los dos patrones aparece en ambos brazos. Significa que la pérdida de DAgger no se explica por la
  realimentación lineal sobre la órbita (podría estar fuera de la órbita o en la parte no lineal de la política).

## Regla de decisión

- Contrastes primarios (Wilcoxon pareado bilateral, n = 10, Holm sobre los 4): DAGGER − FT_eq y DAGGER_filt − FT_eq, en G y en E⊥.
- Un efecto se declara si p_Holm < 0.05 **y** al menos 8/10 semillas tienen el mismo signo.
- **H1 RESPALDADA** si E⊥ baja y G sube en los dos brazos DAgger.
- **H2 RESPALDADA** si G baja en los dos brazos DAgger y E⊥ no baja en ninguno.
- **NO CONCLUYENTE** en cualquier otro caso. Significa que el mecanismo no se ve en la realimentación lineal sobre la órbita.
- Secundario: DAGGER_filt − DAGGER en G y E⊥ (¿el brazo con mayor pérdida tiene el efecto mayor?).
- Exploratorio: Spearman entre G y S_state (82001) en las 50 políticas de E3.

## Integridad (si falla, el dictamen es NO CONCLUYENTE)

1. La huella SHA-256 de cada modelo coincide con la registrada en `010_COVERAGE_CONTROLS/outputs/e3_eval.csv`.
2. BASE reproduce las métricas del brazo DART 5 % de `secondary_010.csv` (|Δ| ≤ 1e-9; mismos modelos y estados retenidos).
3. Las 50 políticas están completas y sus pesos son distintos, salvo BASE ≡ DART 5 %.

## Predicción declarada (la completa el autor antes de etiquetar)

Marque **una sola** opción cambiando `[ ]` por `[x]`, escriba la razón y la fecha. No modifique nada más del archivo.

- [ ] H1 — acercamiento al TEC: E⊥ baja y G sube en DAGGER y DAGGER_filt frente a FT_eq.
- [X] H2 — pérdida de ganancia correctiva: G baja en DAGGER y DAGGER_filt frente a FT_eq, y E⊥ no baja en ninguno.
- [ ] NO CONCLUYENTE — no aparece ninguno de los dos patrones en ambos brazos.

Razón:Como en el brazo NN, espero que el agregado de DAgger reduzca la ganancia de realimentación, porque en E1–E2 menor ganancia coincidió con menor S_state y DAgger pierde S_state frente a FT_eq.

Fecha: 30-nov-2026  Autor: Fidel Trejo Orozco
