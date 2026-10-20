Na instalação, corrigir se necessário, partindo-se de dois pressupostos: o PostgREST se conecta ao mesmo banco do LimeSurvey, e os microserviços consomem tanto as views da rodada quanto o retorno da rodada 02.

**Arquitetura.** O LimeSurvey continua intocado. Os scripts em `sql/` criam dois esquemas ao lado das tabelas dele. O esquema `delphi`, privado, guarda o registro das rodadas e um retrato em JSONB das respostas, com as chaves iguais às da exportação do LimeSurvey. Esse retrato é gerado por uma única função que conhece as duas convenções de nomes, a do LimeSurvey 6 e a do 7. O esquema `api`, o único exposto pelo PostgREST, contém:

- as views pseudonimizadas da rodada;
- a lista do painel;
- um relatório de pendências para a coordenação;
- a função de retorno da rodada 02, que o JavaScript da pesquisa chama com o token do próprio participante.

As exportações em CSV desaparecem, e com elas o conversor e o publicador em Python. Em seu lugar entram um script de coleta, que baixa a rodada da API no mesmo formato de antes, e um gerador de JWT para a coordenação, ambos só com a biblioteca padrão. A agregação e os escores continuam em Python, sobre os arquivos versionados, para que qualquer auditor reproduza os resultados sem acesso ao banco.

**Acesso.** A visibilidade é garantida pelo próprio PostgreSQL. Enquanto a rodada está aberta, o papel anônimo não vê nada dela. Depois de fechada, vê os dados pseudonimizados. A lista do painel só aparece depois de publicada explicitamente. Em nenhum momento esse papel alcança o esquema `delphi` ou as tabelas do LimeSurvey. O CORS restringe as chamadas pelo navegador à origem do LimeSurvey. A função `delphi.purge()` cuida da retenção no fim do prazo.

**Testes.** Testei com PostgreSQL 16 e um PostgREST 14 real, sobre os dados de teste do LimeSurvey 6.17 e 7.6:

- os arquivos baixados pela API são idênticos byte a byte aos que o conversor Python antigo gerava;
- a agregação dá o mesmo resultado de antes;
- o retorno da rodada 02 coincide com as medianas calculadas em Python.

Os testes automatizados cobrem tudo isso. Os de banco rodam quando a variável `DELPHI_TEST_DSN` aponta para um banco descartável.

Uma ressalva sobre o tamanho do código. O lado Python encolheu à metade, mas o total cresceu: saíram cerca de 350 linhas e entraram cerca de 650, quase todas em SQL. O ganho com PostgREST não está em escrever menos código. Está em funções que antes não existiam (controle de acesso por papéis, retorno da rodada 02, relatório de pendências e expurgo) e em nenhum dado sigiloso sair do banco.
