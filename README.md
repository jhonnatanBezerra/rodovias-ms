# Rodovias interditadas em MS

Mapa interativo das rodovias federais e estaduais de Mato Grosso do Sul com interdições, restrições, liberações e rotas alternativas durante as chuvas.

**Acesse:** https://jhonnatanbezerra.github.io/rodovias-ms/

> Este mapa não é um canal oficial e a situação das estradas muda em horas. Antes de viajar, confirme com a **PRF (191)** ou com a **Polícia Militar Rodoviária (198)**, e não atravesse água na pista.

## O que o mapa mostra

- **Federais (BR):** os itens do boletim da PRF, com listras vermelhas nos trechos interditados, amarelas nos parciais e verdes nos liberados.
- **Estaduais (MS):** os avisos do BPMRv e da Agesul. Cada ponto informa a precisão da posição: ponte certa, medida pelo km, ponte provável ou só o trecho.
- **Desvios:** rotas alternativas passo a passo, marcadas como *desvio oficial*, *a confirmar* ou *passa com restrição*, e uma lista de trajetos sem alternativa informada.
- No topo aparecem a hora da última atualização do mapa e a data de cada fonte. Quando os dados passam de 12 horas, o mapa avisa.

## Como é atualizado

As informações vêm dos boletins oficiais divulgados pela imprensa de MS. A cada boletim novo, os dados são revisados e o mapa é atualizado à mão. Um desvio só é marcado como oficial quando é indicado pela PRF, pelo BPMRv, pela Agesul ou pela Defesa Civil.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | A página: interface, boletim da PRF (`PADRAO`), desvios (`ROTAS`), trajetos sem alternativa (`SEM`) e datas dos dados (`ATUALIZADO`, `HORA_MS`). |
| `geo.js` | Avisos das rodovias estaduais (`EST`) e a geometria do mapa: rodovias, rios, córregos, municípios, cidades e áreas urbanas. |
| `.nojekyll` | Faz o GitHub Pages servir os arquivos como estão. |

O site é estático e não precisa de build. Para ver localmente, abra o `index.html` no navegador, com internet (o Leaflet e a fonte vêm de CDN).

## Fontes e créditos

- Boletins da **PRF** (rodovias federais), do **BPMRv** e da **Agesul** (rodovias estaduais), divulgados por veículos como Correio do Estado, Campo Grande News, Dourados News, O Pantaneiro e A Crítica.
- Traçado das rodovias, pontes, rios e córregos: © [colaboradores do OpenStreetMap](https://www.openstreetmap.org/copyright), sob a licença ODbL.
- Posição dos km das BRs: dados abertos da PRF.
- Limites e áreas urbanas: Natural Earth e IBGE (áreas urbanas do Censo 2022, via geobr/Ipea).
- Mapa feito com [Leaflet](https://leafletjs.com).

Desenvolvido por **Jhonnatan Bezerra**.
