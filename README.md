# Claude Ilimitado com APIs Grátis (FreeLLMAPI)

Tutorial em HTML estático que explica, passo a passo, como usar o app do Claude com modelos de APIs gratuitas por meio do **FreeLLMAPI**, um gateway local que reúne vários provedores de modelos de linguagem.

O conteúdo é baseado no vídeo de **Fabiano Carvalho** ([YouTube](https://youtu.be/LhGhP1vxA8w)) e no projeto [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi).

## O que o tutorial cobre

- **Passo 1: Instalar o FreeLLMAPI** nos instaladores para Windows, Mac e Linux.
- **Passo 2: Obter as 5 chaves grátis (sem cartão)**: Google AI Studio, NVIDIA, Zhipu AI / Z.ai, Cloudflare Workers AI e OpenRouter.
- **Passo 3: Configurar no FreeLLMAPI**: cadastrar as chaves, escolher a estratégia "smartest" e mapear os slots Opus, Sonnet e Haiku para modelos gratuitos.
- **Passo 4: Conectar no app do Claude** pelo Modo Desenvolvedor, apontando para o gateway local `http://127.0.0.1:31415`.
- **Passo 5: Modo Auto (failover)**: o gateway alterna sozinho entre modelos grátis quando um falha ou atinge o limite.
- **Passo 6: Validação**: testar em uma tarefa real e comparar o resultado com o modelo pago.
- **Alternativa simples**: [OpenCode](https://opencode.ai), app grátis que já traz modelos como DeepSeek, GLM e MiniMax.
- **Limitações honestas**: capacidade dos modelos grátis, contexto longo, rate limits e uso de dados no tier grátis.
- **Uso no Grok Build**: como apontar o Grok Build para o gateway local.

## Como ver

Abra o arquivo [`index.html`](index.html) no navegador ou acesse a versão publicada na Vercel.

## Estrutura

```
.
├── README.md
└── index.html
```

## Aviso

Os limites, modelos e condições dos planos gratuitos são definidos por cada provedor e podem mudar. Confira sempre os termos de uso de cada serviço.
