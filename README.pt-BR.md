# ⛑️ ARA 5603 · Guia · Primeiros Socorros Básicos

[![CI](https://github.com/allyxzs/ara5603/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5603/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5603/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5603/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5603/)

## Sobre
Agent local-first e trilíngue para **Primeiros Socorros Básicos** no papel de **Guia**. Registre momentos e monte a retrospectiva.

- ⛑️ Fundamentos de primeiros socorros básicos
- ⛑️ Plano semanal de primeiros socorros básicos
- ⛑️ Checklist de primeiros socorros básicos
- ⛑️ Notas de primeiros socorros básicos

## Print
![ARA 5603 screenshot](docs/screenshot.png)

## Demonstração
![ARA 5603 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Orientações gerais e educativas: não substitui serviços de emergência nem autoridades oficiais. Em emergência, ligue para o número de emergência local.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara5603.cr` with specs in `spec/ara5603_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
