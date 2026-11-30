# Contribuindo

Projeto pessoal de **estudo estatístico** de loterias brasileiras. O princípio
que orienta as decisões:

> Loterias são eventos aleatórios independentes. Nenhum sistema prevê
> resultados. O objetivo é analisar dados históricos com honestidade —
> inclusive quando a resposta honesta é "não há sinal".

Três regras:

1. **Nunca chame score de probabilidade.** Os modelos produzem um score de
   ordenação em `[0, 1]`, normalizado min-max. A probabilidade real de uma
   dezena sair é `NUMEROS_POR_SORTEIO / TOTAL_NUMEROS` e não muda.
2. **Docstring que afirma uma propriedade precisa medi-la** (com sorteios
   sintéticos uniformes, citando o número medido).
3. **Mudou a semântica de uma feature? Retreine os modelos.** Os `.joblib`
   continuam carregando e passam a receber colunas com outro significado.

## Ambiente

```bash
make instalar P=<projeto>   # cria <projeto>/venv e instala nucleo/ + projeto[dev]
make testar P=<projeto>     # pytest do projeto (sem P, roda os cinco)
make lint                   # ruff check . (o mesmo da CI)
```

Projetos: `lotofacil`, `quina`, `megasena`, `dia-de-sorte`, `super-sete`.
Lógica comum vai para `nucleo/src/loteria_nucleo/`. Mudanças entram no
[CHANGELOG.md](CHANGELOG.md), seção "Não publicado". Configuração dos painéis e
variáveis `DASHBOARD_*`: [docs/deploy.md](docs/deploy.md).
