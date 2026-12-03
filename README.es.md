[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# serp-dominant-type

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`serp-dominant-type` es una herramienta de línea de comandos gratuita y de código abierto que propone el tipo de página dominante en el top 10 orgánico de una búsqueda: servicio, post, guía larga, glosario, lista o comparativa, herramienta, directorio o marketplace, página local. Lee archivos JSON en el formato de Serper e imprime el informe en portugués de Brasil. El resultado es una propuesta que debe revisarse a mano.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Herramienta de línea de comandos que propone el tipo de página dominante en el top 10 orgánico de una búsqueda |
| Para quién es | Profesionales de SEO que deciden qué tipo de página crear para una búsqueda |
| Problema que resuelve | Cuando la mayor parte del top 10 es de un tipo de página, una página de otro tipo tiene pocas posibilidades en esa búsqueda |
| Qué verifica | Tipo de cada resultado por URL y título (servicio, post, guía larga, glosario, lista o comparativa, herramienta, directorio o marketplace, página local), franja de consenso |
| Entrada | Archivos JSON en el formato de Serper |
| Salida | Informe en la terminal por búsqueda, código de salida 2 cuando un archivo no se puede leer |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente, sobre archivos JSON ya guardados |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | Resultados orgánicos de Google |
| Limitaciones | Heurística sobre URL y título (una página de servicio dentro de `/blog/` se lee como post), así que confírmalo a mano |
| Licencia | MIT |
| Versión | v1.0.0 |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Qué verifica

Cada uno de los 10 resultados se clasifica por URL y título. Las franjas son una convención mía, sin fuente externa: 6 o más del mismo tipo es consenso, 4 o 5 es mixto, 3 o menos es fragmentado. Los resultados que no encajan en ningún tipo quedan como "n/d" y no se cuentan.

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/serp-dominant-type.git
cd serp-dominant-type
```

## Uso

```bash
python serp_dominant_type.py examples/serp-posts.json examples/serp-mista.json
```

Salida real sobre los archivos inventados de `examples/`:

```
serp-mista: serviço 3/10 (fragmentado) | serviço 3, post 2, glossário 1, lista ou comparativo 1
serp-posts: post 7/10 (consenso) | post 7, diretório ou marketplace 1, ferramenta 1 | n/d 1 (classificar à mão)
```

El código de salida es 2 cuando no se puede leer un archivo.

## Preguntas frecuentes

**¿Es realmente gratuito?**
Sí. Es de código abierto bajo la licencia MIT.

**¿Por qué usar el tipo dominante?**
Cuando la mayor parte del top 10 es un solo tipo de página, una página de otro tipo tiene pocas posibilidades en esa búsqueda. La herramienta muestra el tipo, y la decisión queda en sus manos.

## Limitaciones

La clasificación es una heurística sobre la URL y el título: una página de servicio dentro de una ruta `/blog/` se lee como post. Las listas de directorios y de ciudades brasileñas no son exhaustivas. Leer las páginas es la única verificación fiable, así que confirme a mano antes de decidir cualquier cosa.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é intenção de busca?](https://lucasferrazseo.com/glossario/intencao-de-busca/) (entrada del glosario de Lucas Ferraz SEO): los 5 tipos de intención de búsqueda, la diferencia con la palabra clave y qué página responde cada búsqueda.
- [O que é SERP?](https://lucasferrazseo.com/glossario/serp/) (entrada del glosario de Lucas Ferraz SEO): los elementos de la página de resultados de Google y lo que cambió con AI Overviews y AI Mode.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [serp-overlap](https://github.com/LucasFerrazSEO/serp-overlap): CLI que compara el top 10 de dos o más búsquedas para indicar si una sola página puede atenderlas.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Encuentra consultas de Google Search Console repartidas entre dos o más URL del sitio.
- [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report): CLI de densidad de palabras clave y n-gramas más frecuentes, ajustada al portugués de Brasil.
- [snippet-pixel-measure](https://github.com/LucasFerrazSEO/snippet-pixel-measure): CLI que estima el ancho del title y de la meta description en píxeles.

## Cómo contribuir

Los informes de errores y las sugerencias son bienvenidos en [GitHub Issues](https://github.com/LucasFerrazSEO/serp-dominant-type/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Vea [LICENSE](LICENSE).
