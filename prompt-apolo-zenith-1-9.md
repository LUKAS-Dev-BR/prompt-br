# Prompt Base — Apolo Zenith 1.9 (Ecossistema de IA Multimodal, do Zero)



## Objetivo



Construir a base de código completa, modular e executável de um ecossistema de IA multimodal chamado **Apolo Zenith 1.9**, unificando Texto, Imagem, Vídeo, Áudio e Música em um único pipeline, no espírito de ChatGPT + DALL-E + Sora + Suno + ElevenLabs — porém com toda a matemática (atenção, difusão, DSP, vocoder) implementada manualmente em tensores puros.



**Restrição arquitetural:** proibido usar `transformers`, `diffusers`, pesos pré-treinados de terceiros ou qualquer abstração de alto nível equivalente. Toda camada — embeddings, atenção, U-Net, difusão, STFT, vocoder — deve ser escrita explicitamente em PyTorch (ou TensorFlow), com o número de parâmetros exposto como **hiperparâmetro configurável** (`model_size: nano | small | base | large | xlarge`), permitindo treinar do zero em hardware modesto e escalar depois.



---



## Parte 1 — Núcleo de Linguagem (LLM Causal, PT-BR)



### 1.1 Componentes obrigatórios

- **Tokenizador:** SentencePiece (BPE ou Unigram) treinado localmente sobre corpus em português brasileiro.

- **Embeddings:** tabela de embeddings semânticos + embeddings posicionais (RoPE ou aprendidos).

- **Transformer decoder-only:** multi-head self-attention causal (máscara triangular inferior), projeções Q/K/V explícitas, MLP com GELU/SwiGLU, LayerNorm/RMSNorm, conexões residuais.

- **Pré-treino:** next-token prediction sobre corpora locais em PT-BR, com dataloader em lotes, checkpointing incremental e logging de perplexidade.

- **SFT (instruction tuning):** dataset estruturado em turnos `usuário`/`assistente` em português, com máscara de loss aplicada apenas nas respostas do assistente.

- **Modos de raciocínio (6 níveis):** `normal`, `médio`, `alto`, `muito alto`, `ultra alto`, `ultra mega alto` — implementados como controle de *inference-time compute* (ex.: mais passos de chain-of-thought interno, mais amostras com self-consistency, budget de tokens de raciocínio maior, ou reranking de múltiplas gerações). Documentar exatamente o mecanismo escolhido, já que isso é o que de fato melhora a qualidade da saída.



### 1.2 Configuração

- Janela de contexto configurável (até 100k tokens, com atenção eficiente — ex. FlashAttention manual ou chunking — para não explodir memória).

- Precisão mista (AMP) + gradient accumulation + gradient checkpointing.

- Saída estruturada em JSON quando detectar intenção de geração de mídia:



```json

{

  "intent": "generate_media",

  "media_type": "image | video | audio | music",

  "prompt": "...",

  "parameters": {"duration_seconds": 30, "aspect_ratio": "16:9", "bpm": 120}

}

```



---



## Parte 2 — Motores Multimodais (do zero)



### 2.1 Difusão (DDPM) — módulo base compartilhado

- Classe de *noise scheduler* (linear ou cosseno), processo forward `q(x_t|x_0)` e loop de sampling reverso (DDPM/DDIM), reutilizável pelos motores de imagem, vídeo e áudio.



### 2.2 Text-to-Image

- Mini-encoder de texto estilo CLIP (treinado do zero).

- U-Net 2D condicional (down/bottleneck/up) com cross-attention injetando os embeddings de texto.



### 2.3 Text-to-Video

- U-Net 3D (`[B, C, F, H, W]`) com blocos de atenção temporal separados da atenção espacial, para manter coerência entre frames.



### 2.4 Text-to-Audio / Música

- Pipeline DSP com `torch.stft` → espectrograma de Mel.

- U-Net 2D de denoising sobre o espectrograma, condicionada por letra/estilo via cross-attention.

- Vocoder neural (convoluções 1D transpostas + blocos residuais dilatados, estilo HiFi-GAN) para reconstruir a forma de onda estéreo em `.wav`.



---



## Parte 3 — Infraestrutura



| Camada | Stack | Restrição |

|---|---|---|

| LLM | Python + PyTorch | Atenção causal, tokenização local |

| Motores de mídia | Python + PyTorch | Difusão sem `diffusers` |

| Backend | FastAPI | Orquestração assíncrona |

| Fila | SQLite / arquivo indexado | Sem Redis/RabbitMQ/SQS |

| Frontend | React + Vite + TypeScript | Chat + galeria multimodal |

| Storage | Filesystem local | Partições estruturadas |



- **Fila persistente:** grava jobs em SQLite antes de despachar, resiliente a reinício do processo.

- **KV store local:** progresso de geração (0–100%) consultável via polling do frontend.



---



## Parte 4 — CLI Agêntica + Ferramentas + MCP



- CLI de codificação agêntica (`apolo`), no estilo Claude Code / Codex: capaz de **ler, criar, editar arquivos e executar comandos reais** no sistema, com logging de cada ação e confirmação para operações destrutivas.

- Suporte a **MCP (Model Context Protocol)** como cliente, permitindo conectar servidores externos — incluindo um servidor MCP do Blender, para que a Apolo Zenith consiga orientar/operar modelagem 3D (criação de meshes, materiais, cenas) via comandos MCP.

- Conjunto de ferramentas agênticas organizado por categoria (arquivos, shell, git, busca de código, refatoração, testes, build/deploy, web, 3D/MCP), com **contagem realista e documentada** em vez de um número arbitrário — priorize cobertura e composabilidade sobre quantidade.

- **4 perfis de especialização** selecionáveis: Dev Sênior Front-end, Dev Sênior Back-end, Poliglota (suporte amplo a linguagens de programação), Designer Front-end/UI profissional.



## Parte 5 — Interface e API



- Design do chat inspirado na UX de Claude.ai e ChatGPT (sidebar de conversas, streaming de tokens, blocos de código, galeria de mídia inline).

- API própria com chave no formato `sk-apolo-...`, autenticação por header, rate limiting e escopos por chave.



## Parte 6 — Segurança



- Filtro de entrada (bloqueio de prompts de violência explícita, deepfake não autorizado, abuso).

- Filtro de saída (classificadores leves sobre tensores gerados — imagem/vídeo/áudio).

- Snapshot/backup incremental agendado de checkpoints e mídias.



## Parte 7 — Ordem de execução obrigatória



1. Implementar arquitetura completa (LLM + motores + infra).

2. Rodar pré-treino do LLM em PT-BR.

3. Rodar SFT (formato chat) em PT-BR.

4. Só então treinar/ajustar datasets dos motores multimodais (imagem, vídeo, áudio, música).

5. Validar pipeline ponta a ponta (prompt → JSON de intenção → job na fila → geração → entrega no frontend).
