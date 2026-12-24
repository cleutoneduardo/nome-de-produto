# Checagens de nome

Faça as três checagens para cada um dos 20 nomes. Comece pelo domínio, que é a
mais rápida e já elimina boa parte das opções. Registre o resultado de cada uma
como ✅ passou, ❌ reprovou ou ⚠️ não verificado.

## 1. Domínio (registro.br e .app)

### .com.br

Consulte o RDAP do registro.br, que dispensa navegador (qualquer cliente HTTP serve):

```bash
curl -s -o /dev/null -w "%{http_code}" https://rdap.registro.br/domain/<nome>.com.br
```

- `404`: sem registro, domínio livre → ✅
- `200`: já registrado → ❌ (vale olhar o JSON para ver se está ativo ou
  só estacionado e citar isso no "fraco")
- Qualquer outra resposta ou erro de rede → ⚠️, com o link
  `https://registro.br/` para o usuário conferir

### .app (só se o usuário disse que faz sentido)

```bash
curl -s -L -o /dev/null -w "%{http_code}" https://rdap.org/domain/<nome>.app
```

O rdap.org redireciona para o registro responsável. Mesma leitura: 404 livre,
200 registrado.

## 2. Marca no INPI

### Definir as classes

Escolha as classes da Classificação de Nice pelo ramo do produto. Referências comuns:

- **9:** software baixável, aplicativos
- **42:** software como serviço (SaaS), desenvolvimento de software
- **35:** gestão de negócios, publicidade, marketplaces
- **38:** telecomunicações, mensageria
- **41:** educação, treinamento
- **44:** serviços médicos, de saúde, estética

Um SaaS costuma precisar de 9 e 42, mais a classe da atividade do cliente quando
o produto presta o serviço em si. Diga ao usuário quais classes usou e por quê.

### Fazer a busca

1. Com a ferramenta de navegador que você tiver, abra a busca de marcas do INPI
   (`https://busca.inpi.gov.br/pePI/`), entrando sem login, se essa opção existir.
2. Em Marcas, faça a pesquisa por **radical**, não por nome exato. Use o radical
   do nome (ex.: "janel" para "Janelo"), assim aparecem variações parecidas.
3. Para cada resultado nas classes escolhidas, veja a situação: registro em vigor,
   pedido em andamento, arquivado ou extinto.

Leitura:

- Marca igual ou muito parecida, em vigor ou em andamento, numa das classes → ❌
- Só resultados arquivados ou extintos, ou em classes sem relação → ✅ (cite o que
  achou no "fraco")
- Sem navegador disponível, site fora do ar, captcha, bloqueio ou busca que não carrega → ⚠️ com o link da
  busca. Não resolva captcha e não marque ✅ por suposição.

## 3. Uso no mesmo ramo (busca web)

Para cada nome que sobrou, busque:

- `"<nome>"` sozinho
- `"<nome>" <termo do ramo>` (ex.: `"Janelo" agenda`, `"Janelo" salão`)
- `"<nome>" app` e `"<nome>" software`
- Lojas de apps (Google Play, App Store) e Instagram, quando der

Leitura:

- Produto ou empresa ativa com o mesmo nome no mesmo segmento ou num segmento
  vizinho → ❌
- Uso em ramo bem diferente (ex.: restaurante, banda) → ✅, citando no "fraco"
  porque disputa a busca no Google
- Busca sem resultados confiáveis → ⚠️

## Tabela final

| Nome | INPI | .com.br | .app | Uso no ramo | Observação |
|------|------|---------|------|-------------|------------|
| Exemplo | ✅ | ✅ | ❌ | ✅ | .app estacionado |

Só entra na lista "passaram nas três" quem tem ✅ em INPI, .com.br e uso no ramo.
O .app conta apenas se o usuário disse que faz sentido.
