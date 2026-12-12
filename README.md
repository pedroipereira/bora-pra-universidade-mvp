# Bora pra Universidade · proposta de interface

Projeto prático da disciplina **Computadores e Sociedade** (Escola Politécnica, UFRJ, 2026), prof. Luiz Arthur.

**Equipe:** Pedro Igor Pereira Sousa Oliveira, Gabriel Gomes Sales Machado e Mizael Oliveira do Nascimento
**Parceiro:** Jonas Melo, criador do [Bora pra Universidade](https://boraprauniversidade.app)

O Bora pra Universidade reúne dados do Sisu, do MEC e das universidades para ajudar estudantes, principalmente de escola pública, a escolher um curso e a permanecer na universidade. O grupo trabalhou na **interface estruturada** do projeto. Diagnosticou o site, propôs mudanças em rodadas com o criador, construiu um protótipo navegável (MVP) e especificou as mudanças. O criador as levou ao site real, que foi ao ar em **12/12/2026**.

## Links

| O quê | Onde |
|---|---|
| Produto no ar (versão final) | https://boraprauniversidade.app · exemplo: [Engenharia de Computação e Informação na UFRJ](https://boraprauniversidade.app/cursos/83904) |
| Protótipo (MVP) do grupo | https://pedroipereira.github.io/bora-pra-universidade-mvp |
| Protótipo comparando com o site original | https://pedroipereira.github.io/bora-pra-universidade-mvp/?demo=1 |
| Apresentação | https://pedroipereira.github.io/bora-pra-universidade-mvp/apresentacao.html |
| Relatório (PDF) | https://pedroipereira.github.io/bora-pra-universidade-mvp/relatorio.pdf · também em [`relatorio/relatorio.pdf`](relatorio/relatorio.pdf) |

## Conteúdo do repositório

| Pasta | Conteúdo |
|---|---|
| [`site/`](site/) | O que está publicado no GitHub Pages: o protótipo (`index.html`), a apresentação (`apresentacao.html`), os prints (`img/`), a primeira proposta (`v1.html`), o diagnóstico do site original (`analise.html`) e o roteiro de fala (`roteiro.html`, `roteiro.pdf`) |
| [`relatorio/`](relatorio/) | O relatório final em PDF e o HTML de onde ele é gerado |
| [`docs/`](docs/) | [Guia rápido de uso](docs/GUIA-RAPIDO.md), [manual de evolução](docs/MANUAL-EVOLUCAO.md) e a [especificação](docs/ESPECIFICACAO.md) entregue ao criador |

## Código-fonte

- **Protótipo, apresentação e documentos:** este repositório.
- **Produto:** repositório do projeto Bora pra Universidade, mantido por Jonas Melo (privado). A integração da proposta está na issue nº 81 e nos pull requests nº 82 e nº 83, de 11 e 12/12/2026.

## Como rodar o protótipo

Não há etapa de compilação. Na pasta `site/`:

```bash
python3 -m http.server 8000
```

Depois, abra http://localhost:8000. Parâmetros úteis: `?demo=1` (comparação com o site original), `?embed=1` (versão usada dentro da apresentação) e `?vitrine=1` (demonstração sem gravar dados no navegador).

> No protótipo, o corte por modalidade, o histórico e os pesos dos cursos são **números de exemplo**. No produto, todos vêm do banco do projeto.

## Colaborações entre grupos

Não houve colaboração com outros grupos da disciplina. O trabalho foi feito em parceria com o criador do projeto.
