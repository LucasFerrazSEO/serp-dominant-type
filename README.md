**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# serp-dominant-type

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`serp-dominant-type` is a free, open source command-line tool that proposes the dominant page type in the organic top 10 of a search: service, post, long guide, glossary, list or comparison, tool, directory or marketplace, local page. It reads JSON files in the Serper format and prints the report in Brazilian Portuguese. The result is a proposal to be checked by hand.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the MIT license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

## At a glance

| | |
|---|---|
| What it is | Command-line tool that proposes the dominant page type in the organic top 10 of a search |
| Who it is for | SEO professionals deciding which type of page to create for a search |
| Problem it solves | When most of the top 10 is one type of page, a page of another type has little chance for that search |
| What it checks | Type of each result by URL and title (service, post, long guide, glossary, list or comparison, tool, directory or marketplace, local page), consensus band |
| Input | JSON files in the Serper format |
| Output | Terminal report per search, exit code 2 when a file cannot be read |
| Requirements | Python 3.9+, standard library only |
| Runs on | Locally, over JSON files already saved |
| Report language | Brazilian Portuguese |
| Related surfaces | Google organic results |
| Limitations | Heuristic over URL and title (a service page under `/blog/` is read as a post), so confirm by hand |
| License | MIT |
| Version | v1.0.0 |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| How to cite | `Cite this repository` (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [What it checks](#what-it-checks)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## What it checks

Each of the 10 results is classified by URL and title. The bands are my own convention, with no external source: 6 or more of the same type is consensus, 4 or 5 is mixed, 3 or fewer is fragmented. Results that fit no type stay as "n/d" and are not counted.

## Requirements

Python 3.9 or newer. Standard library only.

## Installation

```bash
git clone https://github.com/LucasFerrazSEO/serp-dominant-type.git
cd serp-dominant-type
```

## Usage

```bash
python serp_dominant_type.py examples/serp-posts.json examples/serp-mista.json
```

Real output on the invented files in `examples/`:

```
serp-mista: serviço 3/10 (fragmentado) | serviço 3, post 2, glossário 1, lista ou comparativo 1
serp-posts: post 7/10 (consenso) | post 7, diretório ou marketplace 1, ferramenta 1 | n/d 1 (classificar à mão)
```

The exit code is 2 when a file cannot be read.

## FAQ

**Is it really free?**
Yes. It is open source under the MIT license.

**Why use the dominant type?**
When most of the top 10 is one type of page, a page of another type has little chance for that search. The tool shows the type, and the decision stays with you.

## Limitations

The classification is a heuristic over URL and title: a service page inside a `/blog/` path is read as a post. The lists of directories and Brazilian cities are not exhaustive. Reading the pages is the only reliable check, so confirm by hand before deciding anything.

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [O que é intenção de busca?](https://lucasferrazseo.com/glossario/intencao-de-busca/) (glossary entry, Lucas Ferraz SEO): the five types of search intent, how it differs from a keyword and which page answers each search.
- [O que é SERP?](https://lucasferrazseo.com/glossario/serp/) (glossary entry, Lucas Ferraz SEO): the elements of the Google results page and what changed with AI Overviews and AI Mode.

## Related repositories

Other open source repositories by the same author:

- [serp-overlap](https://github.com/LucasFerrazSEO/serp-overlap): CLI that compares the top 10 of two or more searches to tell whether one page can serve them.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Finds Google Search Console queries split across two or more URLs of a site.
- [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report): CLI for keyword density and top n-grams, tuned for Brazilian Portuguese.
- [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure): CLI that estimates title and meta description width in pixels.

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/serp-dominant-type/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

MIT. See [LICENSE](LICENSE).
