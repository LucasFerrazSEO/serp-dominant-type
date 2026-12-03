[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# serp-dominant-type

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`serp-dominant-type` é uma ferramenta de linha de comando gratuita e de código aberto que propõe o tipo de página dominante no top 10 orgânico de uma busca: serviço, post, guia longo, glossário, lista ou comparativo, ferramenta, diretório ou marketplace, página local. Lê arquivos JSON no formato do Serper. O resultado é uma proposta para conferir à mão.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença MIT. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Ferramenta de linha de comando que propõe o tipo de página dominante no top 10 orgânico de uma busca |
| Para quem é | Profissionais de SEO que decidem qual tipo de página criar para uma busca |
| Problema que resolve | Quando a maior parte do top 10 é de um tipo de página, uma página de outro tipo tem pouca chance naquela busca |
| O que verifica | Tipo de cada resultado por URL e título (serviço, post, guia longo, glossário, lista ou comparativo, ferramenta, diretório ou marketplace, página local), faixa de consenso |
| Entrada | Arquivos JSON no formato do Serper |
| Saída | Relatório no terminal por busca, código de saída 2 quando um arquivo não pode ser lido |
| Requisitos | Python 3.9+, só biblioteca padrão |
| Onde roda | Localmente, sobre arquivos JSON já salvos |
| Idioma do relatório | Português do Brasil |
| Superfícies relacionadas | Resultados orgânicos do Google |
| Limitações | Heurística sobre URL e título (página de serviço dentro de `/blog/` é lida como post), então confirme à mão |
| Licença | MIT |
| Versão | v1.0.0 |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | `Cite this repository` (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [O que a ferramenta verifica](#o-que-a-ferramenta-verifica)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Uso](#uso)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## O que a ferramenta verifica

Cada um dos 10 resultados é classificado por URL e título. As faixas são convenção minha, sem fonte externa: 6 ou mais do mesmo tipo é consenso, 4 ou 5 é misto, 3 ou menos é fragmentado. Resultado que não encaixa em nenhum tipo fica como "n/d" e não entra na conta.

## Requisitos

Python 3.9 ou superior. Só biblioteca padrão.

## Instalação

```bash
git clone https://github.com/LucasFerrazSEO/serp-dominant-type.git
cd serp-dominant-type
```

## Uso

```bash
python serp_dominant_type.py examples/serp-posts.json examples/serp-mista.json
```

O código de saída é 2 quando um arquivo não pode ser lido. Os arquivos de `examples/` são inventados.

## Perguntas frequentes

**É gratuita mesmo?**
Sim. É código aberto sob a licença MIT.

**Por que usar o tipo dominante?**
Quando a maior parte do top 10 é de um tipo de página, uma página de outro tipo tem pouca chance naquela busca. A ferramenta mostra o tipo, e a decisão continua com você.

## Limitações

A classificação é uma heurística sobre URL e título: uma página de serviço dentro de um caminho `/blog/` é lida como post. As listas de diretórios e de cidades brasileiras não são exaustivas. Ler as páginas é a única conferência confiável, então confirme à mão antes de decidir qualquer coisa.

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [O que é intenção de busca?](https://lucasferrazseo.com/glossario/intencao-de-busca/) (verbete do glossário da Lucas Ferraz SEO): os 5 tipos de intenção de busca, a diferença para palavra-chave e qual página responde cada pesquisa.
- [O que é SERP?](https://lucasferrazseo.com/glossario/serp/) (verbete do glossário da Lucas Ferraz SEO): os elementos da página de resultados do Google e o que mudou com AI Overviews e AI Mode.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [serp-overlap](https://github.com/LucasFerrazSEO/serp-overlap): CLI que compara o top 10 de duas ou mais buscas para dizer se uma página atende todas.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Encontra consultas do Google Search Console divididas entre duas ou mais URLs do site.
- [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report): CLI de densidade de palavra-chave e n-gramas mais frequentes, ajustada para o português do Brasil.
- [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure): CLI que estima a largura do title e da meta description em pixels.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/serp-dominant-type/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja [LICENSE](LICENSE).
