# Curador de Guarda-Roupa Cápsula · ARA 4884

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4884/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4884/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Guarda-Roupa Cápsula logo">

**Curador de guarda-roupa cápsula com seleção comentada, critérios, rankings pessoais e recomendações locais.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Curador de guarda-roupa cápsula com seleção comentada, critérios, rankings pessoais e recomendações locais. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Classifique pelo guarda-roupa que você realmente tem: tecido à mão, minutos e medidas corporais neste aparelho vencem qualquer top dez global.
- Cápsula é paleta mais proporções: escolha dois neutros, um destaque, e confira se cada parte de cima funciona com pelo menos três de baixo antes de ficar.
- Progresso é informação, não pressão: uma semana de costura mais lenta é dado para o plano, e o descanso de mãos e olhos vem antes da pressa para a prova.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seu guarda-roupa, suas medidas corporais ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:48840> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a classificar (peças do guarda-roupa cápsula)** = `42.0`
- **Já classificados** = `10.5`
- **Classificados por semana** = `2.0`
- **Semanas de curadoria** = `7.0`

Saídas:

- **Falta classificar**: `31.5`
- **Necessário por semana**: `4.5`
- **Projeção de classificados**: `24.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4884 demo
Capsule Wardrobe Curator
{"agent": "ara4884", "name": "Capsule Wardrobe Curator", "inputs": [42.0, 10.5, 2.0, 7.0], "result": [31.5, 4.5, 24.5, 25.0]}
$ ./bin/ara4884 calculate 42.0 10.5 2.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4884","port":48840}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seu guarda-roupa e suas medidas corporais nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho, e medidas corporais ficam só neste aparelho. Respeite direitos autorais de moldes e desenhos; use moldes comerciais sob a licença deles. Cápsula é paleta mais proporções: escolha dois neutros, um destaque, e confira se cada parte de cima funciona com pelo menos três de baixo antes de ficar.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (48xx · Moda, Têxtil & Vestuário).
