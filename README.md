# HEMOPUR — Homeostasis First

**Autor do conceito:** Julio Cesar Campos Machado
**Versão do dossiê:** 3.0.0 — 31 de dezembro de 2026
**Site original:** https://hemopur-juliocamposmachado.bolt.host/

> ⚠️ **AVISO CIENTÍFICO E REGULATÓRIO — LEIA PRIMEIRO**
>
> O HEMOPUR é uma **proposta conceitual de pesquisa**. Não é um dispositivo médico,
> não é um tratamento, não tem eficácia comprovada, não foi testado em animais ou
> humanos, não possui registro na ANVISA nem em nenhuma agência, e **não deve ser
> usado em pessoas**. Conceito ≠ prova. Nenhum resultado experimental próprio é
> apresentado neste repositório, porque nenhum foi produzido até esta versão.
> O objetivo é organizar a hipótese de forma testável, honesta e segura para
> avaliação científica independente.

## A ideia, em uma frase

Investigar se um material adsorvente **seletivo**, contido em um circuito
extracorpóreo fechado (fora do corpo, como na hemoperfusão já conhecida na
medicina), consegue reconhecer e reter uma molécula-alvo específica do sangue
**sem remover o que é essencial** — preservando hemácias, leucócitos, plaquetas,
albumina, imunoglobulinas e fatores de coagulação.

Princípio: **preservar o que é essencial. Compreender antes de intervir.
Reconhecer antes de capturar. Investigar antes de afirmar. Validar antes de
considerar qualquer aplicação.**

## Por que isto não é "limpar todo o sangue de qualquer patologia"

A formulação original da ideia ("limpar todo o sangue") foi corrigida neste
dossiê, porque ela é médica e cientificamente incorreta:

1. Sangue não é um líquido sujo: é um tecido vivo. Remover substâncias de forma
   indiscriminada remove também nutrientes, hormônios, medicamentos, proteínas
   de defesa e fatores de coagulação.
2. A maioria das doenças não é causada por uma única molécula circulante
   removível. Infecções, cânceres, doenças genéticas e autoimunes não se
   "filtram".
3. Dispositivos reais de hemoadsorção já existem (ex.: adsorventes de citocinas,
   de endotoxina, de β2-microglobulina) e mesmo eles, com anos de estudo, têm
   benefício clínico controverso em vários cenários — remover um biomarcador do
   sangue não prova que o paciente melhora.

Por isso o HEMOPUR foi redesenhado como **pergunta de pesquisa estreita e
testável**, não como promessa terapêutica.

## Arquitetura

| Módulo | Função | Estado |
|---|---|---|
| **HEMOPUR CORE** | Base de conhecimento: componentes do sangue, biomarcadores, alvos, evidências, hipóteses, rastreabilidade | Conceitual |
| **HEMOPUR PREVENT** | Organizar e interpretar parâmetros laboratoriais ao longo do tempo (não diagnostica) | Conceitual |
| **HEMOPUR THERAPY** | Investigar reconhecimento e captura molecular seletiva extracorpórea | Hipótese |
| **HHC** (Homeostatic Control) | Modelo conceitual de equilíbrio biológico multidimensional | Modelo, não índice clínico |
| **HEMO-VALIDATION** | Escada de validação: bancada → hemocompatibilidade → pré-clínico → clínico (só com aprovação ética/regulatória) | Protocolo proposto |

## Primeiro alvo experimental (modelo metodológico)

**4-HNE (4-hidroxinonenal, C₉H₁₆O₂)** — aldeído reativo produto da peroxidação
lipídica, biomarcador de estresse oxidativo. Foi escolhido como **modelo para
testar seletividade** (identidade química definida, métodos analíticos
conhecidos), **não** porque remover 4-HNE seja um tratamento — isso não está
provado, e o 4-HNE também participa de sinalização fisiológica em baixas
concentrações.

Material hipotético: **HEMO-SORB-4HNE** — adsorvente polimérico funcionalizado
(candidato: polímero molecularmente impresso, MIP), imobilizado e contido em
cartucho extracorpóreo. Nunca injetado, nunca circulando livre no corpo.

## Estrutura deste repositório

- [`docs/01-dossie-cientifico.md`](docs/01-dossie-cientifico.md) — dossiê completo
- [`docs/02-revisao-literatura.md`](docs/02-revisao-literatura.md) — o que a ciência já sabe (hemoadsorção, 4-HNE, MIP)
- [`docs/03-arquitetura.md`](docs/03-arquitetura.md) — módulos e circuito extracorpóreo conceitual
- [`docs/04-protocolo-validacao.md`](docs/04-protocolo-validacao.md) — escada de validação com critérios de parada
- [`docs/05-riscos-seguranca.md`](docs/05-riscos-seguranca.md) — análise de riscos
- [`docs/06-regulacao-anvisa.md`](docs/06-regulacao-anvisa.md) — caminho regulatório no Brasil
- [`docs/07-roadmap.md`](docs/07-roadmap.md) — roadmap por fases com portões de decisão
- [`docs/08-referencias.md`](docs/08-referencias.md) — referências
- [`site/index.html`](site/index.html) — página de apresentação (GitHub Pages)

## Como contribuir / avaliar

O pedido a laboratórios e pesquisadores é **avaliação científica independente da
hipótese** — em especial: é experimentalmente viável reconhecer seletivamente o
4-HNE livre em matriz biológica complexa (plasma/sangue total), distinguindo-o de
formas ligadas a proteínas e de moléculas semelhantes, sem dano ao sangue?
Críticas fundamentadas são bem-vindas via Issues.

## Licença

Documentação sob CC BY 4.0 (atribuição a Julio Cesar Campos Machado).
Nenhuma parte deste material autoriza uso clínico.
