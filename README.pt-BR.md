# Ewerton Leal

[English](https://github.com/EwertonLealBR/EwertonLealBR/blob/main/README.md) · [Meu trabalho com marketing digital](https://ewertonleal.com.br/)

Trabalho com marketing digital no Brasil. Aqui crio pequenos testes que rodam localmente para investigar problemas em aplicações de IA. Uso a palavra `ação` como caso de teste. São quatro letras, seis bytes e duas chances de quebrar um caractere ao ler uma transmissão.

## Reproduza um problema no navegador

- **HTTP 200, mas falta o evento de fim.** [Veja o que muda com um byte a menos](https://ewertonlealbr.github.io/sse-shatter/stop.html#pt-LF-1) e troque LF por CRLF. O navegador recebe o mesmo JSON nas duas vezes. Só em uma delas o leitor entrega o evento de fim.
- **Uma palavra se quebra no meio.** Mude o corte do [byte 52](https://ewertonlealbr.github.io/sse-shatter/#pt-52) para o [byte 53](https://ewertonlealbr.github.io/sse-shatter/#pt-53). Veja o que acontece com o `ç` quando cada bloco é decodificado separadamente.
- **Uma resposta perde a chamada da ferramenta.** [Guarde as duas últimas mensagens](https://ewertonlealbr.github.io/toolturn-check/#pt/openai-parallel-reversed/2) e depois tente quatro. As duas chamadas paralelas e suas respostas voltam a caber no histórico.
- **Uma imagem muda um turno do Claude.** Compare a mesma imagem [depois das duas respostas](https://ewertonlealbr.github.io/toolturn-check/#pt/anthropic-image-after-results/2) e [entre elas](https://ewertonlealbr.github.io/toolturn-check/#pt/anthropic-image-between-results/2). O exemplo nasceu de um [teste enviado pela comunidade](https://github.com/EwertonLealBR/toolturn-check/pull/3).
- **A aba fecha depois de clicar em Enviar.** [Confira o que aconteceu](https://ewertonlealbr.github.io/before-retry/#pt) antes de tentar de novo.

## Testes em outros projetos

**[Pydantic AI #19925](https://github.com/pydantic/pydantic-ai/pull/19925)** · A resposta aparecia na tela e sumia da conversa salva. Sugeri comparar uma cópia da rodada transmitida com o fim do histórico recarregado. [O mantenedor incluiu essa verificação](https://github.com/pydantic/pydantic-ai/blob/181a0fc05c0fcc6757a77c836b635ac545a560b7/tests/test_conversation_store.py#L642-L676). Para testar a falha sem internet, extraia o [ZIP do toolturn-check 0.6.0](https://github.com/EwertonLealBR/toolturn-check/releases/tag/v0.6.0) e rode `python -m unittest -v test_pydantic_stream` na pasta com o README.

**[AG-UI #3448](https://github.com/ag-ui-protocol/ag-ui/pull/3448#issuecomment-7995137739)** · Em que momento o leitor deve entregar a palavra `ação`? [Conferi o momento da entrega](https://github.com/ag-ui-protocol/ag-ui/pull/3448#issuecomment-7992525266) com o [sse-shatter](https://github.com/EwertonLealBR/sse-shatter/releases/tag/v0.5.0). O autor do PR acrescentou um [teste que separa os dois bytes do `ç`](https://github.com/ag-ui-protocol/ag-ui/commit/45c89db9586eebae3d3f44e73e817b3c766c60ad). O evento precisa chegar uma vez antes do fim da transmissão e não pode se repetir quando ela termina.

**[NimbleBrain #68](https://github.com/NimbleBrainInc/nimblebrain-agent/pull/68)** · E se o agente parar depois que só uma de duas ferramentas respondeu? Usei o [toolturn-check](https://github.com/EwertonLealBR/toolturn-check) para conferir o histórico enviado. A correção preserva a resposta real e registra a chamada interrompida sem executá-la outra vez. [Experimente o teste em Node](https://github.com/EwertonLealBR/toolturn-check/blob/main/examples/repair.test.mjs).

**[Free Model Aggregator #43](https://github.com/AryanPatelx/free-model-aggregator/pull/43)** · Um leitor devolvia o texto certo, mas só quando a conexão fechava. Reproduzi 768 casos sintéticos com o [sse-shatter](https://github.com/EwertonLealBR/sse-shatter). Cinco revelaram esse atraso e 19 perderam conteúdo. [Teste quando o primeiro evento chega](https://github.com/EwertonLealBR/sse-shatter/blob/main/examples/delivery.mjs).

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
