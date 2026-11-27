# Professor: uma skill de ensino para o Claude

Transforma o Claude num **professor particular** que ensina qualquer assunto, de IA e marketing até uma tarefa
simples do dia a dia. Ele usa métodos de ensino com evidência científica e adapta o nível ao que você já sabe.

> Em vez de despejar informação, o Claude conversa em etapas curtas, faz você pensar, testa se você entendeu e
> registra o seu progresso para retomar depois.

## O que ele faz

- **Diagnostica seu nível** antes de ensinar (iniciante → especialista).
- **Monta uma trilha 80/20**: primeiro o que resolve a maior parte do uso real.
- **Explica um conceito por vez**: por que importa → analogia do seu mundo → ideia → exemplo resolvido.
- **Faz você praticar** com exercícios aplicados à sua realidade.
- **Testa o entendimento** com perguntas abertas, uma por vez, pela Taxonomia de Bloom. Ele nunca sugere a
  resposta: você pensa e escreve.
- **Só avança quando você domina** (cerca de 80% de acerto) e reexplica por outro caminho quando você erra.
- **Fixa no longo prazo** com revisão espaçada, intercalação e flashcards no fim de cada aula.
- **Registra seu progresso** em `~/Aprendizado/`, um arquivo por tema, para retomar de onde parou.

### Métodos usados
Diagnóstico prévio, princípio 80/20, teoria da carga cognitiva, exemplos resolvidos, andaimes (scaffolding), zona de
desenvolvimento proximal, analogias, dupla codificação, elaboração, técnica Feynman, prática de recuperação,
repetição espaçada, intercalação, dificuldades desejáveis, método socrático, feedback específico, aprendizagem para o
domínio e metacognição. A explicação de cada um está em `professor/references/metodos.md`, dentro do `professor.zip`.

## Como instalar

A skill está no arquivo **`professor.zip`**, aqui no repositório.

1. Clique em `professor.zip` e depois no botão de download (seta para baixo, no canto direito).
2. Instale conforme onde você usa o Claude:

### Claude Code
Descompacte o arquivo e mova a pasta `professor` para `~/.claude/skills/`. Pelo terminal:

```bash
cd ~/Downloads && unzip professor.zip -d ~/.claude/skills/
```

Abra uma nova sessão do Claude Code e digite `/professor` para testar.

### Claude.ai / app do Claude
Envie o `professor.zip` como está (não precisa descompactar) em **Configurações → Capacidades → Skills**. O nome do
menu pode variar conforme o plano e a versão do app.

## Como usar

```
/professor juros compostos
```

Você também pode só pedir: "me ensina…", "quero aprender…", "não entendi…", "me testa".

### Comandos durante a aula

| Você diz | O professor faz |
|---|---|
| `mais simples` | desce um nível: menos jargão, mais exemplos |
| `mais fundo` | sobe um nível: nuance, exceções, fontes |
| `me testa` | prova rápida de 5 perguntas, com nota |
| `exemplo` | mais um exemplo prático |
| `resumo` | resumo do que foi visto até aqui |
| `pular` | avança sem teste (e registra que pulou) |
| `prova final` | avaliação completa, com veredito de nível |

## Dica: faça o Claude saber seu nível em toda conversa

Adicione ao seu `~/.claude/CLAUDE.md`:

```markdown
## Meu nível de conhecimento
Meu progresso de estudo fica em `~/Aprendizado/` (`_indice.md` + um arquivo por tema).
Em toda conversa, leia `_indice.md` antes de responder. Se o assunto estiver lá, ajuste a explicação ao meu
nível: pule o básico onde já domino e reforce onde estou fraco.
```

Para usar outra pasta, troque `~/Aprendizado/` pelo caminho que preferir. A skill segue a pasta indicada no
CLAUDE.md.

## Estrutura (dentro do professor.zip)

```
professor/
├── SKILL.md                      # fluxo da aula e regras
└── references/
    ├── metodos.md                # cada método de ensino, por que funciona e quando usar
    ├── niveis.md                 # como adaptar linguagem, exemplos e perguntas por nível
    ├── tipos-de-pergunta.md      # modelos de pergunta pela Taxonomia de Bloom
    └── modelo-progresso.md       # modelo dos arquivos de progresso
```

## Licença

[MIT](LICENSE): use, adapte e compartilhe à vontade.
