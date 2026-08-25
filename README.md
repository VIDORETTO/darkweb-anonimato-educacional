# 🔒 Anonimato Digital: Análise de Casos da Deep Web

[![Licença](https://img.shields.io/badge/licença-CC%20BY--SA%204.0-lightgrey)](LICENSE)
[![Status](https://img.shields.io/badge/status-educacional-2563eb)](DISCLAIMER.md)
[![Casos](https://img.shields.io/badge/casos%20documentados-4-15803d)](data/casos-publicos.json)

> ⚠️ **Aviso importante:** este repositório é estritamente educacional e defensivo. Não oferece, endossa ou facilita mercados ilegais, evasão de investigação, lavagem de dinheiro, invasão de sistemas ou qualquer outra atividade ilícita.

## Sobre

Este projeto organiza uma análise histórica de tecnologias de privacidade, limites de anonimato digital e casos públicos já encerrados relacionados a mercados ilícitos na dark web. O foco está em cibersegurança, OSINT, preservação de evidências, ética e prevenção.

A distinção entre privacidade legítima e abuso é central: Tor, criptografia e outras tecnologias têm usos importantes para jornalistas, ativistas, pesquisadores e pessoas que precisam reduzir vigilância indevida, mas nenhuma ferramenta elimina riscos, responsabilidades ou a necessidade de respeitar a lei.

## Objetivos

- explicar conceitos sem transformar o material em manual operacional;
- comparar o que tecnologias de privacidade protegem e o que deixam exposto;
- analisar casos históricos a partir de fontes públicas e verificáveis;
- identificar padrões úteis para defesa, investigação responsável e educação;
- registrar incertezas, limites metodológicos e mudanças nas fontes.

## Limites editoriais

Este repositório não contém:

- links para serviços ilícitos ativos ou endereços onion operacionais;
- instruções passo a passo para ocultar identidade, localização ou transações;
- recomendações de provedores, carteiras, mixers ou infraestrutura para atividades ilegais;
- dados pessoais não necessários, credenciais, doxxing ou material de exploração;
- alegações não verificadas apresentadas como fatos.

Leia o [aviso legal e ético](DISCLAIMER.md) antes de usar o material.

## Guia principal

Para uma visão consolidada, consulte o [Guia geral](docs/00-guia-geral.md), com conceitos, exemplos seguros, metodologia, casos, referências e roteiro de estudo.

## Navegação

1. [Guia geral](docs/00-guia-geral.md)
2. [Introdução](docs/01-introducao.md)
3. [Tecnologias de anonimato](docs/02-tecnologias-de-anonimato.md)
4. [OPSEC em contexto defensivo](docs/03-opsec-e-praticas.md)
5. [Casos históricos](docs/04-casos-historicos.md)
6. [Onde os controles falharam](docs/05-onde-falharam.md)
7. [Implicações éticas e legais](docs/06-implicacoes-eticas.md)
8. [Referências](docs/07-referencias.md)
9. [Metodologia e limitações](docs/08-metodologia-e-limitacoes.md)
10. [Glossário](docs/glossario.md)

## Casos documentados

| Caso | Período | Foco defensivo | Fonte principal |
|---|---:|---|---|
| Silk Road | 2011–2013 | limites de anonimato e evidências públicas | [DOJ](https://www.justice.gov/usao-sdny/pr/ross-ulbricht-aka-dread-pirate-roberts-sentenced-manhattan-federal-court-life-prison) |
| AlphaBay | 2014–2017 | investigação multijurisdicional e centralização | [DOJ](https://www.justice.gov/archives/opa/pr/alphabay-largest-online-dark-market-shut-down) |
| Hansa Market | 2013–2017 | infiltração autorizada e cooperação internacional | [Europol](https://www.europol.europa.eu/media-press/newsroom/news/massive-blow-criminal-dark-web-activities-after-globally-coordinated-operation) |
| Wall Street Market | 2016–2019 | infraestrutura, administração e rastros financeiros | [DOJ](https://www.justice.gov/archives/opa/pr/three-germans-who-allegedly-operated-dark-web-marketplace-over-1-million-users-face-us) |

* O índice não fixa o ano de início do Hansa; a fonte principal documenta sua tomada e encerramento em 2017.\n\nOs dados estruturados estão em [data/casos-publicos.json](data/casos-publicos.json). Eles são um índice editorial, não uma base de inteligência operacional.

## Modelo de análise

```mermaid
flowchart TD
    A["Pergunta defensiva"] --> B["Fonte pública verificável"]
    B --> C["Tecnologia e contexto"]
    C --> D["Superfícies observáveis"]
    D --> E["Lição para prevenção"]
```

O diagrama completo está em [assets/diagrams/fluxo-anonimato.mmd](assets/diagrams/fluxo-anonimato.mmd).

## Critério de atualização

Cada caso deve ser sustentado por fonte primária ou por referência acadêmica identificável. Quando houver conflito, o texto separa fato documentado, interpretação analítica e incerteza. Consulte a [metodologia](docs/08-metodologia-e-limitacoes.md) para saber como propor atualizações.

## Como contribuir

Correções factuais, referências, melhorias de acessibilidade e traduções são bem-vindas. Leia [CONTRIBUTING.md](CONTRIBUTING.md), o [código de conduta](CODE_OF_CONDUCT.md) e as regras de segurança antes de abrir uma contribuição.

## Licença

O conteúdo é disponibilizado sob [CC BY-SA 4.0](LICENSE). Ao reutilizar ou adaptar, mantenha a atribuição e compartilhe a adaptação sob a mesma licença.
