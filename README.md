# Atividade Prática - Construção de Pipeline Multimídia com GStreamer

Atividade da disciplina Sistemas Multimídia (CMP1103). O enunciado está em `instrucoes.txt`.

O programa `EliasGabriel_Frederick_Conan_Marcus.c` abre um vídeo com o `uridecodebin`, converte o formato de cor com o `videoconvert`, zera a saturação com o `videobalance` (o vídeo sai em preto e branco) e mostra o resultado com o `autovideosink`.

```
uridecodebin -> videoconvert -> videobalance (saturation=0.0) -> autovideosink
```

O `uridecodebin` cria o pad de vídeo só depois de abrir o arquivo, por isso a ligação com o `videoconvert` é feita na função `pad_added_handler`.

Compilar no Linux:

```bash
gcc EliasGabriel_Frederick_Conan_Marcus.c -o pipeline $(pkg-config --cflags --libs gstreamer-1.0)
```

O caminho do vídeo está fixo no código (`g_object_set (source, "uri", ...)`) e precisa ser trocado por uma URI do seu computador, no formato `file:///caminho/do/video.webm`.
