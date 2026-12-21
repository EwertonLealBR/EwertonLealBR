# Pequenos testes para aplicações de IA

[English](https://github.com/EwertonLealBR/EwertonLealBR/blob/main/README.md)

Mantenho o [toolturn-check](https://github.com/EwertonLealBR/toolturn-check/blob/main/README.pt-BR.md) para detectar quando um agente encurta o histórico e deixa uma resposta de ferramenta sem a chamada correspondente. [Tente guardar as duas últimas mensagens](https://ewertonlealbr.github.io/toolturn-check/#pt/openai-parallel-reversed/2). Uma delas é uma resposta cuja chamada ficou de fora. Guarde quatro para incluir as duas chamadas paralelas e suas respostas, ou só a última mensagem para respeitar o limite.

Um [teste enviado pela comunidade](https://github.com/EwertonLealBR/toolturn-check/pull/3) virou dois exemplos no navegador. Compare o mesmo turno do Claude com uma imagem [depois das duas respostas](https://ewertonlealbr.github.io/toolturn-check/#pt/anthropic-image-after-results/2) e [entre elas](https://ewertonlealbr.github.io/toolturn-check/#pt/anthropic-image-between-results/2). Só a ordem muda.

**Usa Node?** [Ajude a testar um reparo que preserva a resposta verdadeira](https://github.com/EwertonLealBR/toolturn-check/issues/13). O exemplo usa mensagens fictícias e dispensa chave de API.

## Mais dois testes no navegador

- Mude o corte do [byte 52](https://ewertonlealbr.github.io/sse-shatter/#pt-52) para o [byte 53](https://ewertonlealbr.github.io/sse-shatter/#pt-53). Um dos leitores transforma o `ç` em dois caracteres de substituição ao decodificar cada bloco separadamente.
- [Simule um envio interrompido](https://ewertonlealbr.github.io/before-retry/#pt) e confira o que aconteceu antes de clicar em Enviar outra vez.

## O que deu errado?

| Sintoma | O que testar |
| --- | --- |
| A skill aparece sem descrição ou some da lista depois de salvar. | [skill-variants](https://github.com/EwertonLealBR/skill-variants/blob/main/README.pt-BR.md) testa 16 formas de salvar o mesmo SKILL.md. |
| A transmissão perdeu uma letra no meio da palavra. | [sse-shatter](https://github.com/EwertonLealBR/sse-shatter/blob/main/README.pt-BR.md) repete os mesmos bytes com cortes diferentes. |
| O painel contou 174 tokens em uma resposta de 171. | [usage-parity](https://github.com/EwertonLealBR/usage-parity/blob/main/README.pt-BR.md) compara a resposta completa e a transmitida com os mesmos totais esperados. |
| O lote devolveu a quantidade certa de linhas, mas falta um pedido. | [batch-reconcile](https://github.com/EwertonLealBR/batch-reconcile/blob/main/README.pt-BR.md) confere os resultados por identificador antes de uma nova tentativa. |
| A aba fechou logo depois de clicar em Enviar. | [before-retry](https://github.com/EwertonLealBR/before-retry/blob/main/README.pt-BR.md) ajuda o Codex e o Claude Code a conferir o destino antes de repetir uma ação. |
| O histórico encurtado deixou uma resposta de ferramenta sem a chamada correspondente. | [toolturn-check](https://github.com/EwertonLealBR/toolturn-check/blob/main/README.pt-BR.md) procura um corte que mantenha o par junto. |
| A resposta nova do modelo quebra o leitor antigo. | [strict-output-diff](https://github.com/EwertonLealBR/strict-output-diff/blob/main/README.pt-BR.md) procura um exemplo JSON que mostre a incompatibilidade. |
| A tradução manteve todas as chaves, mas o número sumiu no singular. | [locale-contract](https://github.com/EwertonLealBR/locale-contract/blob/main/README.pt-BR.md) confere as variáveis no JSON traduzido. |

## Teste os exemplos em conjunto

Baixe o [laboratório offline](https://github.com/EwertonLealBR/EwertonLealBR/releases/tag/lab-v0.2.0), extraia o ZIP e execute `python -I -B lab.py --pt` na pasta `ai-lab`. Com Python 3.10+ e Node.js 22+ você roda os oito exemplos. Se tiver apenas Python, rode cinco exemplos com `python -I -B lab.py --pt --python-only`.

Encontrou um caso que os testes deixaram passar? Um exemplo pequeno com dados inventados, o resultado esperado e o obtido já ajudam a abrir uma discussão no projeto correspondente. Deixe dados de clientes e chaves de API fora dos exemplos.
