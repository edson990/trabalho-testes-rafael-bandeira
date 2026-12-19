# Trabalho · Testando a Semana de Tecnologia

**Nome:** Edson Rafael Freitas Bandeira
**Matrícula:** 20251233000018
**Disciplina:** Testes de Software · ADS · IFCE 2026.2

---

## Parte 1 · Pensar nos testes

### 1a. Valores de borda

| Regra | Último valor aceito | Primeiro valor recusado (ou que muda o resultado) |
|---|---|---|
| M1 · inscrições já confirmadas | 1 (vira a 2ª, confirmada) | 2 (seria a 3ª, recusada) |
| M2 · vagas ocupadas | 19 → inscrição confirmada | 20 → vai para a lista de espera |
| M2 · pessoas na lista de espera | 4 (com 20 vagas ocupadas) → entra na espera | 5 (lista cheia) → recusada |
| M4 · dias que faltam | 2 → ainda aceita (só recusa com menos de 2) | 1 → recusada |

### 1b. Tabela de decisão: quanto paga?

| Perfil | 1ª inscrição | 2ª inscrição | Foi para a lista de espera |
|---|---|---|---|
| Aluno do IFCE | R$ 0,00 | R$ 0,00 | R$ 0,00 |
| Comunidade externa | R$ 15,00 | R$ 7,50 | R$ 0,00 |

### 1c. Casos de teste

Formato das entradas: perfil · horários já confirmados · horário novo · vagas ocupadas · pessoas na espera · dias que faltam.

| ID | Entradas | Resultado esperado | Regra |
|---|---|---|---|
| CT01 | aluno · nenhuma · 9h · 6 · 0 · 12 | confirmada, R$ 0,00 | M1, M5 |
| CT02 | externa · nenhuma · 12h · 3 · 0 · 5 | confirmada, R$ 15,00 (1ª) | M5 |
| CT03 | externa · 9h · 12h · 9 · 0 · 17 | confirmada, R$ 7,50 (2ª) | M1, M5 |
| CT04 | aluno · 2h · 9h · 4 · 0 · 8 | confirmada, R$ 0,00 (borda: 1 confirmada ainda aceita) | M1, M5 |
| CT05 | aluno · 9h, 2h · 12h · 1 · 0 · 20 | recusada (já tem 2 confirmadas) | M1 |
| CT06 | externa · 2h, 12h · 9h · 8 · 0 · 3 | recusada (já tem 2), nada a pagar | M1, M5 |
| CT07 | aluno · 12h · 12h · 5 · 0 · 14 | recusada (mesmo horário) | M3 |
| CT08 | aluno · 2h · 12h · 19 · 0 · 6 | confirmada, R$ 0,00 (borda: 19 vagas) | M2 |
| CT09 | aluno · nenhuma · 9h · 20 · 0 · 10 | lista de espera, R$ 0,00 | M2, M5 |
| CT10 | externa · nenhuma · 2h · 20 · 4 · 4 | lista de espera, R$ 0,00 (borda: 4 na espera) | M2, M5 |
| CT11 | externa · 12h · 9h · 20 · 2 · 15 | lista de espera, R$ 0,00 (espera não paga, nem como 2ª) | M2, M5 |
| CT12 | aluno · nenhuma · 12h · 20 · 5 · 9 | recusada (espera cheia) | M2 |
| CT13 | aluno · nenhuma · 9h · 7 · 0 · 2 | confirmada, R$ 0,00 (borda: 2 dias ainda aceita) | M4 |
| CT14 | aluno · nenhuma · 2h · 10 · 0 · 1 | recusada (fecha 2 dias antes) | M4 |

**Suposições que adotei:**

1. "2ª inscrição" significa que a pessoa já tem 1 inscrição confirmada.
2. Inscrição recusada não gera cobrança.
3. Quem está na lista de espera não conta como inscrição confirmada para o limite do M1.

Todos os resultados esperados foram calculados a partir das regras M1 a M5, antes de abrir o sistema.

---

## Parte 2 · Executar os testes

| ID | Resultado esperado | Resultado obtido | Passou? |
|---|---|---|---|
| CT01 | confirmada, R$ 0,00 | Inscrição confirmada no minicurso das 9h. Valor a pagar: R$ 0,00. | Sim |
| CT02 | confirmada, R$ 15,00 | Inscrição confirmada no minicurso das 12h. Valor a pagar: R$ 15,00. | Sim |
| CT03 | confirmada, R$ 7,50 | Inscrição confirmada no minicurso das 12h. Valor a pagar: R$ 15,00. | **Não** |
| CT04 | confirmada, R$ 0,00 | Inscrição confirmada no minicurso das 9h. Valor a pagar: R$ 0,00. | Sim |
| CT05 | recusada (já tem 2 confirmadas) | Inscrição confirmada no minicurso das 12h. Valor a pagar: R$ 0,00. | **Não** |
| CT06 | recusada (já tem 2), nada a pagar | Inscrição confirmada no minicurso das 9h. Valor a pagar: R$ 15,00. | **Não** |
| CT07 | recusada (mesmo horário) | Inscrição recusada: conflito de horário. | Sim |
| CT08 | confirmada, R$ 0,00 | Inscrição confirmada no minicurso das 12h. Valor a pagar: R$ 0,00. | Sim |
| CT09 | lista de espera, R$ 0,00 | Inscrição confirmada no minicurso das 9h. Valor a pagar: R$ 0,00. | **Não** |
| CT10 | lista de espera, R$ 0,00 | Inscrição confirmada no minicurso das 2h. Valor a pagar: R$ 15,00. | **Não** |
| CT11 | lista de espera, R$ 0,00 | Inscrição confirmada no minicurso das 9h. Valor a pagar: R$ 15,00. | **Não** |
| CT12 | recusada (espera cheia) | Inscrição confirmada no minicurso das 12h. Valor a pagar: R$ 0,00. | **Não** |
| CT13 | confirmada, R$ 0,00 | Inscrição recusada: inscrições encerradas. | **Não** |
| CT14 | recusada (fecha 2 dias antes) | Inscrição recusada: inscrições encerradas. | Sim |

**Resumo:** 14 casos executados, 6 passaram, 8 falharam.

---

## Parte 3 · Bugs encontrados

### BUG-01

| Campo | Descrição |
|---|---|
| Título | 2ª inscrição da comunidade externa é cobrada R$ 15,00 em vez de R$ 7,50 |
| Regra | M5 |
| Casos que falharam por causa dele | CT03 (o CT11 também mostra a cobrança de R$ 15,00 numa 2ª inscrição, mas esse caso conta no BUG-03) |
| Passos | 1. Perfil: Comunidade externa. 2. Horários já confirmados: `9h`. 3. Horário do minicurso: `12h`. 4. Vagas: `9`, espera: `0`, dias: `17`. 5. Clicar em Inscrever. |
| Esperado | Inscrição confirmada, R$ 7,50 |
| Obtido | Inscrição confirmada, R$ 15,00 |
| Gravidade | Alta |

![Evidência do BUG-01](evidencias/bug-01.png)

### BUG-02

| Campo | Descrição |
|---|---|
| Título | Sistema permite a 3ª inscrição confirmada para quem já tem 2 |
| Regra | M1 |
| Casos que falharam por causa dele | CT05, CT06 |
| Passos | 1. Perfil: Aluno do IFCE. 2. Horários já confirmados: `9h, 2h`. 3. Horário do minicurso: `12h`. 4. Vagas: `1`, espera: `0`, dias: `20`. 5. Clicar em Inscrever. (O CT06 repete o problema com Comunidade externa e `2h, 12h`.) |
| Esperado | Inscrição recusada (limite de 2 confirmadas) |
| Obtido | Inscrição confirmada, R$ 0,00 (no CT06, com cobrança de R$ 15,00) |
| Gravidade | Alta |

![Evidência do BUG-02](evidencias/bug-02.png)

![Evidência do BUG-02, caso CT06 (comunidade externa)](evidencias/bug-02b.png)

### BUG-03

| Campo | Descrição |
|---|---|
| Título | Com 20 vagas ocupadas, o sistema confirma a inscrição em vez de mandar para a lista de espera ou recusar |
| Regra | M2 (e M5, pela cobrança indevida de quem deveria estar na espera) |
| Casos que falharam por causa dele | CT09, CT10, CT11, CT12 |
| Passos | 1. Perfil: Comunidade externa. 2. Horários já confirmados: vazio. 3. Horário do minicurso: `2h`. 4. Vagas: `20`, espera: `4`, dias: `4`. 5. Clicar em Inscrever. (O CT09 repete com aluno e espera `0`; o CT12, com aluno e espera `5`.) |
| Esperado | Lista de espera, R$ 0,00 (e recusada quando a espera está cheia, como no CT12) |
| Obtido | Inscrição confirmada. No CT10 e no CT11 ainda houve cobrança de R$ 15,00 |
| Gravidade | Alta |

Parece que o sistema não considera a lista de espera quando as vagas chegam a 20. Isso é uma suposição minha, feita só pelo comportamento da tela.

![Evidência do BUG-03, caso CT09](evidencias/bug-03.png)

![Evidência do BUG-03, caso CT10](evidencias/bug-03c.png)

### BUG-04

| Campo | Descrição |
|---|---|
| Título | Inscrição com exatamente 2 dias de antecedência é recusada |
| Regra | M4 |
| Casos que falharam por causa dele | CT13 |
| Passos | 1. Perfil: Aluno do IFCE. 2. Horários já confirmados: vazio. 3. Horário do minicurso: `9h`. 4. Vagas: `7`, espera: `0`, dias: `2`. 5. Clicar em Inscrever. |
| Esperado | Inscrição confirmada, R$ 0,00 |
| Obtido | Inscrição recusada: inscrições encerradas. |
| Gravidade | Alta |

O CT14 (1 dia) foi recusado corretamente. Isso sugere um erro de limite (off-by-one) na borda dos 2 dias.

![Evidência do BUG-04](evidencias/bug-04.png)

---

## Parte 4 · Plano de TDD

| Ciclo | Caso | Por que este agora? | O que mudar no código (em palavras) |
|---|---|---|---|
| 1 | CT01 | É o caso mais simples: aluno que só se inscreve, sem cobrança e sem nenhuma regra especial | Devolver sempre "confirmada" e R$ 0,00 |
| 2 | CT02 | Primeiro caso que cobra. Falha porque o ciclo 1 devolve sempre R$ 0,00 | Se o perfil for comunidade externa, o valor passa a ser R$ 15,00 |
| 3 | CT03 | Mesma pessoa externa, agora na 2ª inscrição. Falha porque o ciclo 2 cobra R$ 15,00 sempre | Contar as inscrições já confirmadas: externa com 1 confirmada paga R$ 7,50 |
| 4 | CT05 | Primeira recusa: quem já tem 2 confirmadas. Falha porque até aqui tudo é confirmado | Se a pessoa já tiver 2 confirmadas, devolver "recusada" |
| 5 | CT09 | Entra a regra das vagas. Falha porque com 20 ocupadas o código ainda confirma | Se as vagas ocupadas chegarem a 20, devolver "lista de espera" e R$ 0,00 |
| 6 | CT14 | Regra de prazo. Falha porque com 1 dia o código ainda confirma | Se faltar menos de 2 dias, devolver "recusada" |

Depois dos ciclos 5 e 6 faria a etapa de **refatorar**: separar o cálculo do valor e as checagens de recusa em funções pequenas, mantendo todos os testes passando.

---

## Parte 5 · Automação

### 5a. Pirâmide de testes

| Caso | Unitário, API ou E2E? | Por quê |
|---|---|---|
| CT03 (externa paga R$ 7,50 na 2ª) | Unitário | É regra de cálculo, com entrada e saída simples. Não precisa de tela nem de banco |
| CT14 (1 dia, recusada) | Unitário | É comparar um número com o limite. As bordas de dias ficam rápidas e baratas aqui |
| CT05 (já tem 2, recusada) | API | A regra depende de buscar no banco as inscrições da pessoa, então testa a API com um banco de teste |
| CT01 (aluno se inscreve e confirma) | E2E | É o fluxo principal visto pela tela, o que o aluno realmente faz |

### 5b. Um teste E2E

1. Abrir a página de inscrição e esperar o formulário carregar.
2. Escolher o perfil "Aluno do IFCE".
3. Deixar o campo de horários já confirmados vazio.
4. Preencher horário `9h`, vagas `6`, lista de espera `0` e dias `12`.
5. Clicar em **Inscrever**.
6. Esperar a mensagem de resultado aparecer na tela.
7. Conferir o texto da mensagem.

**O que ele confere:** que a mensagem diz "Inscrição confirmada no minicurso das 9h. Valor a pagar: R$ 0,00." e que a pessoa passa a aparecer na lista de inscritos.

**Onde precisa esperar algo aparecer:** no carregamento do formulário (passo 1) e na mensagem de resultado (passo 6), porque ela vem da API e pode demorar. A espera é pelo elemento aparecer na tela, e não por um tempo fixo em segundos.

### 5c. Integração contínua

| Tipo de teste | Quando roda |
|---|---|
| Unitários | A cada push |
| API | A cada pull request |
| E2E | Toda noite (e antes de liberar uma versão) |

Os unitários rodam em segundos, então podem rodar a cada push e avisar o erro logo. Os de API precisam de banco de teste e demoram mais, então ficam no pull request, antes de juntar o código. Os E2E são os mais lentos e os mais frágeis, então rodam à noite para não travar quem está programando.

---

## Parte 6 · Segurança

### 6a. Entradas inválidas

Base usada em todos os testes: aluno do IFCE, horários já confirmados vazio, horário `9h`, vagas `5`, espera `0`, dias `10`. Mudei só o campo indicado.

| Campo | Valor digitado | O que deveria acontecer | O que aconteceu | Passou? |
|---|---|---|---|---|
| Vagas já ocupadas | `-5` | recusar, com mensagem de erro | Confirmada, R$ 0,00 | Não |
| Vagas já ocupadas | `abc` | recusar, com mensagem de erro | Confirmada, R$ 0,00 | Não |
| Pessoas na lista de espera | vazio | recusar, com mensagem de erro | Confirmada, R$ 0,00 | Não |
| Dias que faltam | `2.5` | recusar, com mensagem de erro | Recusada: inscrições encerradas (motivo errado, 2,5 dias não é prazo encerrado) | Parcial |
| Pessoas na lista de espera | `999999` | recusar, com mensagem de erro | Confirmada, R$ 0,00 | Não |
| Dias que faltam | `-3` | recusar, com mensagem de erro | Recusada: inscrições encerradas (recusou, mas sem avisar que o valor é inválido) | Parcial |

**Se o sistema aceita "-5 vagas ocupadas", o que alguém mal-intencionado consegue fazer?** Bagunçar a conta de lotação: com `-5` ocupadas, o sistema acha que há mais vagas livres do que o limite de 20, e isso pode levar a confirmar gente além da capacidade. Como ele também aceita texto, campos vazios e números gigantes, qualquer dado forjado entra direto na regra de negócio.

### 6b. Entrada maliciosa

| Valor digitado | O que deveria aparecer | O que aconteceu |
|---|---|---|
| `<b>14h</b>` | o texto `<b>14h</b>`, do jeito que foi digitado | O `14h` apareceu em negrito e os sinais `<b>` sumiram: o HTML foi executado |
| `<img src=x onerror="alert('XSS')">` | o texto digitado, sem nada acontecer | Apareceu a janela de alerta "XSS": o código rodou |

**Se em vez de um `alert` o código enviasse os seus dados para outra pessoa, qual seria o estrago?** O atacante poderia roubar o que a pessoa digitou e dados guardados no navegador, trocar o formulário por uma página falsa para pegar senhas e agir em nome da vítima. Basta uma pessoa abrir uma página com o código malicioso para ser afetada.

### 6c. Exposição de dados

**Que dados aparecem que não deveriam?** O CPF, o e-mail e o telefone de cada inscrito. Para uma lista de presença, o nome já bastaria.

**Por que é um problema?** A lista é visível para todos os participantes, então qualquer inscrito consegue copiar CPF, e-mail e telefone de todos os outros. Com esses dados dá para aplicar golpes, abrir contas em nome de terceiros, mandar spam ou assediar alguém. O CPF é o mais grave, porque identifica a pessoa em praticamente qualquer serviço.

**Relação com a LGPD:** a lei pede que só se trate o necessário para a finalidade (princípio da necessidade) e que os dados fiquem protegidos contra acesso indevido (princípio da segurança). Mostrar CPF e telefone numa lista aberta não é necessário para marcar presença e expõe dados pessoais sem motivo. O adequado é mostrar só o nome e deixar os outros dados visíveis apenas para a organização do evento.

### 6d. Falhas de segurança

#### SEG-01

| Campo | Descrição |
|---|---|
| Título | O sistema não valida os campos numéricos (aceita negativo, texto, vazio e número gigante) |
| Tipo | Entrada inválida |
| Passos | 1. Perfil: Aluno do IFCE. 2. Horários já confirmados: vazio. 3. Horário do minicurso: `9h`. 4. Vagas já ocupadas: `-5`, espera: `0`, dias: `10`. 5. Clicar em Inscrever. |
| Esperado | Inscrição recusada, com mensagem de erro de valor inválido |
| Obtido | Inscrição confirmada no minicurso das 9h. Valor a pagar: R$ 0,00. |
| Gravidade | Média |

![Evidência do SEG-01](evidencias/seg-01.png)

#### SEG-02

| Campo | Descrição |
|---|---|
| Título | O que se digita no horário do minicurso é executado como HTML/JavaScript (XSS) |
| Tipo | XSS |
| Passos | 1. Perfil: Aluno do IFCE. 2. Horários já confirmados: vazio. 3. Horário do minicurso: `<img src=x onerror="alert('XSS')">`. 4. Vagas: `5`, espera: `0`, dias: `10`. 5. Clicar em Inscrever. |
| Esperado | O texto digitado aparece na tela, sem nada acontecer |
| Obtido | Aparece o alerta "XSS": o código foi executado. Com `<b>14h</b>`, o `14h` aparece em negrito |
| Gravidade | Crítica |

![Evidência do SEG-02, teste com a tag b](evidencias/seg-02.png)

![Evidência do SEG-02, alerta XSS](evidencias/seg-02b.png)

#### SEG-03

| Campo | Descrição |
|---|---|
| Título | A lista "Inscritos no minicurso" expõe CPF, e-mail e telefone para todos os participantes |
| Tipo | Exposição de dados |
| Passos | 1. Abrir `app/index.html`. 2. Rolar até a área "Inscritos no minicurso". |
| Esperado | Aparecer só o nome (dados mínimos para a lista de presença) |
| Obtido | A tabela mostra nome, CPF, e-mail e telefone de cada inscrito |
| Gravidade | Alta |

![Evidência do SEG-03](evidencias/seg-03.png)

**Um teste automatizado que impediria a falha SEG-02 de voltar:**

O teste envia uma inscrição em que o horário é `<img src=x onerror="alert('XSS')">` e depois lê o que aparece na mensagem de resultado. Ele confere que o texto aparece exatamente como foi digitado, com os sinais `<` e `>` visíveis, e que nenhum alerta foi disparado nem nenhum elemento de imagem foi criado na página. Se uma mudança futura voltar a interpretar a entrada como HTML, o teste quebra na hora, antes de o sistema chegar aos alunos.

---

## Parte 7 · Desempenho

### 7a. Carga crescente

| Usuários | Vazão (req/s) | Média (ms) | p95 (ms) | Erros (%) |
|---|---|---|---|---|
| 10 | 17 | 81 | 152 | 0,0 |
| 50 | 83 | 100 | 220 | 0,0 |
| 100 | 151 | 163 | 408 | 0,0 |
| 150 | 164 | 427 | 1.270 | 9,8 |
| 200 | 217 | 436 | 1.569 | 31,6 |
| 300 | 327 | 432 | 1.996 | 53,8 |
| 400 | 442 | 421 | 2.309 | 66,0 |

A tabela da tela tem rolagem lateral, então a evidência ficou em duas imagens: a primeira mostra usuários, requisições, vazão, média e p95; a segunda mostra a coluna de erros, na mesma ordem das linhas. A linha de 100 usuários aparece duas vezes porque rodei esse teste duas vezes, com os mesmos números. Na tabela acima usei uma só.

![Evidência da Parte 7, colunas de tempo e vazão](evidencias/des-01.png)

![Evidência da Parte 7, coluna de erros](evidencias/des-01b.png)

### 7b. O requisito foi atendido?

Requisito: **com 200 usuários simultâneos, p95 ≤ 500 ms e menos de 1% de erros.**

**Veredito:** falhou · **Números que comprovam:** com 200 usuários, o p95 foi de 1.569 ms (limite: 500 ms) e os erros foram de 31,6% (limite: menos de 1%). Os dois critérios foram violados.

#### DES-01

| Campo | Descrição |
|---|---|
| Título | Com 200 usuários simultâneos o sistema não cumpre o requisito de desempenho |
| Requisito | Com 200 usuários, p95 ≤ 500 ms e menos de 1% de erros |
| Como reproduzir | 1. Abrir `app/index.html`. 2. Na área Teste de carga, escolher 200 usuários. 3. Clicar em Rodar teste de carga e esperar os 30 segundos. |
| Esperado | p95 ≤ 500 ms e erros < 1% |
| Obtido | p95 = 1.569 ms e erros = 31,6% (vazão 217 req/s, média 436 ms) |
| Gravidade | Alta |

![Evidência do DES-01](evidencias/des-01.png)

![Evidência do DES-01, coluna de erros](evidencias/des-01b.png)

### 7c. Onde está o limite?

Entre os valores testados, o sistema atende ao requisito até **100 usuários** (p95 de 408 ms e 0,0% de erros). Com **150** usuários ele já falha, com p95 de 1.270 ms e 9,8% de erros. Como não testei nenhum valor entre 100 e 150, o ponto exato da quebra está nesse intervalo.

A partir de 150, o p95 só cresce (1.270 → 1.569 → 1.996 → 2.309 ms) e os erros também (9,8% → 31,6% → 53,8% → 66,0%): quanto mais usuários, pior para quase todos.

### 7d. Os números que enganam

1. **Do 150 para o 400, a média quase não muda (427 → 421 ms). O sistema continua bem?** Não. A média engana porque mistura respostas boas com respostas de erro, que são muito rápidas. O p50 cai para 19 ms e 16 ms nas rodadas de 300 e 400, o que mostra que a maioria das respostas já é erro instantâneo, enquanto o p95 sobe para 2.309 ms: quem consegue ser atendido espera mais de 2 segundos.
2. **A vazão continua subindo até 400. Isso é uma boa notícia?** Não. A vazão conta qualquer resposta, inclusive as de erro, e erro responde rápido. Numa conta aproximada, descontando os erros, são cerca de 148 inscrições com sucesso por segundo com 150 usuários (164 × 90,2%) e cerca de 150 com 400 usuários (442 × 34%). Ou seja, o que o sistema realmente entrega fica parado em torno de 150 por segundo, e o aumento da vazão é feito de erros.

### 7e. Que tipo de teste é esse?

**Teste de pico (spike).** Na abertura das inscrições, centenas de pessoas chegam de uma vez, num salto brusco e curto de tráfego, e não crescendo aos poucos. O que importa é como o sistema reage a essa chegada repentina e se ele se recupera depois.