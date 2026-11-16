# Anexo D — Roteiro do Pitch e da Demonstração

**Solução:** Radar de Oportunidades Acadêmicas (OportUni)  
**Equipe:** Adryan Andrade (PO), Allan Gonçalves (Back-End 1), Allan Maia (Back-End 2), Bianca Santos (Front-End e Dev Líder), Isabel Motta (SM) — Turma ADS - T1 (2026.2)  
**Disciplina:** Programação Orientada a Objetos Avançada (POOALAB) — Prof. Mario Jorge Pereira

**Formato (manual POOALAB):** pitch de até **5 minutos** + até **3 minutos** de perguntas. Demonstração ao vivo do fluxo principal, sem navegar por funcionalidades secundárias. Toda a equipe deve estar pronta para responder.

---

## 1. Roteiro do pitch (Anexo D)

| Parte | Conteúdo esperado | Anotações da equipe |
| :-- | :-- | :-- |
| **Abertura** | Nome da solução e uma frase concreta sobre o problema. | **OportUni** é o mural único de oportunidades acadêmicas da UCSal. Hoje, bolsas, monitorias e editais se espalham entre Instagram, WhatsApp e murais físicos, e o aluno descobre tarde demais. |
| **Público e contexto** | Quem enfrenta o problema e em qual situação. | Estudantes de todos os cursos da UCSal, que precisam acompanhar editais durante o semestre. Professores e coordenadores, que precisam captar candidatos e hoje recebem inscrições soltas por e-mail e WhatsApp. |
| **Evidências** | O que foi descoberto e qual hipótese precisou mudar. | Pesquisa de 11 a 17/09/2026: **45 estudantes** e **8 professores**. **40 de 45 (88,9%)** já perderam uma oportunidade por informação tardia; **100%** dos respondentes disseram precisar de um local único. **6 de 8 docentes (75%)** colocaram o download de CSV/Excel dos inscritos como prioridade máxima. Esse dado mudou o escopo: a exportação CSV entrou no MVP. |
| **Proposta** | Qual resultado o MVP permite alcançar. | O estudante encontra a vaga, filtra por eixo ou tipo e se inscreve **sem criar conta**. O professor publica a vaga, acompanha os inscritos e **baixa a lista em CSV**. |
| **Demonstração** | Execução do fluxo principal com dados preparados. | Ver o roteiro da seção 3: login do professor → publicar vaga → aluno filtra e se inscreve → professor vê o inscrito → CSV no Excel/LibreOffice. |
| **Decisões e limites** | Justificativa do escopo e limitações conhecidas. | Escopo: só o fluxo central. Ficaram de fora chat, anexo de currículo, e-mail automático e login de aluno. Limites: amostra pequena, sem teste de usabilidade com o público, sessões em memória, só professor tem login. |
| **Aprendizado** | Resultado alcançado e próximo passo mais importante. | Fluxo completo funcionando, com **27 testes automatizados** passando. Próximo passo mais importante: testar a interface com estudantes e professores de verdade. |

---

## 2. Roteiro cronometrado (5 minutos)

Divisão de falas **sugerida** (ajustar na reunião de ensaio; a banca pode perguntar a qualquer integrante).

| Tempo | Parte | Quem fala | O que dizer |
| :-- | :-- | :-- | :-- |
| **0:00–0:40** | Contexto: abertura, público e problema | Adryan (PO) | "Quem aqui já perdeu o prazo de uma bolsa ou monitoria porque ficou sabendo tarde?" Apresentar o **OportUni** e o problema: vagas espalhadas entre Instagram, WhatsApp e murais; professores recebendo inscrições soltas. Usar a formulação do manual: *para estudantes e professores da UCSal, que enfrentam divulgação fragmentada de oportunidades durante o semestre, a consequência é perder prazos e baixo alcance; hoje se viram com redes sociais, grupos e murais.* |
| **0:40–1:15** | Pesquisas realizadas | Adryan (PO) | 45 estudantes e 8 professores. 88,9% já perderam oportunidade; 100% querem um local único; 75% dos professores pediram exportação CSV. "Isso mudou nossa direção: o CSV virou requisito do MVP." Deixar claro que a pesquisa mede **interesse**, não uso real. |
| **1:15–1:50** | Proposta de valor e recorte do MVP (o que tem e o que não tem) | Isabel (SM) | **Proposta de valor:** o estudante acha a vaga e se inscreve sem conta; o professor publica, acompanha e exporta os inscritos. **O que tem no MVP:** login de professor, mural com filtros, detalhe da vaga, cadastro de vaga, inscrição do estudante, painel de métricas e exportação CSV. **O que não tem:** chat, anexo de currículo em PDF, e-mail automático, login de aluno, favoritos, sininho de notificações e controle numérico de vagas. Por quê: prazo e foco na estabilidade do fluxo central. |
| **1:50–3:30** | **Demonstração ao vivo** | Adryan (narra) + Bianca e Allan Maia (mostram o fluxo) | Seguir o roteiro da seção 3, sem sair do fluxo. **Adryan narra** cada passo enquanto **Bianca** opera o login, a publicação da vaga e a candidatura do estudante, e **Allan Maia** opera o painel, a exportação e a abertura do CSV. Adryan retoma o que a pesquisa mostrou (ex.: ao exportar, "foi isso que 75% dos professores pediram"). Quem não está falando acompanha a tela e o relógio. |
| **3:30–4:30** | Tecnologias, testes e limitações | Allan Gonçalves (Back-End 1) | **Tecnologias (~20s):** Java 21 com `HttpServer` nativo, PostgreSQL 16, Gson, Maven (um único `.jar`) e front-end em HTML, CSS e JavaScript puros; JUnit 5 para os testes. **Testes (~15s), só os tipos:** *fizemos* testes unitários (27, com JUnit 5, sem depender do banco) e testes manuais dos fluxos de ponta a ponta; *não fizemos* teste de usabilidade com estudantes e professores nem testes automatizados de integração com o banco. **Limitações (~25s), são duas:** (1) a pesquisa mede interesse e não uso real, e a interface não foi testada com o público; (2) só o professor tem login, o estudante se inscreve sem conta e por isso a identidade do candidato não é verificada. |
| **4:30–5:00** | Próximos passos e encerramento | Isabel (SM) | Fecha ligando as limitações aos próximos passos: **1)** teste de usabilidade com estudantes e professores; **2)** login e cadastro de aluno; cadastro de docentes com verificação e favoritos locais. Aprendizado: validar o problema antes de codar mudou o escopo(o que mudou?). Agradecer e abrir para perguntas. |

> **Regra de ouro:** a banca precisa ver o MVP funcionando. Nada de slides longos nem lista de funcionalidades que não serão demonstradas. A demonstração ocupa 1min40 dos 5min.
>
> **Atenção ao tempo:** o bloco de Allan Gonçalves tem três assuntos em 1 minuto. Se apertar, encurtar tecnologias, mas **nunca cortar as limitações**.

---

## 3. Roteiro da demonstração ao vivo (1:50–3:30)

Dados todos fictícios, vindos do `seed.sql`. Credenciais em [`credenciais-teste.md`](credenciais-teste.md). O servidor roda em `http://localhost:8080`.

**Divisão na demonstração:** **Adryan narra** (fala o que está acontecendo e conecta com a pesquisa); **Bianca** e **Allan Maia** alternam no teclado, mostrando o fluxo. Combinar a passagem do computador no ensaio, para não haver silêncio nem troca de lugar durante a fala.

| Tempo | Passo | Quem opera | Tela | O que mostrar e dizer (Adryan narra) |
| :-: | :-- | :-- | :-- | :-- |
| 0:00–0:15 | **1. Login do professor** | Bianca | `login.html` | Entrar com `marcelo.ribeiro@ucsal.br` / `ucsal123`. "A senha é conferida por hash SHA-256 e a sessão usa token Bearer." |
| 0:15–0:40 | **2. Publicar vaga** | Bianca | `painel.html` → `oportunidade.html` | **Nova Vaga**: preencher com o texto já copiado (título, tipo, eixo, prazo futuro) e publicar. "A vaga é gravada no PostgreSQL." |
| 0:40–1:10 | **3. Estudante filtra e se inscreve** | Bianca | `index.html` → `detalhe.html` | Em outra aba (já aberta), filtrar por eixo ou tipo, localizar a vaga recém-publicada e abrir o edital. Preencher o formulário de candidatura **com dados fictícios** e enviar. "Sem criar conta." |
| 1:10–1:40 | **4. Professor acompanha e exporta** | Allan Maia | `painel.html` → `inscritos.html` | Voltar ao painel: o contador de **inscritos** subiu. Abrir **Inscritos** e clicar em exportar. "Foi isso que 75% dos professores pediram." |
| 1:40–2:00 | **5. CSV aberto na planilha** | Allan Maia | Excel/LibreOffice | Abrir o CSV baixado (UTF-8 com BOM, separador vírgula; **testar antes** como o Excel ou o LibreOffice do equipamento abre o arquivo, porque no Excel em português o separador de lista costuma ser `;` e as colunas podem vir juntas): o inscrito recém-cadastrado aparece, com acentos corretos. "Gerado no servidor com Java Streams." |

Fechar a demonstração aqui. Não navegar por `sobre.html`, cadastro de professor ou outras telas.

### Antes de começar a demonstração (checklist de preparo)

- [ ] PostgreSQL ligado, banco `radar_oportunidades` com `schema.sql` e depois `seed.sql` carregados.
- [ ] `radar-oportunidades.jar` gerado a partir da **versão final** e rodando em `localhost:8080`.
- [ ] Duas abas abertas: `login.html` (professor) e `index.html` (mural do estudante).
- [ ] Texto da nova vaga e dados do estudante fictício prontos para copiar e colar (evitar digitar ao vivo).
- [ ] Planilha (Excel ou LibreOffice) já instalada e testada com um CSV de exemplo.
- [ ] Notificações desativadas, nenhuma informação pessoal visível na tela, zoom do navegador ajustado para a sala.
- [ ] Equipamento, rede, áudio e projetor testados antes da mostra.
- [ ] Vaga nova com **prazo no futuro** (o sistema bloqueia vaga aberta com prazo no passado).

---

## 4. Plano de contingência

O manual exige que a contingência exista, mas **não** como primeira opção.

1. **Banco ou servidor fora do ar:** o `README` descreve o reinício. O front-end tem dados locais de contingência, mas só para **visualização**; o fluxo real (publicar, inscrever, exportar) exige o PostgreSQL. Por isso, testar o banco no equipamento da mostra antes de subir ao palco.
2. **Falha ao publicar vaga na hora:** usar uma vaga já cadastrada do `seed.sql` (por exemplo, as do Prof. Marcelo Ribeiro) e seguir direto do passo 3.
3. **Falha no download do CSV:** mostrar o CSV de exemplo salvo previamente no desktop.
4. **Falha total:** passar à **gravação curta** do fluxo principal (arquivo guardado junto ao material da entrega) e dizer abertamente que é a gravação. Ela serve de apoio e não substitui o MVP executável.
5. **Atraso:** se o relógio apertar, cortar o passo 5 (abrir a planilha) e encerrar mostrando o download concluído. Nunca cortar a parte de limitações.

---

## 5. Limitações a declarar no pitch

No pitch, Allan Gonçalves declara as **duas limitações principais**: (1) a pesquisa mede interesse e não houve teste de usabilidade com o público; (2) só professores têm login. As demais ficam registradas abaixo para as perguntas da banca.

- A pesquisa (45 alunos e 8 professores) mede **interesse e necessidade**, não uso real. **Não houve teste de usabilidade com o público**; os 27 testes JUnit e os fluxos manuais foram feitos pela própria equipe.
- Apenas professores fazem login. Estudantes se inscrevem sem conta, e por isso a identidade do candidato não é verificada.
- Tokens de sessão ficam em memória: reiniciar o servidor encerra as sessões.
- O cadastro de novos professores valida o domínio `@ucsal.br` apenas no navegador e não cria conta no banco.
- Fora do escopo desta entrega: chat, anexo de currículo em PDF, e-mail automático, favoritos, sininho de notificações e controle numérico de vagas.
- Para rodar em outro computador é preciso instalar o PostgreSQL e executar `schema.sql` e `seed.sql`; o `.jar` não leva o banco.

---

## 7. Checklist do dia da mostra

- [ ] Chegar com antecedência e testar equipamento, rede, áudio e tela.
- [ ] Abrir previamente a solução, os dados de demonstração e o PDF do pitch.
- [ ] Desativar notificações e proteger informações pessoais no equipamento.
- [ ] Definir quem **inicia**, quem **demonstra**, quem **conclui** e quem **responde** a cada tipo de pergunta.
- [ ] Manter a contingência pronta, sem usá-la como primeira opção.
- [ ] Ensaiar com cronômetro: pitch em **até 5:00**, perguntas em **até 3:00**.
- [ ] Respeitar o tempo e encerrar com o próximo passo mais importante.
- [ ] Conferir que o repositório e o `.jar` correspondem à versão demonstrada.

---

## 8. Mapeamento com a rubrica do pitch

| Critério | Pts. | Como o roteiro atende |
| :-- | :-: | :-- |
| Clareza e narrativa | 8 | Problema → público → evidências → solução → valor, nesta ordem (seção 2). |
| Demonstração | 10 | 1min40 de fluxo ao vivo, com dados preparados e sem encenação (seção 3). |
| Decisões e respostas | 7 | Escopo justificado, limitações declaradas (seção 5) e perguntas ensaiadas (seção 6). |
| Tempo e coordenação | 5 | Tempos por bloco, falas distribuídas e ensaio cronometrado (seções 2 e 7). |
| Bônus POOA | +5 | Ver a tabela abaixo. O manual só dá bônus se o conceito estiver **visível na implementação** e a equipe souber **explicá-lo**; citar o nome não basta. |

### Conteúdos de POOA que o código realmente aplica

Conferido no código-fonte. Mostrar o trecho se a banca perguntar.

| Conceito | Onde está | O que a equipe deve saber explicar | Ressalva honesta |
| :-- | :-- | :-- | :-- |
| **Streams API** (o manual cita "Collections e Streams") | `CsvWriter.gerar` e `linha` (`Stream.concat`, `.map`, `.collect(Collectors.joining)`); `OportunidadeService.listar` (`.filter`, `.sorted`, `.collect`); `InteresseService.listarPorProfessor` (`.filter`, `.map`, `Collectors.toSet`) e `totalInscritos` (`.mapToInt`, `.sum`) | Por que um pipeline no lugar de `for` com `StringBuilder`; o que cada etapa recebe e devolve; como a lista nula vira `Stream.empty()`. | É o ponto mais forte: aparece em vários lugares e tem teste (`CsvWriterTest`, `OportunidadeTest`). |
| **SOLID: DIP** (inversão de dependência) | Interfaces `ProfessorRepository`, `OportunidadeRepository` e `InteresseRepository`, implementadas pelos DAOs; os Services recebem a interface no construtor. | Por que o Service não conhece o PostgreSQL. **Prova visível:** os testes JUnit trocam o DAO por repositórios em memória (`RepositorioEmMemoria`), e por isso rodam sem banco. | Aplicação **parcial**: os construtores sem argumento ainda fazem `new ProfessorDAO()`, `new InteresseDAO()` e `new OportunidadeDAO()`, e a ligação final é feita à mão no `Main`. Não há injeção por framework. |
| **SOLID: SRP** (responsabilidade única) | `HashUtil` (só hash) e `TokenManager` (só sessões), extraídos do `ProfessorService`, que delega a eles. | O que o `ProfessorService` fazia antes e por que foi separado. | O `ProfessorService` ainda mistura autenticação e consulta de professor; o ganho é nas duas classes extraídas. |

**Fora do bônus:** o `HttpServer` nativo é uma escolha de tecnologia (e uma boa justificativa para não usar framework), mas não é um dos conteúdos de POOA que o manual lista. O manual cita Servlets, não o `HttpServer` do JDK. Pode ser mencionado nas decisões do pitch, não como argumento de bônus. Concorrência, Virtual Threads, reflexão, anotações e padrões GoF **não** foram aplicados e não devem ser citados.
