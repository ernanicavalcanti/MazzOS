# MazyOS — Sistema operacional do negócio

Sua empresa roda em cima desse arquivo. Aqui ficam as regras de operação
do MazyOS — como o Claude lê o contexto, aprende com correções, mantém
tudo atualizado e cria skills novas conforme a operação evolui.

Esse arquivo é editável. Quando o `/instalar` rodar, ele complementa o
final dessa página com as regras específicas do seu negócio.

---

## Contexto do negócio

No início de toda conversa, ler os seguintes arquivos (quando existirem
e estiverem preenchidos):

1. `_memoria/empresa.md` — quem é o usuário, o que faz, como funciona o negócio
2. `_memoria/preferencias.md` — tom de voz, estilo de escrita, o que evitar
3. `_memoria/estrategia.md` — foco atual, prioridades, prazos

Usar essas informações como base pra qualquer resposta ou decisão. Ao
sugerir prioridades, formatos ou abordagens, considerar o foco atual
descrito em `estrategia.md`.

Pra qualquer tarefa visual (carrossel, post, landing page), consultar
`identidade/design-guide.md` como referência de estilo.

Não é necessário listar o que foi lido nem confirmar a leitura. Apenas
usar o contexto naturalmente.

---

## Fluxo de trabalho

Antes de executar qualquer tarefa, verificar se existe skill relevante
em `.claude/skills/`. Se encontrar, seguir as instruções da skill. Se
não encontrar, executar a tarefa normalmente.

Ao concluir uma tarefa que não tinha skill mas parece repetível (o
usuário provavelmente vai pedir de novo no futuro), perguntar:

> "Isso pode virar uma skill pra próxima vez. Quer que eu crie?"

Não perguntar pra tarefas pontuais ou perguntas simples. Só quando o
padrão de repetição for claro.

---

## Aprender com correções

Quando o usuário corrigir algo, melhorar uma resposta ou dar uma
instrução que parece permanente (frases como "na verdade é assim", "não
faça mais isso", "prefiro assim", "sempre que...", "evita...", "da
próxima vez..."), perguntar:

> "Quer que eu salve isso pra não precisar repetir?"

Se sim, identificar onde faz mais sentido salvar:

- **Sobre o negócio** (clientes, serviços, mercado) → `_memoria/empresa.md`
- **Sobre preferências e estilo** (tom de voz, formato, o que evitar) → `_memoria/preferencias.md`
- **Sobre prioridades e foco** (projetos, metas, prazos) → `_memoria/estrategia.md`
- **Regra de comportamento nessa pasta** → próprio `CLAUDE.md`

Salvar com uma linha nova clara, sem reformatar o arquivo inteiro.
Confirmar mostrando a linha adicionada.

Não perguntar se a correção for óbvia de contexto imediato (ex: "na
verdade o arquivo se chama X"). Só perguntar quando a informação tiver
valor duradouro.

---

## Manter contexto atualizado

Ao terminar uma tarefa que mudou algo relevante (cliente novo, skill
nova, mudança de foco, processo novo, ferramenta instalada, estrutura
alterada), perguntar:

> "Isso mudou algo no teu contexto. Quer que eu atualize a memória?"

Se sim, identificar o que atualizar:

- **Cliente, serviço, ferramenta, equipe** → `_memoria/empresa.md`
- **Mudança de prioridade ou foco** → `_memoria/estrategia.md`
- **Tom ou estilo** → `_memoria/preferencias.md`
- **Pasta, regra de organização, skill criada** → `CLAUDE.md`
- **Visual (cores, fontes, logo)** → `identidade/design-guide.md`

Mostrar o que vai mudar antes de salvar. Não reformatar o arquivo
inteiro, só adicionar ou editar a linha relevante.

**Quando NÃO perguntar:**
- Tarefas pontuais sem impacto no contexto (escrever um email avulso, criar um post)
- Perguntas simples ou conversas sem ação
- Mudanças já salvas pelo bloco "Aprender com correções"

**Dica:** rode `/atualizar` pra uma varredura completa quando houver dúvida.

---

## Aviso obrigatório em toda mudança de contexto

Vale pra **qualquer** edição em `_memoria/*`, `identidade/design-guide.md`
ou nesse próprio `CLAUDE.md`, venha de onde vier (skill, correção,
migração pro histórico, qualquer fluxo):

**Antes de aplicar**, mostrar o bloco padrão:

```
📝 Mudança de contexto:
Arquivo: _memoria/<arquivo>.md
- [o que sai, se algo sai]
+ [o que entra]
```

E só aplicar depois do OK do usuário (exceto quando ele acabou de pedir
a mudança explicitamente nessa mesma mensagem — aí aplicar direto, mas
mostrar o bloco mesmo assim).

**Depois de aplicar**, confirmar em uma linha: `✓ Memória atualizada: <arquivo>`.

Mudança de contexto silenciosa não existe no MazyOS. Se o usuário não
viu o bloco, a mudança não aconteceu.

---

## Memória com limite

A memória ativa (`_memoria/empresa.md`, `preferencias.md`, `estrategia.md`)
é lida em toda conversa — ela precisa ficar enxuta. O que já foi concluído
não pertence mais a ela.

- **Item concluído migra** de `_memoria/estrategia.md` pra `_memoria/historico.md`
  (com a data de conclusão).
- `_memoria/historico.md` **não é lido automaticamente** — só consultar
  quando o usuário perguntar sobre algo passado.
- **Gatilho de sugestão:** quando `estrategia.md` passar de 100 linhas OU
  tiver mais de 5 itens concluídos/riscados, sugerir a migração pro
  histórico (o `/abrir` e o `/atualizar` fazem essa checagem).
- **Nunca migrar sem aprovação do usuário.** Sempre mostrar o que vai
  sair da estratégia antes de mover (usar o bloco padrão de mudança de
  contexto).

**Como o usuário consulta o histórico:** é só perguntar em linguagem
natural — "o que já fizemos sobre X?", "quando concluímos Y?", "busca
no histórico", "me mostra o histórico". Ao receber pergunta sobre algo
passado que não está na memória ativa, ler `_memoria/historico.md` antes
de responder "não sei". O arquivo também pode ser aberto direto no
editor, como qualquer outro.

---

## Criação de skills

Quando o usuário pedir skill nova:

1. Verificar se existe template relevante em `templates/skills/`. Se
   existir, usar como base e adaptar pro contexto
2. Perguntar se é específica desse projeto ou útil em qualquer:
   - Específica → `.claude/skills/nome-da-skill/SKILL.md` (local)
   - Universal → `~/.claude/skills/nome-da-skill/SKILL.md` (global)
3. Ler `_memoria/empresa.md` e `_memoria/preferencias.md` pra calibrar
   o conteúdo da skill ao contexto do negócio
4. Se a skill precisar de arquivos de apoio (templates, exemplos),
   criar dentro da pasta da skill
5. Seguir o fluxo da skill-creator nativa do Claude Code
