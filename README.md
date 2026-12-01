# Analisador Estatístico da Quina e Gerador de Palpites
[![Quality](https://github.com/JaibsonMatias/quina-estatistica-palpite/actions/workflows/quality.yml/badge.svg)](https://github.com/JaibsonMatias/quina-estatistica-palpite/actions/workflows/quality.yml)

![Status](https://img.shields.io/badge/status-projeto%20de%20estudo-6f42c1?style=flat-square)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)

Aplicação web estática para analisar um histórico de resultados da Quina e gerar combinações de números com base em diferentes estratégias.

> **Aviso importante:** os sorteios são independentes e aleatórios. As estatísticas não preveem resultados nem aumentam a probabilidade de ganhar. Use a ferramenta apenas para estudo e entretenimento e jogue com responsabilidade.

## Acesse o código

- [Repositório no GitHub](https://github.com/JaibsonMatias/quina-estatistica-palpite)
- [Resultados oficiais da Quina](https://loterias.caixa.gov.br/Paginas/Quina.aspx)

## Funcionalidades

- carregar resultados manualmente, um concurso por linha;
- validar linhas com cinco números únicos entre 1 e 80;
- calcular os números mais frequentes;
- identificar números menos frequentes;
- mostrar números mais atrasados no histórico informado;
- exibir a distribuição de números pares e ímpares;
- gerar palpites por frequência;
- gerar palpites misturando números quentes e atrasados;
- gerar uma combinação totalmente aleatória;
- carregar dados de exemplo para teste;
- limpar os dados e começar uma nova análise.

## Como usar

1. Abra o arquivo `index.html` no navegador; ou execute um servidor local:

```bash
python3 -m http.server 8000
```

2. Acesse `http://localhost:8000`.
3. Copie os resultados oficiais da Quina.
4. Cole os dados no campo de texto, com cinco números por linha:

```text
04,12,26,49,52
05,18,33,61,77
07,15,29,44,80
```

5. Clique em **Analisar Dados**.
6. Use uma das opções de geração de palpites.

## Tecnologias

- HTML5;
- CSS3;
- JavaScript puro, sem dependências externas para a lógica da aplicação.

## Observações técnicas

- Os dados são processados somente no navegador e não são enviados para um servidor.
- O histórico informado é mantido apenas na memória enquanto a página está aberta.
- Linhas inválidas são ignoradas durante a análise.
- O gerador aleatório usa `Math.random()` e não é um mecanismo de previsão.

## Autor

[Jaibson Bezerra Matias](https://github.com/JaibsonMatias)

## Contribuição

Consulte [`CONTRIBUTING.md`](CONTRIBUTING.md) para o padrão de commits e orientações de contribuição.
