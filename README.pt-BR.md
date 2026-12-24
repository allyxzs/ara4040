# 👨‍👩‍👧 ARA 4040 · Planejador · Reunião de família

[![CI](https://github.com/allyxzs/ara4040/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4040/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara4040/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara4040/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara4040/)

## Sobre
Agent de celebração local-first e trilíngue para **Reunião de família** no papel de **Planejador**. Planeje tarefas, prazos, orçamento e contagem regressiva.

- 👨‍👩‍👧 Mural da árvore genealógica
- 👨‍👩‍👧 Lista do almoço compartilhado
- 👨‍👩‍👧 Fotos antigas
- 👨‍👩‍👧 Foto de grupo

## Print
![ARA 4040 screenshot](docs/screenshot.png)

## Demonstração
![ARA 4040 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas, sem rastreamento e sem envio de convites reais. Nomes de convidados nunca saem do aparelho. É uma ferramenta educativa de planejamento, não um serviço de reservas ou mensagens.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara4040.cr` with specs in `spec/ara4040_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
