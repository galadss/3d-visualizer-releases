# Vozes do 3D Visualizer (versão 2)

Modelo de voz que o 3D Visualizer baixa uma vez, na primeira fala, e guarda no computador. O texto falado não é enviado a lugar nenhum.

- **Modelo:** Kokoro-82M v1.0, de hexgrad. Fonte: https://huggingface.co/hexgrad/Kokoro-82M
- **Licença:** Apache 2.0 (`LICENSE-Apache-2.0.txt`).
- **Conversão para ONNX int8:** projeto kokoro-onnx, de thewh1teagle (https://github.com/thewh1teagle/kokoro-onnx, release `model-files-v1.0`).
- **Arquivos modificados:** estes não são os originais.
  - `kokoro.int8.onnx`: ganhou uma segunda saída, com a duração de cada som, para a boca do personagem. Os pesos são os mesmos.
  - `estilos.bin`: 10 estilos novos, misturas dos estilos originais do modelo, em inteiros de 16 bits.
- **Vozes:** são geradas por computador e não imitam pessoas conhecidas. Os nomes usados no app (Clara, Caio...) são fictícios.

Não apague nem altere esta branch: versões instaladas do app baixam estes arquivos daqui.
