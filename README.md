# assistente-voz-IA-DIO
Projeto de assistente de voz usando whisper,chatgpt e gtts 
# 🎙️ Assistente de Voz Inteligente com IA (Speech-to-Text & TTS)

Este projeto consiste em um assistente de voz completo que utiliza modelos de Inteligência Artificial para ouvir, processar e responder a comandos de voz. Desenvolvido como projeto final para o desafio de IA da plataforma *DIO*.

## 🛠️ Tecnologias e Ferramentas
* *Python*: Linguagem principal para integração de sistemas.
* *OpenAI Whisper*: Modelo de rede neural de última geração para reconhecimento de fala e transcrição.
* *OpenAI GPT-4o-mini*: Modelo de linguagem (LLM) para processamento de contexto e geração de respostas inteligentes.
* *gTTS (Google Text-to-Speech)*: Biblioteca utilizada para a síntese de voz final.

## 🚀 Desafios Superados e Engenharia de Solução
Durante a implementação, demonstrei resiliência técnica ao lidar com dois grandes marcos:
1. *Migração de API: O código foi atualizado do zero para a versão **1.0.0+* da biblioteca da OpenAI, garantindo o uso de sintaxes modernas e eficientes.
2. *Estratégia de Mocking (Simulação): Devido a restrições de cota de API (Error 429), implementei uma lógica de resposta simulada. Isso permitiu validar toda a **esteira de áudio* (geração de arquivos e síntese de voz) sem interromper o fluxo de entrega do software.

## 🎧 Demonstração do Resultado
O arquivo de áudio presente neste repositório representa a saída final do sistema:
* *Resposta da IA (download.AUDIO.DIO.mp3)*: Demonstração da síntese de voz processando uma explicação técnica sobre APIs e métodos HTTP.

## 📂 Estrutura do Projeto
- *.ipynb: Notebook com o código-fonte organizado em células lógicas.
- *.mp3: Arquivo de áudio final gerado pelo assistente.

---
Desenvolvido por *Jaciele Freitas* (jacelefreitas63-tech) como prova de conceito em Inteligência Artificial Generativa.
