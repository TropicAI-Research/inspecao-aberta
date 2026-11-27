# Inspeção Aberta

Prova de conceito (POC) com os dados públicos de condenação da inspeção federal (PGA-SIGSIF/MAPA) para suínos e aves, organizados em mapas interativos e em gráficos de barras.

**Acesse as páginas:**

- Suínos: https://tropicai-research.github.io/inspecao-aberta/
- Aves: https://tropicai-research.github.io/inspecao-aberta/aves.html

O seletor Suínos | Aves no cabeçalho alterna entre os dois mapas.

## O que a página mostra

- **Mapa:** estabelecimentos com SIF que abatem a espécie (suínos ou aves), posicionados pelo endereço do CNPJ na Receita Federal. O tamanho e a cor de cada ponto indicam a quantidade desviada no filtro atual. Clicando em um ponto, abre o detalhamento do estabelecimento.
- **Barras:** ocorrências por mês empilhadas por destino (condenado, reaproveitado, liberado e outros), os principais diagnósticos e os estados com mais ocorrências.
- **Filtros:** região, UF, busca por nome ou município, período, parte do animal, diagnóstico e destinos. Os filtros valem para o mapa, para as barras e para o relatório que pode ser baixado ou impresso.

Os dados cobrem de fevereiro de 2021 (início da consulta pública) a setembro de 2026. Em aves entram frango, galinha, galo, pato e peru. Os meses mais recentes ainda podem crescer, porque os lançamentos continuam chegando depois do fechamento do mês.

## Cuidados na leitura

- A quantidade se refere a partes ou carcaças afetadas lançadas no sistema. Uma mesma carcaça com mais de um diagnóstico pode ser contada mais de uma vez.
- A coluna "UF" do SIGSIF não foi usada para posicionar os pontos, porque a documentação oficial não deixa claro se ela indica o estado do estabelecimento ou a procedência dos animais.
- Foram retirados registros incompatíveis com a espécie, para que cada mapa mostre só diagnósticos e partes do corpo da própria espécie:
  - suínos: 93 registros com diagnósticos de aves, equinos, ovinos e pescado, e 22 com a parte "carcaça parcial (aves)";
  - aves: 92 registros com diagnósticos de outras espécies (arterite viral equina, pescado, lagomorfos, Brucella abortus, septicemia hemorrágica bovina e até peste suína africana lançadas em frango, galinha e peru) e 111 com partes de mamífero (quarto dianteiro e traseiro, paleta, vergalho, diafragma, lábios, orelha, útero, urina e pleura).
- Em aves, a quantidade mensal sobe de cerca de 40 milhões para cerca de 60 milhões entre meados de 2022 e o início de 2023. Ainda não foi verificado se isso vem de mais estabelecimentos lançando dados ou de mudança na forma de registro.

## Fontes de dados

- [PGA-SIGSIF: consulta pública de Condenação de Animais por Espécie](https://sistemas.agricultura.gov.br/pga_sigsif/pages/view/sigsif/condenacaoanimal/index.xhtml)
- [PGA-SIGSIF: consulta pública de Abate por Sexo e UF](https://sistemas.agricultura.gov.br/pga_sigsif/pages/view/sigsif/abatesexouf/indexAbateSexoPorUf.xhtml)
- [Portal de Dados Abertos do MAPA: conjunto PGA-SIGSIF](https://dados.agricultura.gov.br/dataset/servico-de-inspecao-federal-sif) (CSVs de condenação, abates, estabelecimentos e dicionários de dados)
- [IBGE/SIDRA: Pesquisa Trimestral do Abate de Animais, tabela 1093](https://sidra.ibge.gov.br/tabela/1093)
- Receita Federal (dados cadastrais públicos de CNPJ), usada para localizar os estabelecimentos

## Licença

MIT. Os dados são públicos e pertencem às respectivas fontes.
