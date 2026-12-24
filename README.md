# Vozes 3 (voz natural)

Arquivos da voz natural do 3D Visualizer. O app baixa daqui uma vez e guarda no computador. Não apague nem altere esta branch: os apps instalados dependem dela.

- `lm.onnx.*`, `enc.onnx`, `est.onnx.*`, `voc.onnx`, `tables.bin`, `tokenizer.json`: Chatterbox Multilingual com o ajuste oficial para o português do Brasil, da Resemble AI (licença MIT, em `LICENSE-MIT-Chatterbox.txt`), convertido para ONNX e com pesos reduzidos. Os arquivos com `.0`, `.1`... são pedaços do mesmo arquivo, em ordem. O modelo de linguagem parte da conversão kalebzmm/lume-chatterbox-ptbr-onnx (MIT).
- `vozes.bin`: 10 vozes e as emoções. As gravações de referência são inventadas: foram geradas a partir de descrições escritas com o Qwen3-TTS VoiceDesign, da Alibaba (Apache 2.0). Nenhuma é cópia de uma pessoa real.

A fala que sai daqui é gerada por computador e não leva a marca-d'água Perth da biblioteca original do Chatterbox. Não use para se passar por outra pessoa.
