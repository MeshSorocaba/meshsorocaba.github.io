---
title: Configurando o escopo de regiões no MeshCore
---

Uma adição recente do firmware do MeshCore é a possibilidade de especificar por quais regiões sua mensagem pode ser encaminhada através do **escopo de região**. Até o momento, a comunidade MeshCore no Brasil ainda não filtra mensagens baseada nas regiões, mas isto pode mudar com o crescimento da rede. De toda maneira, é recomendado que pelo menos as regiões sejam definidas nos repetidores desde já.

Valor recomendado: três regiões distintas: `país` (código de 2 letras), `estado` (código de 2 letras) e `cidade` (código de 3 letras). O código da cidade é o código UN/LOCODE e pode ser obtido através da ferramenta [Gerador de Nomes para Repetidores](https://www.meshsorocaba.org/ferramentas/nomes-repetidores/). Exemplo: as regiões definidas como `br`, `sp` e `sor` dizem respeito ao escopo do Brasil, do estado de São Paulo, e de Sorocaba respectivamente.

Comandos:

```
region def br sp sor
region save
```

O comando acima cria uma hierarquia de regiões. Neste caso do exemplo, `sor` pertence a `sp` que pertence a `br`. Exemplo: se uma mensagem por inundação é enviada com o escopo `sor` e os filtros das repetidoras estiverem ativados, apenas repetidores com a região `sor` definida encaminhará sua mensagem. Se você enviar com escopo `sp`, todos os repetidores com a região do estado de São Paulo definidas encaminharão sua mensagem, independente da cidade, e assim por diante.
