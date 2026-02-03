# desafio
# Projeto Text-to-Speech em Python

Este projeto demonstra como converter texto em voz utilizando a biblioteca gTTS (Google Text-to-Speech) em Python.

## Como funciona
O código lê uma string escrita diretamente no programa e gera um arquivo de áudio (`saida.mp3`) que é reproduzido automaticamente no Windows.

#Antes de executar o código, é necessário instalar a biblioteca gTTS
python -m pip install gTTS

## Código de exemplo

```python
from gtts import gTTS
import os

# Texto direto no código
texto = "teste, estou aprendendo sobre o Text-to-Speech (texto para voz)"

# Converter texto em voz
tts = gTTS(text=texto, lang="pt")

# Salvar o áudio
tts.save("saida.mp3")

# Reproduzir o áudio (Windows)
os.system("start saida.mp3")

