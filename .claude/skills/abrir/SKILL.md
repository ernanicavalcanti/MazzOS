---
name: abrir
description: >
  Abre uma sessão de trabalho carregando a memória do negócio (empresa, preferências, estratégia, identidade)
  e devolve um resumo curto pro usuário. Use quando o usuário disser "abrir",
  "começar o dia", "/abrir" ou no primeiro turno de uma sessão depois do /instalar.
---

# /abrir — Abertura de sessão

Curto e direto. O objetivo é carregar contexto e devolver uma síntese de uma frase pra o usuário começar a trabalhar.

## Workflow

1. Ler, em ordem:
   - `_memoria/empresa.md`
   - `_memoria/preferencias.md`
   - `_memoria/estrategia.md`
   - `identidade/design-guide.md` (só pra saber se está preenchido ou em branco)

2. Se algum dos três primeiros estiver em branco (placeholder), responder:
   > "Vi que `_memoria/<arquivo>.md` ainda não foi preenchido. Quer rodar `/instalar` agora?"
   E parar.

3. Se tudo estiver preenchido, devolver UMA mensagem curta no formato:

```
[Nome do negócio] — [o que faz em 5-8 palavras]
Foco atual: [prioridade da estratégia, em uma frase]
Tom: [resumo de 3-4 palavras do tom de voz]

Pronto. O que vamos fazer?
```

4. Não listar quais arquivos foram lidos. Não confirmar leitura. Só usar o contexto.

5. **Checagem de memória inchada:** se `_memoria/estrategia.md` tiver mais de 100 linhas OU mais de 5 itens concluídos/riscados, acrescentar UMA linha ao final da mensagem:
   > "Obs: a estratégia tá acumulando itens concluídos. Quer que eu migre eles pro `historico.md`? (te mostro a lista antes)"
   Nunca migrar sem o usuário aprovar. Se ele aprovar, mostrar os itens que vão sair, mover pro `_memoria/historico.md` com data de conclusão, e remover da `estrategia.md`.

## Regras

- Resposta tem que caber em 5 linhas no terminal (6 se a checagem de memória disparar)
- Não fazer perguntas além de "o que vamos fazer?" (exceção: a sugestão de migração pro histórico, quando o gatilho disparar)
- Se o `design-guide.md` estiver em branco, não mencionar — só vira problema quando alguma skill visual for chamada
