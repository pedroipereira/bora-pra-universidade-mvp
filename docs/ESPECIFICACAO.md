# Especificação do MVP · para implementar no site

Escrita pelo grupo (Pedro, Gabriel e Mizael) a partir dos retornos do Jonas em 20/11, 21/11 e 23/11/2026. A referência visual e de comportamento é `prototipo/versao-final.html` (também publicado em https://bora-mvp-proposta.vercel.app).

## Como usar este pacote para juntar ao projeto

1. **Uma branch a partir da `main`**, com um commit por tela, na ordem sugerida abaixo. Isso deixa o PR fácil de revisar, e o Preview da Vercel mostra cada tela ligada aos dados reais.
2. **Reaproveitar o que já existe no site:** componentes, tokens de cor, cabeçalho, menu, modo escuro, login e perfil. O protótipo copia o visual do site para ficar parecido, mas **não deve ser copiado como código**. É um HTML único, com dados escritos à mão.
3. **Os nomes de arquivo** citados (`CursoDetail.tsx`, `IesIndex.tsx`, `portal-catalog.ts` etc.) vêm da leitura do repositório em novembro de 2026. Confirme se ainda existem antes de editar.
4. **Sem dependências novas.** Tudo o que o MVP mostra cabe nos componentes e na stack atuais.
5. **No fim**, conferir os "Critérios para considerar pronto", no fim deste documento, no Preview e em um celular de 360px.

## Princípios (valem para todas as telas)

1. **Acesso antes de permanência.** Nota de corte e cota vêm primeiro. Bolsas e auxílios ficam depois, com página própria.
2. **Dados claros e simples.** Nenhuma sigla solta: todo índice vai por extenso, com o ano e uma frase curta. Quando faltar um dado, escrever "não disponível" em vez de esconder ou inventar.
3. **Selecionar o que importa e evitar poluição.** Mostrar a modalidade do aluno, não todas.
4. **Sem previsão.** Nada de "você passa", "você tem chance" ou nota projetada. Mostrar a série histórica e deixar o aluno interpretar.

## Ordem sugerida

1. Perfil (cota + notas do ENEM), porque as outras telas dependem dele
2. Ficha do curso
3. Lista de instituições (ordenação, a mudança mais simples)
4. Página da instituição
5. Lista de cursos
6. Página de bolsas e auxílios

---

## 1. Perfil: "Minha cota" · `profile/wizard/StepQuotas.tsx`

**Hoje:** o questionário já calcula em quais modalidades a pessoa concorre, mas o resultado só vai para o chat. A ficha e a lista não usam. O cadastro não guarda a nota do ENEM.

**MVP:**
- As perguntas de sim ou não continuam (escola pública, renda até 1 salário mínimo por pessoa, PPI, quilombola, PcD). O resultado aparece na hora: em quais modalidades a pessoa pode concorrer.
- Notas do ENEM **por edição** (até 3 edições aceitas pelo Sisu), em campos de digitar, com as 5 áreas. Não usar botões de +5.
- O resultado do perfil passa a valer para o site inteiro (ficha, lista de cursos, instituição e auxílios).
- O botão final leva à ficha do curso já na modalidade certa.

## 2. Ficha do curso · `CursoDetail.tsx`, `portal-copy.ts`

**Hoje:** "697,0, na modalidade de menor corte" não diz qual modalidade é. A linha "menor corte entre cotas" muda de grupo a cada ano. A tabela usa 4 grupos antigos, mas desde 2024 o Sisu tem 9 modalidades. Quatro siglas do MEC aparecem em linhas sobrepostas. "Área CINE" e "UF" são termos técnicos.

**MVP:**
- **Resumo do topo:** fala do curso (o que forma e onde fica, inclusive se a instituição oferece o mesmo curso em outro campus). Não repete a nota.
- **Card "Qual é a sua nota de corte?":**
  - **Com cadastro:** mostra a nota do aluno ao lado do corte **da modalidade dele**. **Sem comparação com a ampla**, salvo quando a ampla é a modalidade dele.
  - **Nota do aluno:** é a **média ponderada com os pesos do curso**, na **melhor das edições do ENEM** cadastradas. Isso responde à pergunta do Jonas de 20/11. Um "Como calculamos" mostra os pesos e a conta por edição. A ferramenta de média ponderada do MCP já faz esse cálculo.
  - **Sem cadastro:** mostra os cortes sem comparação. A modalidade começa na ampla e pode ser trocada, e há um convite para cadastrar as notas.
- **Gráfico:** histórico do corte (Sisu 2019–2025) **só na modalidade do aluno**, com a linha da nota dele. O corte mais recente fica escrito no gráfico. Os outros anos aparecem ao tocar no ponto.
- **Seleção da modalidade:** é possível trocar a modalidade que se quer ver.
- **Avaliação do MEC:** CPC, ENADE, IDD e CC por extenso. O ENADE é descrito como prova **dos concluintes** (calouros não fazem mais). A ordem é fixa, com "não disponível" quando falta. Sair de "poucos cursos tiram 5" e entrar a **contagem real** de cursos da área em cada nota, calculada na base.
- **De onde vem o corte** (multi-corte do Jonas): indicar se o número é do último convocado, do último matriculado ou da chamada regular.

## 3. Lista de instituições · `IesIndex.tsx`, `queryInstituicoes` em `portal-catalog.ts`

**Hoje:** a lista sai em ordem alfabética, sem ordenação. Na primeira página, 9 das 20 instituições não têm curso de graduação. São 78 das 367 com zero cursos, misturadas às outras. IGC e CI aparecem só como sigla e número.

**MVP:**
- **Ordenar por número de cursos** por padrão (aprovado pelo Jonas: "Perfeito!"). Também permitir ordenar por nota do MEC ou por nome.
- Esconder as instituições sem curso de graduação, com a opção de mostrar.
- Nota do MEC com palavra ("5 · Excelente") e dizendo qual índice é. Sem IGC, usar o CI.
- **Atenção:** contar cursos favorece quem tem muitos polos (a UEA tem 591, a USP 247). Ordenar por número de alunos (matrículas do Censo) seria mais justo, se o dado estiver disponível.

## 4. Página da instituição · `IesDetail.tsx`

**Hoje:** duas siglas lado a lado, e o CI 5 da UFRJ é de uma visita de 2011 sem que a tela diga. "Integral (sem…" fica cortado no celular. Medicina aparece duas vezes (Fundão e Macaé) sem dizer o campus. A tabela de auxílios tem 164 linhas e ocupa a maior parte da página. O "corte médio" junta todos os cursos.

**MVP:**
- **Acesso primeiro:** o Sisu na modalidade do aluno. Sai o corte médio.
- **Lista de cursos redesenhada:** cada curso mostra o campus e o corte na cota do aluno.
- **Campus com regra condicional**, como o Jonas pediu: instituição grande ganha **filtro por campus**, e instituição pequena (até 3 campi) mostra **o campus em cada curso**.
- **Avaliadores da instituição:** IGC e CI por extenso, com o ano.
- **Professores:** "Integral com dedicação exclusiva" escrito por extenso.
- **Bolsas:** viram um resumo de 3 itens, com link para a página própria (item 6).
- Link para o mapa já filtrado: `/mapa?q=<SIGLA>`.

## 5. Lista de cursos · `CursosIndex.tsx`, `Curso.notaCorte`

**Hoje:** a "nota de corte" da lista é a menor entre todas as cotas, sem aviso, e compara coisas diferentes entre cursos. "CC" aparece sem explicação.

**MVP:**
- Cada curso mostra o **corte da cota do aluno** e a **nota dele com os pesos daquele curso**.
- Um selo diz se a nota fica acima do corte ou quantos pontos faltam. É fato passado, não previsão.
- A modalidade se troca no topo e vale para a lista inteira.
- **Sem cadastro:** só o corte da modalidade escolhida, mais um convite para cadastrar as notas.

## 6. Bolsas e auxílios (página nova)

- Agrupar os registros: os 164 da UFRJ viram 16 grupos ("Auxílio permanência" junta 19 registros, por exemplo).
- Ativos em cima. Encerrados e antigos ficam recolhidos embaixo.
- Filtro "Para o meu perfil", que usa as respostas de cota e renda, e filtro de campus.
- Para a equipe, não para o aluno: vale registrar quantos registros têm problema (sem ano, sem valor, nomes repetidos). Isso ajuda a limpar a base, mas não deve aparecer na página.

## Comportamentos que o protótipo já mostra

- **Sem cadastro → com cadastro.** Quem não tem perfil vê os cortes sem comparação, com a modalidade escolhível e um convite ("Responder 5 perguntas e cadastrar as notas"). Ao salvar o perfil, todas as telas passam para a modalidade e a nota da pessoa. No site, isso usa o login e o perfil que já existem. No protótipo, fica só no navegador.
- **Validação do perfil.** Só salva com a pergunta de escola pública respondida e as 5 notas de pelo menos uma edição. Quando falta algo, diz exatamente o quê.
- **Busca que filtra enquanto digita**, nas instituições e nos cursos de uma instituição.
- **Ligação com as outras frentes:** na ficha do curso, um cartão "Ficou com dúvida sobre este curso?" leva ao chat. Na lista de instituições e na página da instituição, links para o mapa (`/mapa?q=<SIGLA>`).

## O que NÃO levar do protótipo

- O cabeçalho, o menu e o modo escuro: o site já tem os seus. O protótipo só os imita.
- Os números: corte por cota, histórico, pesos, nota do aluno, resumo do curso e "vagas na sua modalidade (estimativa)". Tudo isso vem do banco (veja a tabela abaixo).
- O aviso "A ficha deste curso ainda não está disponível": no site, todo curso e toda instituição têm página.
- O rodapé "versão de demonstração com números de exemplo".
- Os modos `?demo=1` e `?embed=1` e os botões "Simular…": são só para a apresentação.

## Ideias para a integração (se couber no PR)

- **Chat com contexto:** o botão do chat na ficha do curso abre a conversa já com o curso e a modalidade da pessoa, aproveitando o perfil que o chat já usa.
- **Mapa com filtro por nota:** quando as três camadas de nota estiverem prontas, o mapa mostra onde a nota da pessoa, com os pesos de cada curso, alcançou o corte da modalidade dela.

---

## Dados que o protótipo inventou e que devem vir do banco

| No protótipo | Fonte real |
|---|---|
| Corte por modalidade e histórico de 7 edições | Notas do Sisu por curso, modalidade e edição, usando a melhor nota disponível (último convocado, depois último matriculado, depois chamada regular) |
| Pesos de cada curso | Oferta do Sisu (pesos e notas mínimas por curso e edição) |
| Modalidades do aluno | Classificação das cotas (mais de 1.000 textos padronizados) |
| Resumo do curso | Descrição do curso |
| Contagem de cursos por nota do MEC | Calculada na base |

## Critérios para considerar pronto

- [ ] Com perfil preenchido, a ficha mostra a nota ponderada do aluno e o corte da modalidade dele, sem a ampla.
- [ ] Sem cadastro, a ficha e a lista mostram cortes sem comparação, com a modalidade escolhível.
- [ ] O gráfico mostra só a modalidade do aluno e escreve o corte mais recente.
- [ ] Nenhuma sigla do MEC sem explicação. "Não disponível" quando faltar.
- [ ] Lista de instituições ordenada por número de cursos, sem as que têm zero cursos.
- [ ] Na instituição: filtro por campus nas grandes e campus no curso nas pequenas.
- [ ] Bolsas em página própria, agrupadas, com as ativas primeiro.
- [ ] Funciona bem em celular de 360px de largura.
- [ ] Nenhuma frase de previsão ("você passa", "você tem chance").

## Perguntas em aberto

- Dá para trazer as matrículas do Censo por instituição? Elas tornariam a ordenação mais justa do que o número de cursos.
- O selo "de onde vem o corte" (último convocado, último matriculado, chamada regular) já pode entrar, ou só depois da limpeza da base?
- O resumo do curso pode vir da descrição que já existe no e-MEC, ou precisa ser escrito?
