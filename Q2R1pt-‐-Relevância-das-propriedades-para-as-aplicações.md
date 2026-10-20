Brazilian Portuguese text.

**Consulta Delphi DGGS-4N · Rodada 01 · Painel de aplicações**

## Apresentação

Você foi convidado(a) a integrar o painel de aplicações de uma consulta Delphi sobre grades nacionais discretas (DGGS-4N). Uma grade nacional discreta divide o território em células hierárquicas, identificadas por códigos. Ela pode servir de base comum para estatísticas oficiais, cadastro, sensoriamento remoto, endereçamento, saúde, logística e integração de dados entre órgãos públicos.

Neste questionário, pedimos que você julgue **quanto cada propriedade de uma grade importa para cada aplicação**. Não é preciso saber qual forma de célula satisfaz cada propriedade: essa avaliação cabe a outro painel, de perfil matemático. O que se pergunta aqui é o que cada aplicação exige na prática.

As respostas são individuais e permanecem anônimas enquanto a consulta estiver aberta. Ao final de cada rodada, você recebe a mediana e a dispersão das respostas do painel, junto com as justificativas anonimizadas, e pode rever as suas. Discordâncias bem fundamentadas são tão valiosas quanto concordâncias.

Tempo estimado: 30 a 45 minutos. Você pode deixar de responder as aplicações com as quais não tenha familiaridade.

**Prazo de resposta:** ____ / ____ / ______

**Contato da coordenação:** ________________________

## Parte 2A — Perfil e consentimento

Enquanto a consulta estiver aberta, suas respostas são identificadas apenas por um código pseudônimo (R001, R002, …) atribuído pela coordenação, e nenhum nome é revelado, nem aos demais painelistas. A correspondência entre código e pessoa é mantida fora do repositório público, conforme a Lei Geral de Proteção de Dados (Lei 13.709/2018). Quem responder aos dois questionários mantém o mesmo código. Após o fechamento, a divulgação segue o nível que você escolher na pergunta 2A6.

**2A1. Grupo de atuação principal** (marque um)

- [ ] Estatísticas oficiais
- [ ] Cadastro e registro de imóveis
- [ ] Sensoriamento remoto e monitoramento ambiental
- [ ] Endereçamento, serviços postais e logística
- [ ] Vigilância em saúde e serviços de emergência
- [ ] Academia (SIG, cartografia, infraestrutura de dados espaciais)
- [ ] Outro: ________________________

**2A2. Tipo de instituição:** [ ] órgão público federal · [ ] estadual · [ ] municipal · [ ] universidade ou instituto de pesquisa · [ ] empresa · [ ] organização da sociedade civil · [ ] organismo internacional · [ ] outro

**2A3. Anos de experiência na área:** [ ] menos de 5 · [ ] 5 a 10 · [ ] 11 a 20 · [ ] mais de 20

**2A4. Já trabalhou com grades discretas?** (marque todas que se aplicam): [ ] grades estatísticas (IBGE, INSPIRE etc.) · [ ] H3 ou outras grades hexagonais · [ ] S2, quadtrees ou tiles · [ ] geocódigos (Geohash, Plus Codes, DIGIPIN etc.) · [ ] não

**2A5. Conflito de interesses.** Você tem, atualmente ou nos últimos três anos, vínculo com empresa ou instituição fornecedora de soluções baseadas em sistemas de geocódigos e/ou sistemas de grades? Considere emprego, sociedade, consultoria, financiamento ou participação em desenvolvimento.

- [ ] Não
- [ ] Sim. Descreva a natureza do vínculo e a solução envolvida: ________________________

A declaração é obrigatória. Ela é publicada de forma agregada por grupo para participantes anônimos e individualmente para os demais.

**2A6. Nível de divulgação após o fechamento da consulta** (marque um)

- [ ] **Anônimo.** Apenas meu grupo de atuação é divulgado.
- [ ] **Nominal.** Meu nome e minha instituição constam da lista pública do painel, mas minhas respostas não são atribuídas a mim.
- [ ] **Público.** Meu nome, minha instituição, minhas respostas e minhas justificativas são publicados individualmente.

Você pode mudar o nível escolhido até o fechamento da consulta. Depois da publicação, nomes e respostas passam a integrar o registro permanente do padrão e não podem ser retirados. Recortes de resultados por grupo ou por item só são publicados quando incluem ao menos três respondentes anônimos, para que as respostas destes não possam ser deduzidas por diferença.

Nome e instituição (preencher apenas nos níveis nominal e público): ________________________

**2A7. Consentimento**

- [ ] Li e concordo em participar. Autorizo o uso das minhas respostas e justificativas nos relatórios da consulta, conforme o nível de divulgação escolhido acima.

## Parte 2B — Definições

### Escala de relevância

| Nota | Significado |
|---|---|
| **0** | Irrelevante: a aplicação funciona igualmente bem sem esta propriedade. |
| **1** | Desejável: ajuda, mas sua ausência é contornável sem custo significativo. |
| **2** | Importante: sua ausência impõe custo, retrabalho ou perda de qualidade relevante. |
| **3** | Essencial: sem ela, a aplicação fica comprometida ou exige outra solução. |

### Propriedades

| Código | Propriedade | O que significa |
|---|---|---|
| P1a | Aninhamento exato | Cada célula de um nível é exatamente a união das suas células-filhas, sem lacunas nem sobreposições. |
| P1b | Hierarquia aproximada utilizável | Existe uma relação pai-filho consultável entre níveis, ainda que as bordas não coincidam exatamente. |
| P2 | Alinhamento com dados raster | As células coincidem com pixels e tiles de imagens sem necessidade de reamostragem. |
| P3 | Geocódigo por prefixo | Truncar o código de uma célula produz exatamente o código da célula-mãe; códigos próximos tendem a indicar lugares próximos. |
| P4 | Vizinhança uniforme | Todas as células vizinhas estão à mesma distância e compartilham uma aresta. |
| P5 | Orientação congruente | Todas as células são iguais entre si por simples translação, sem alternância de orientação. |
| P6 | Compacidade | A célula se aproxima de um círculo, ou seja, tem pouco perímetro em relação à área. |
| P7 | Subpavimentação intervalar | As células são produtos de intervalos de coordenadas, o que permite aritmética intervalar e a obtenção de uma cobertura interna garantida de um polígono. |
| P8 | Compatibilidade com o legado cartográfico | As células se articulam com folhas de mapas, tiles de serviços web e grades estatísticas existentes. |

## Parte 2C — Relevância das propriedades por aplicação

Para cada aplicação, informe primeiro sua familiaridade com ela. **Se a familiaridade for baixa, pule para a próxima aplicação.** Caso contrário, atribua de 0 a 3 a cada propriedade. Comentários são opcionais, mas muito úteis nas notas 0 e 3 e sempre que você discordar da descrição da aplicação.

### A01 · Estatísticas oficiais e controle de divulgação

Divulgação de dados em grade, com agregação adaptativa de células até atingir o número mínimo de unidades que protege o sigilo estatístico.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A02 · Comparabilidade intercensitária

Células fixas no tempo, que permitem comparar censos sucessivos independentemente de mudanças em setores censitários e limites municipais.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A03 · Sensoriamento remoto

Integração de imagens de satélite e produtos derivados (uso do solo, desmatamento, índices de vegetação) à grade nacional.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A04 · Cadastros ambientais e rurais

Representação e agregação de polígonos declarados, como os do Cadastro Ambiental Rural (CAR), e cruzamento com dados ambientais.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A05 · Indicadores municipais e setoriais

Indicadores de saúde, educação, assistência social e planejamento urbano comparáveis entre municípios de tamanhos e limites diferentes.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A06 · Vigilância epidemiológica

Análise de difusão de doenças, detecção de aglomerados e modelagem de propagação entre áreas vizinhas.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A07 · Endereçamento e códigos postais

Código postal ou geocódigo hierárquico, novo ou em reforma de um sistema existente (como o CEP), no qual o código identifica a região de entrega.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A08 · Logística e mobilidade

Roteirização, fluxos origem-destino, análise de acessibilidade e distribuição de cargas e passageiros.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A09 · Serviços de emergência

Localização de chamados e análise da cobertura de bombeiros, ambulâncias, defesa civil e polícia.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A10 · Demarcação por cobertura interna

Representação de um imóvel ou limite como três conjuntos de células: certamente internas, de fronteira indeterminada e certamente externas. O núcleo interno pode ser registrado como incontroverso, e a análise mais custosa fica restrita à faixa de fronteira.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A11 · Detecção de sobreposição cadastral

Comparação, em escala nacional, das coberturas internas de imóveis distintos. Qualquer interseção indica inconsistência de títulos ou levantamentos.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A12 · Federação de dados

Uso do código da célula como chave comum entre cadastros, estatísticas, dados ambientais e endereçamento, com cada órgão mantendo sua própria base e seu próprio sigilo.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A13 · Particionamento distribuído

Organização do armazenamento e da responsabilidade institucional por subdivisões territoriais, a partir de prefixos de código.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

### A14 · Triagem de risco

Triagem rápida de áreas sujeitas a desastres, riscos ambientais ou irregularidades, para priorizar análises detalhadas.

Familiaridade: [ ] alta · [ ] média · [ ] baixa (pular)

| Propriedade | Relevância (0–3) | Comentário |
|---|---|---|
| P1a Aninhamento exato | | |
| P1b Hierarquia aproximada | | |
| P2 Alinhamento raster | | |
| P3 Geocódigo por prefixo | | |
| P4 Vizinhança uniforme | | |
| P5 Orientação congruente | | |
| P6 Compacidade | | |
| P7 Subpavimentação intervalar | | |
| P8 Legado cartográfico | | |

## Parte 2D — Exigência de aninhamento exato

Algumas aplicações produzem resultados com efeito jurídico ou contábil, ou dependem de uma chave única. Nelas, uma grade sem aninhamento exato (P1a) pode ser inadmissível, qualquer que seja seu desempenho nos demais critérios.

Para cada aplicação, indique se ela **exige** aninhamento exato, isto é, se uma hierarquia apenas aproximada a tornaria inviável, e não apenas pior. Responda apenas as aplicações com que você tem familiaridade.

| Aplicação | Exige? (sim / não / não sei) | Justificativa |
|---|---|---|
| A01 Estatísticas oficiais e controle de divulgação | | |
| A02 Comparabilidade intercensitária | | |
| A03 Sensoriamento remoto | | |
| A04 Cadastros ambientais e rurais | | |
| A05 Indicadores municipais e setoriais | | |
| A06 Vigilância epidemiológica | | |
| A07 Endereçamento e códigos postais | | |
| A08 Logística e mobilidade | | |
| A09 Serviços de emergência | | |
| A10 Demarcação por cobertura interna | | |
| A11 Detecção de sobreposição cadastral | | |
| A12 Federação de dados | | |
| A13 Particionamento distribuído | | |
| A14 Triagem de risco | | |

## Parte 2E — Propostas

A avaliação só é confiável se representar bem as necessidades de todos os usuários. **Aplicações em que a vizinhança, a distância ou a forma arredondada das células sejam decisivas são expressamente bem-vindas.** As propostas serão submetidas a todo o painel na rodada seguinte.

**2E1. Aplicações que faltam.** Para cada uma: nome, breve descrição, usuários institucionais e as propriedades que você considera decisivas.

> 

**2E2. Necessidades não cobertas.** Alguma exigência prática das suas aplicações não está representada pelas propriedades P1a a P8? Descreva-a em termos de uso; o painel de geometria a traduzirá em propriedade, se for o caso.

> 

**2E3. Alguma aplicação da lista está mal definida, duplicada ou deveria ser dividida?**

> 

**2E4. Outros comentários, inclusive sobre possíveis vieses na concepção desta consulta:**

> 

*Obrigado pela participação. Você receberá o resumo anonimizado desta rodada e o questionário da rodada 02.*