# Leitor de Lotação — MVP (Atividade V, Sprint 3)

**Autores:** Pedro Marcos e Cauã Pedro

MVP web em HTML, CSS e JavaScript que estima quantas pessoas aparecem em uma foto, gera um relatório de lotação e o lê em voz alta.

## Serviços de IA (tipos diferentes, mesmo fluxo)
| Etapa | Tipo | Modelo (API Google Gemini) |
|---|---|---|
| 1. Contagem de pessoas na imagem | Visão computacional (multimodal) | `gemini-3.5-flash-lite` |
| 2. Relatório de lotação | LLM de texto | `gemini-3.5-flash-lite` |
| 3. Leitura do relatório | Síntese de voz | `gemini-3.8-flash-lite-tts` |

O resultado de cada etapa alimenta a seguinte. Cada serviço tem tratamento de erro próprio (chave inválida, limite de uso, sem conexão, resposta vazia ou bloqueada) e o histórico da sessão fica em memória.

## Como executar
1. Abra `index.html` no navegador ou acesse a versão publicada: **https://sheepps.github.io/leitor-de-lotacao/**
2. Crie uma chave gratuita em https://aistudio.google.com e cole no campo "Chave de API". Ela não é salva nem fica no código.
3. Envie uma foto, marque a confirmação de privacidade e siga as etapas 1, 2 e 3.

Publicação: *Settings → Pages → Deploy from branch → main / root*.

## Uso ético de IA
- Aviso permanente de que os resultados são gerados por IA e podem conter erros.
- Escopo: contar pessoas e estimar lotação. A ferramenta recusa identificar indivíduos e não deve ser usada para vigilância ou decisões de segurança.
- Controles na interface: confirmação de ausência de dados sensíveis antes do envio, e confirmação de revisão humana antes da geração do áudio.
- Riscos mapeados: **privacidade** (fotos de pessoas, enviadas ao Google), **vieses** (modelos podem errar mais em certos contextos), **alucinação** (contagem e relatório podem estar errados, em especial em multidões densas) e **supervisão humana** (a estimativa deve ser conferida).

## Uso de IA no desenvolvimento
O código (`index.html`) foi gerado com apoio do Claude (Anthropic), que apoiou a estrutura HTML/CSS, as chamadas às APIs, o tratamento do áudio, a atualização dos modelos e a remoção de símbolos de formatação do relatório.

Testamos o app publicado com uma foto de pessoas caminhando: ele estimou 7 pessoas, gerou o relatório e o áudio.

## Repositórios
- Oficial (GitHub Classroom): https://github.com/ICEI-PUC-Minas-EC-TI/plu-ec-2026-2-ti2-plu-ec-2026-2-ti2-group-11
- Publicação no GitHub Pages: https://github.com/sheepps/leitor-de-lotacao. Foi usado um repositório separado porque não temos permissão para ativar o Pages no repositório do Classroom.

## Estrutura
- `index.html` — aplicação completa
- `.gitignore` — exclui `chaves-teste.txt`
