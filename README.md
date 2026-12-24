# Vozes 4 (voz natural)

Arquivos da voz natural do 3D Visualizer. O app baixa daqui uma vez e guarda no computador. Não apague nem altere esta branch: os apps instalados dependem dela.

- `backbone*`, `zac*`, `steer.gguf`: ZONOS3-Mini, da Zyphra (licença Apache 2.0, em `LICENSE-Apache-2.0.txt`), sem mudanças nos pesos, da pasta `web` de huggingface.co/Zyphra/ZONOS3-Mini. Os arquivos terminados em `.0`, `.1` são pedaços do mesmo arquivo, em ordem.
- `vozes.bin`: códigos das gravações de referência das 10 vozes e das emoções. As gravações são inventadas: foram geradas a partir de descrições escritas com o Qwen3-TTS VoiceDesign, da Alibaba (Apache 2.0), e as emoções foram passadas para o timbre de cada voz com o Chatterbox, da Resemble AI (MIT). Nenhuma é cópia de uma pessoa real.

A fala que sai daqui é gerada por computador. Não use para se passar por outra pessoa.
