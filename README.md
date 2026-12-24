# nome-de-produto

Skill para agentes de IA que **cria e valida nomes de produto** a partir do contexto real do
projeto. É de uso geral: funciona em qualquer agente ou ferramenta que carregue skills, não
apenas no Claude Code.

Em vez de pedir que você descreva o negócio num formulário, a skill lê o projeto para entender o
que o produto faz, para quem é e como o público fala. Depois sugere nomes inventados a partir desse
vocabulário e corta os que falham nas checagens.

## O que a skill faz

1. **Lê o projeto:** README, documentação, textos de interface, landing page, dados de exemplo e
   nomes de entidades.
2. **Confirma com você:** mostra o que entendeu e pergunta só o que o projeto não responde.
3. **Gera 20 opções:** cada uma com a origem, o ponto forte, o ponto fraco e uma frase de apoio.
4. **Checa cada nome:** marca no INPI, domínio `.com.br` (e `.app`, se fizer sentido) e uso do nome
   no mesmo ramo.
5. **Recomenda:** mostra quais passaram nas três checagens e qual escolheria, com o motivo.

## Regras do nome

- Parte de uma palavra ou expressão que o público já usa e a transforma em nome novo
  (como "janela" virou "Janelo").
- Curto, fácil de falar num áudio de WhatsApp, sem acento e sem dúvida na hora de escrever.
- Não amarra o produto a um único nicho, se houver intenção de crescer.
- Nada de nome genérico de app ("Fácil", "Pro", "Smart", "Hub").

## Instalação

A skill segue o formato comum de skills: uma pasta com `SKILL.md` (frontmatter `name` e
`description` + instruções) e arquivos de apoio em `references/`.

Clone o repositório na pasta de skills da sua ferramenta:

```bash
git clone https://github.com/cleutoneduardo/nome-de-produto.git <pasta-de-skills>/nome-de-produto
```

Alguns exemplos de `<pasta-de-skills>`: `~/.claude/skills`, `~/.agents/skills`, `~/.codex/skills`,
ou a pasta de skills do próprio projeto. Consulte a documentação da sua ferramenta.

Se a sua ferramenta não suporta skills, você ainda pode usar o conteúdo de `SKILL.md` como
instrução de sistema ou regra do projeto, junto com `references/checagens.md`.

## Como usar

Abra o agente dentro do projeto e peça em linguagem natural, por exemplo:

- "sugere um nome pra esse produto"
- "como eu poderia chamar esse app?"
- "quero rebatizar o produto"

## O que o agente precisa ter

- **Leitura de arquivos**, para entender o projeto.
- **Acesso à web ou ao terminal**, para consultar domínios e buscar o uso do nome.
- **Navegador**, para a busca de marcas no INPI.

Sem algum desses acessos, a checagem correspondente sai como ⚠️ "não verificado", e nunca como
aprovada. O resultado é uma triagem e não substitui a análise de um profissional de marcas antes do
registro.

## Arquivos

```
nome-de-produto/
├── SKILL.md              # instruções da skill
└── references/
    └── checagens.md      # passo a passo de INPI, domínio e uso no ramo
```
