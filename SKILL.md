---
name: nome-de-produto
description: Cria e valida nomes de produto a partir do contexto real do projeto. Lê o código e os textos do projeto para entender o que o produto faz, para quem é e como o público fala, gera 20 opções inventadas a partir do vocabulário do ramo e corta as que falham em INPI, domínio .com.br ou uso no mesmo ramo. Use quando o usuário pedir nome para produto, app, SaaS ou projeto ("sugere um nome", "como chamar isso", "naming", "rebatizar o produto", "preciso de uma marca"), mesmo sem dizer "nome de produto".
---

# Nome de produto

## 1. Entender o negócio lendo o projeto

Antes de sugerir qualquer nome, preencha estes três campos com o que o projeto mostra:

- **O que é:** 1 ou 2 frases sobre o que o produto faz.
- **Para quem:** quem compra e quem usa (podem ser pessoas diferentes).
- **Como o cliente fala do problema:** gírias e expressões do ramo
  (ex.: "abriu uma janela às 15h", "cabe eu amanhã?").

Onde procurar, nesta ordem:

1. README, instruções para agentes (`AGENTS.md`, `CLAUDE.md` etc.), `docs/`, cofres Obsidian e arquivos de planejamento
2. Manifesto (`package.json`, `pyproject.toml` etc.): descrição e palavras-chave
3. Textos de interface: telas, arquivos de i18n, mensagens, e-mails e templates de WhatsApp
4. Landing page, textos de marketing, FAQ
5. Seeds, fixtures e testes com dados realistas (costumam ter a fala real do cliente)
6. Modelos de dados e nomes de entidades (mostram o vocabulário do domínio)

O terceiro campo é o mais difícil de tirar do código. Se faltar material,
liste o que encontrou e peça exemplos ao usuário. Não invente gírias.

## 2. Confirmar antes de gerar

Mostre o resumo dos três campos, citando de onde veio cada informação, e pergunte
só o que o projeto não responde:

- Ramos para onde o produto pode crescer (regra 3)
- Nomes já descartados ou preferências
- Se o .app faz sentido

Só siga quando o usuário confirmar.

## 3. Regras do nome

1. Parta de uma palavra ou expressão que o público já usa no dia a dia do ramo
   e transforme ela num nome novo (como "janela" virou "Janelo"). Nome inventado
   é melhor que nome descritivo, porque dá para ser dono dele.
2. Curto (até 3 sílabas de preferência), fácil de falar num áudio de WhatsApp,
   sem acento, sem dúvida na hora de escrever.
3. Não pode amarrar num único nicho, se houver intenção de crescer para outros.
4. Nada de nome genérico de app ("Fácil", "Pro", "Smart", "Hub").

## 4. Gerar 20 opções

Para cada uma:

- **De onde vem:** a palavra ou expressão do ramo que deu origem
- **Bom:** o que tem de forte
- **Fraco:** o que tem de fraco (seja honesto)
- **Frase:** uma frase curta para usar junto do nome
  (ex.: "Janelo: a IA que preenche as janelas da sua agenda pelo WhatsApp")

## 5. Checar e cortar

Leia `references/checagens.md` e faça as três checagens para cada nome:

- Marca no INPI (busca por radical, nas classes do ramo)
- Domínio .com.br livre no registro.br (e .app, se fizer sentido)
- Ninguém usando o nome no mesmo ramo (busca na web)

Marque cada checagem como ✅ passou, ❌ reprovou ou ⚠️ não verificado.
Nunca marque ✅ sem ter visto o resultado de fato. Se você não tiver acesso à web,
ao terminal ou a um navegador, marque ⚠️ nas checagens que dependem deles.

## 6. Resultado final

- Tabela com os 20 nomes e as três checagens
- Lista dos que passaram nas três
- Sua escolha, com o motivo
- Se algum nome ficou com ⚠️, diga qual checagem falta e o link para o usuário conferir
