---
title: Configurando o escopo de regiões no MeshCore
---

Uma adição recente do firmware do MeshCore é a possibilidade de especificar por quais regiões sua mensagem pode ser encaminhada através do **escopo de região**. Até o momento, a comunidade MeshCore no Brasil ainda não filtra mensagens baseada nas regiões, mas isto pode mudar com o crescimento da rede. De toda maneira, é recomendado que pelo menos as regiões sejam definidas nos repetidores desde já.

Valor recomendado: três regiões distintas: `país` (código de 2 letras), `estado` (código de 2 letras) e `ddd`. Exemplo: as regiões definidas como `br`, `br-sp` e `br-sp-15` dizem respeito ao escopo do Brasil, do estado de São Paulo, e de Sorocaba respectivamente.

Comandos:

```
region def br br-sp br-sp-15
region save
```

O comando acima cria uma hierarquia de regiões. Neste caso do exemplo, `br-sp-15` pertence a `br-sp` que pertence a `br`. Exemplo: se uma mensagem por inundação é enviada com o escopo `br-sp-15` e os filtros das repetidoras estiverem ativados, apenas repetidores com a região `br-sp-15` definida encaminhará sua mensagem. Se você enviar com escopo `br-sp`, todos os repetidores com a região do estado de São Paulo definidas encaminharão sua mensagem, independente da cidade, e assim por diante.
