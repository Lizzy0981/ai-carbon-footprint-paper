<!--
  Archivo: docs/validacion/README.md
  Autora: Elizabeth Díaz Familia
  Licencia: CC BY-NC 4.0
  Descripción: Datos y método de la validación de la fórmula (sección 1.5 y 2.4 del paper).
-->

# 📊 Validación con datos publicados

**Tabla A1** (`tabla-A1-modelos.csv`): 27 modelos con CO₂ de entrenamiento publicado por sus autores.

| Resultado | Valor |
|---|---|
| R² parámetros → CO₂ (log-log, 27 modelos) | 0.56 (pendiente 0.76, IC 95 % 0.48–1.04) |
| R² parámetros → CO₂ (solo modelos densos, n=24) | 0.74 |
| R² parámetros → energía (13 modelos con insumos publicados) | 0.89 |
| Reproducción de la fórmula con insumos publicados (13 casos) | error medio 0.08 %, máximo 0.45 % |

La reproducción verifica la implementación de la fórmula con los insumos que publica cada fuente. No mide la capacidad de predecir modelos sin datos publicados.

## 📚 Referencias (APA)

- Bellagente, M., et al. (2024). *Stable LM 2 1.6B technical report*. arXiv:2402.17834.
- Chowdhery, A., et al. (2022). PaLM: Scaling language modeling with Pathways. arXiv:2204.02311.
- Groeneveld, D., et al. (2024). OLMo: Accelerating the science of language models. arXiv:2402.00838.
- Li, R., et al. (2023). StarCoder: May the source be with you! arXiv:2305.06161.
- Luccioni, A. S., Viguier, S., & Ligozat, A.-L. (2022). Estimating the carbon footprint of BLOOM. arXiv:2211.02001.
- Meta AI. (2024). *Llama 3 model card*. https://github.com/meta-llama/llama3
- Patterson, D., et al. (2021). Carbon emissions and large neural network training. arXiv:2104.10350.
- Rae, J. W., Borgeaud, S., Cai, T., et al. (2021). Scaling language models: Methods, analysis & insights from training Gopher. arXiv:2112.11446. (Apéndice F: 380 tCO₂e netas; 4096 TPUv3, 920 h, 283 W por chip, PUE 1.08, 0.33 tCO₂e/MWh. Verificado en el original: 283 W × 4096 × 920 h × 1.08 × 0.33 ≈ 380 t.)
- Strubell, E., Ganesh, A., & McCallum, A. (2019). Energy and policy considerations for deep learning in NLP. *ACL 2019*.
- Touvron, H., et al. (2023a). LLaMA: Open and efficient foundation language models. arXiv:2302.13971.
- Touvron, H., et al. (2023b). Llama 2: Open foundation and fine-tuned chat models. arXiv:2307.09288.
- Zhang, S., et al. (2022). OPT: Open pre-trained transformer language models. arXiv:2205.01068.

Las filas de la tabla del paper marcadas con asterisco (*) son estimaciones propias: no existe cifra oficial publicada.
- Guo, D., Yang, D., Zhang, H., et al. (2025). DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning. *Nature*, 645, 633–638. https://doi.org/10.1038/s41586-025-09422-z
