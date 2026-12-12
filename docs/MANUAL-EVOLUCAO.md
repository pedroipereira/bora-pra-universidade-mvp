# Manual de evolução do produto

Para quem for evoluir o Bora pra Universidade, como o próprio grupo (convidado pelo criador a colaborar no código) ou uma futura turma. Resume o fluxo usado na integração do MVP (issue nº 81 e pull requests nº 82 e nº 83 do repositório do projeto).

## 1. Acesso e organização do código

O código do produto fica no repositório do projeto, mantido por Jonas Melo. O acesso é por convite. O repositório reúne o site (*webapp*) e o tratamento de dados (`etl/`). O trabalho segue o Git Flow: cada mudança nasce numa branch `feature/*` a partir da `develop`.

## 2. Do problema ao pull request

1. Descreva a mudança numa issue: intenção, metas, o que fica fora e o que seria falha mesmo funcionando (como na issue nº 81).
2. Implemente numa branch e abra um pull request. A Vercel gera um Preview com os dados reais.
3. Antes de pedir revisão, rode as verificações do projeto: `yarn lint`, `yarn typecheck` e `yarn test:ui`.
4. Revise no Preview, com e sem perfil, no celular (360 px) e no computador.
5. Depois da aprovação do Jonas, a mudança vai para produção num pull request de versão.

## 3. Dados

As páginas de cursos e instituições são estáticas. Elas leem um *release* de dados gerado pelos scripts de `etl/` e indicado pela variável `PORTAL_DATA_RELEASE`. Uma mudança que precise de dado novo exige atualizar o export, a validação do release e a versão do formato (`schemaVersion`).

## 4. Cuidados

- Nenhuma frase de previsão ("você passa", "você tem chance").
- Nunca somar, fazer média ou pegar o mínimo de notas de modalidades diferentes.
- Nota e cota do estudante nunca em URL, registro, estatística de uso ou cache compartilhado.
- Conteúdo importante para os buscadores não pode depender de JavaScript.
- Nunca colocar senhas ou credenciais no código.

## 5. O protótipo deste repositório

O protótipo (`site/index.html`) é um HTML único, sem compilação, publicado no GitHub Pages. Serve para testar ideias rápido, antes de abrir uma issue no projeto:

1. Na pasta `site/`, rode `python3 -m http.server 8000` e abra http://localhost:8000.
2. As cores e fontes estão nas variáveis CSS do início do arquivo, copiadas do site real.
3. Os dados de exemplo são constantes no início do script (modalidades e cortes, instituições, cursos da UFRJ, auxílios).
4. Cada tela é uma função JavaScript que devolve o HTML dela. O bloco final do script monta o "modo site": cabeçalho, menu, cadastro e salvamento no navegador.
5. Para publicar, faça commit e push na `main`: o GitHub Actions publica a pasta `site/` no GitHub Pages em poucos minutos.

O protótipo **não** deve ser copiado como código para o site real: o site usa outra estrutura e os dados do banco. O caminho é descrever a mudança (como em [`ESPECIFICACAO.md`](ESPECIFICACAO.md)) e implementá-la no repositório do projeto.
