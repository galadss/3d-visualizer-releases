# Vozes do 3D Visualizer

Modelo de voz que o 3D Visualizer baixa uma vez, na primeira fala, e guarda no computador. O texto falado não é enviado a lugar nenhum.

- **Modelo:** Supertonic 3, © 2026 Supertone Inc. Fonte: https://huggingface.co/Supertone/supertonic-3
- **Licença do modelo:** BigScience Open RAIL-M (`LICENSE-OpenRAIL-M.txt`). O uso está sujeito às restrições do parágrafo 5 e do Anexo A, que valem também para quem recebe estes arquivos. Entre elas: não enganar nem se passar por outra pessoa e avisar que a voz é gerada por computador.
- **Arquivos modificados:** estes não são os originais. O projeto sherpa-onnx (https://github.com/k2-fsa/sherpa-onnx, pacote `sherpa-onnx-supertonic-3-tts-int8-2026-05-11`) converteu os modelos para int8 e juntou os 10 estilos de voz em `voice.bin`. Aqui eles estão sem outra mudança.
- **Vozes:** as 10 prontas do modelo (F1–F5 e M1–M5). Os nomes usados no app (Clara, Caio...) são fictícios.
