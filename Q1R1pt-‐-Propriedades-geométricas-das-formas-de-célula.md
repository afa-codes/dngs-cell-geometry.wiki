Brazilian Portuguese text.

**Consulta Delphi DGGS-4N · Rodada 01 · Painel de geometria** 

## Apresentação

Você foi convidado(a) a integrar o painel de geometria de uma consulta Delphi sobre a forma das células de grades nacionais discretas (DGGS-4N). Uma grade nacional discreta divide o território em células hierárquicas, identificadas por códigos, e serve de base comum para estatísticas, cadastro, sensoriamento remoto, endereçamento e integração de dados públicos.

A consulta tem dois painéis. Este, de perfil matemático e computacional, avalia **em que grau cada forma de célula (quadrada, triangular e hexagonal) satisfaz cada propriedade**. O outro painel, formado por usuários de SIG, estatística e áreas afins, avalia quanto cada propriedade importa para cada aplicação. As duas avaliações são combinadas depois.

As respostas são individuais e permanecem anônimas enquanto a consulta estiver aberta. Ao final de cada rodada, você recebe a mediana e a dispersão das respostas do painel, junto com as justificativas anonimizadas, e pode rever as suas. Discordâncias bem fundamentadas são tão valiosas quanto concordâncias.

Tempo estimado: 20 a 30 minutos.

**Prazo de resposta:** ____ / ____ / ______

**Contato da coordenação:** ________________________

## Parte 1A — Perfil e consentimento

Enquanto a consulta estiver aberta, suas respostas são identificadas apenas por um código pseudônimo (R001, R002, …) atribuído pela coordenação, e nenhum nome é revelado, nem aos demais painelistas. A correspondência entre código e pessoa é mantida fora do repositório público, conforme a Lei Geral de Proteção de Dados (Lei 13.709/2018). Quem responder aos dois questionários mantém o mesmo código. Após o fechamento, a divulgação segue o nível que você escolher na pergunta 1A6.

**1A1. Área de atuação principal** (marque uma)

- [ ] Matemática (geometria, topologia, combinatória)
- [ ] Geometria computacional ou estruturas de dados espaciais
- [ ] Geodésia ou cartografia matemática (projeções, sistemas de referência)
- [ ] Análise intervalar ou métodos numéricos
- [ ] Ciência da computação (indexação, bancos de dados, curvas de preenchimento do espaço)
- [ ] Outra: ________________________

**1A2. Tipo de instituição:** [ ] universidade ou instituto de pesquisa · [ ] órgão público · [ ] empresa · [ ] organismo internacional · [ ] outro

**1A3. Anos de experiência na área:** [ ] menos de 5 · [ ] 5 a 10 · [ ] 11 a 20 · [ ] mais de 20

**1A4. Familiaridade com grades discretas** (marque todas que se aplicam): [ ] ISO 19170 ou OGC API DGGS · [ ] H3, ISEA ou outras grades hexagonais · [ ] S2, quadtrees ou tiles · [ ] grades triangulares (QTM, HTM etc.) · [ ] curvas de Morton ou Hilbert · [ ] nenhuma

**1A5. Conflito de interesses.** Você tem, atualmente ou nos últimos três anos, vínculo com empresa ou instituição fornecedora de soluções baseadas em sistemas de geocódigos e/ou sistemas de grades? Considere emprego, sociedade, consultoria, financiamento ou participação em desenvolvimento.

- [ ] Não
- [ ] Sim. Descreva a natureza do vínculo e a solução envolvida: ________________________

A declaração é obrigatória. Ela é publicada de forma agregada por área para participantes anônimos e individualmente para os demais.

**1A6. Nível de divulgação após o fechamento da consulta** (marque um)

- [ ] **Anônimo.** Apenas minha área de atuação é divulgada.
- [ ] **Nominal.** Meu nome e minha instituição constam da lista pública do painel, mas minhas respostas não são atribuídas a mim.
- [ ] **Público.** Meu nome, minha instituição, minhas respostas e minhas justificativas são publicados individualmente.

Você pode mudar o nível escolhido até o fechamento da consulta. Depois da publicação, nomes e respostas passam a integrar o registro permanente do padrão e não podem ser retirados. Recortes de resultados por área ou por item só são publicados quando incluem ao menos três respondentes anônimos, para que as respostas destes não possam ser deduzidas por diferença.

Nome e instituição (preencher apenas nos níveis nominal e público): ________________________

**1A7. Consentimento**

- [ ] Li e concordo em participar. Autorizo o uso das minhas respostas e justificativas nos relatórios da consulta, conforme o nível de divulgação escolhido acima.

## Parte 1B — As formas de célula avaliadas

| Forma | Hierarquia considerada |
|---|---|
| **Quadrada** | Refinamento binário: o quadrado se divide em dois retângulos 1:2, e cada retângulo em dois quadrados. Equivale a uma quadtree a cada dois níveis. |
| **Triangular** | Refinamento de abertura 4: cada triângulo se divide em quatro triângulos, com orientações alternadas. |
| **Hexagonal** | Hierarquias de abertura 3, 4 ou 7, como em H3 e ISEA3H, nas quais os hexágonos-filhos cobrem o pai apenas aproximadamente. |

Considere a grade definida sobre uma projeção plana de área igual, com extensão nacional.

## Parte 1C — Notas nas propriedades de julgamento

Atribua a cada forma uma nota de **0** (não satisfaz) a **1** (satisfaz plenamente), em passos de 0,1. Deixe em branco o que estiver fora da sua competência. A justificativa é muito útil, sobretudo nas notas extremas.

| Código | Propriedade | Definição operacional |
|---|---|---|
| P1b | Hierarquia aproximada utilizável | Existe uma relação pai-filho consultável entre níveis, com operações de compactação e expansão, ainda que as bordas não coincidam exatamente. |
| P2 | Alinhamento com dados raster | As células coincidem com pixels e tiles de imagens sem reamostragem. |
| P3 | Geocódigo por prefixo | Truncar o identificador da célula produz exatamente o identificador da célula-mãe, e uma curva de preenchimento do espaço preserva a proximidade. |
| P4 | Vizinhança uniforme | Todas as células vizinhas estão à mesma distância e compartilham uma aresta. |
| P8 | Compatibilidade com o legado cartográfico | As células se articulam com folhas de mapas, tiles de serviços web e grades estatísticas existentes. |

**1C1.**

| Propriedade | Quadrada | Triangular | Hexagonal | Justificativa |
|---|---|---|---|---|
| P1b Hierarquia aproximada utilizável | | | | |
| P2 Alinhamento com dados raster | | | | |
| P3 Geocódigo por prefixo | | | | |
| P4 Vizinhança uniforme | | | | |
| P8 Compatibilidade com o legado cartográfico | | | | |

## Parte 1D — Propriedades objetivas

As notas abaixo decorrem de demonstração geométrica ou de cálculo e, por isso, não são postas em votação. Podem, no entanto, ser revistas diante de evidência. Se discordar de alguma, registre a objeção com a demonstração, o contraexemplo ou a referência que a sustenta.

| Código | Propriedade | Quadrada | Triangular | Hexagonal | Fundamento |
|---|---|---|---|---|---|
| P1a | Aninhamento exato entre níveis | 1 | 1 | 0 | Nenhuma abertura particiona exatamente um hexágono em hexágonos menores. |
| P5 | Orientação congruente | 1 | 0,5 | 1 | Triângulos alternam orientação; quadrados e hexágonos são congruentes por translação. |
| P6 | Compacidade (IPQ normalizado ao hexágono) | 0,87 | 0,67 | 1 | IPQ = 4πA/P²: hexágono 0,907, quadrado 0,785, triângulo 0,605. |
| P7 | Subpavimentação intervalar | 1 | 0,4 | 0,2 | A aritmética intervalar opera nativamente sobre caixas, isto é, produtos de intervalos. |

**1D1. Objeções, com evidência:**

> 

## Parte 1E — Definições e novas propriedades

**1E1. Alguma definição das partes 1C ou 1D é ambígua, imprecisa ou mistura duas propriedades distintas?** Proponha a redação que considera correta.

> 

**1E2. Que propriedades geométricas ou computacionais relevantes faltam?** Para cada uma, informe nome, definição operacional, se é objetiva ou de julgamento, e a nota que atribuiria a cada forma. **Propriedades que favoreçam células hexagonais ou triangulares são expressamente bem-vindas.**

> 

**1E3. Outros comentários, inclusive sobre possíveis vieses na concepção desta consulta:**

> 

*Obrigado pela participação. Você receberá o resumo anonimizado desta rodada e o questionário da rodada 02.*
