# Skills de Vibe Coding para Machine Learning

Duas skills para o [Claude Code](https://claude.com/claude-code) que ajudam quem está começando a sair de uma ideia e chegar a um modelo de Machine Learning avaliado. A IA faz a parte técnica e você toma as decisões que dependem de conhecer o problema.

> **O que é uma skill?** É uma pasta com um arquivo `SKILL.md`, que traz instruções em texto. Quando você pede algo relacionado, o Claude lê essas instruções e segue aquele roteiro.

## Qual skill usar?

| Sua situação | Skill |
|---|---|
| Tenho uma ideia ou tabelas soltas e não sei como montar a base | [`orienta-dataset-ml`](skills/orienta-dataset-ml/SKILL.md) |
| Já tenho a base pronta, ou vou participar de uma competição | [`vibe-coding-ml`](skills/vibe-coding-ml/SKILL.md) |
| Quero fazer o caminho completo | As duas, nesta ordem |

```mermaid
flowchart LR
    A[Ideia ou problema] --> B[orienta-dataset-ml]
    B --> C[Base bem desenhada]
    C --> D[vibe-coding-ml]
    D --> E[Modelo avaliado]
```

## O que cada uma faz

### 1. `orienta-dataset-ml`: desenhar a base

Entrevista você e orienta como montar o dataset antes de qualquer modelagem. A regra central é que **cada linha só pode conter o que já se sabia no momento da previsão**. Quando isso é desrespeitado, o modelo parece ótimo no teste e falha no uso real. É o chamado vazamento de dados.

Um exemplo: o cliente pagou em 01/03, mas o pagamento só chegou à base em 03/03. Um modelo que rodou em 02/03 não pode usar essa informação.

Ela atende três tipos de problema:

| Tipo | Exemplo de pergunta |
|---|---|
| Predição supervisionada | Quais clientes vão cancelar nos próximos 30 dias? |
| Previsão temporal | Quanto vamos vender em cada dia da semana que vem? |
| Clusterização | Que grupos de clientes parecidos nós temos? |

**O que ela gera:**

- `00-dataset.html`: explicação visual da base, com o dicionário das colunas
- `dataset_exemplo.csv`: exemplo com dados fictícios
- `dataset_config.json`: resumo das decisões, para usar na próxima skill
- `monta_dataset.py` (opcional): esqueleto do código que monta a base

### 2. `vibe-coding-ml`: construir o modelo

Conduz o projeto em três etapas. Ao fim de cada uma, ela gera um relatório e **espera a sua aprovação** antes de continuar.

| Etapa | O que acontece | Relatório |
|---|---|---|
| 1. Entender o projeto | Define o objetivo, o que prever e o tipo de modelo | `01-projeto.html` |
| 2. Explorar os dados | Examina a qualidade dos dados, os riscos e possíveis vazamentos | `02-dados.html` |
| 3. Modelar e validar | Compara um modelo simples com um mais adequado e recomenda um caminho | `03-modelo.html` |

Serve tanto para competições quanto para uso real em empresas.

## Como instalar

Você precisa ter o [Claude Code](https://code.claude.com/docs) instalado. Instalar uma skill é só copiar a pasta dela para `.claude/skills`, dentro da sua pasta de usuário.

### Opção A: pelo terminal

É necessário ter o [Git](https://git-scm.com/downloads).

**Windows (PowerShell)**

```powershell
git clone https://github.com/yukioandre/skills-vibe-coding-ml.git
cd skills-vibe-coding-ml
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse -Force .\skills\* "$HOME\.claude\skills\"
```

**macOS ou Linux**

```bash
git clone https://github.com/yukioandre/skills-vibe-coding-ml.git
cd skills-vibe-coding-ml
mkdir -p ~/.claude/skills
cp -R skills/* ~/.claude/skills/
```

### Opção B: sem usar o Git

1. No topo desta página, clique em **Code** e depois em **Download ZIP**.
2. Extraia o arquivo.
3. Abra a pasta `skills` que veio dentro dele.
4. Copie as pastas `orienta-dataset-ml` e `vibe-coding-ml` para:
   - **Windows:** `C:\Users\SEU_USUARIO\.claude\skills\`
   - **macOS ou Linux:** `~/.claude/skills/`

Se a pasta `skills` não existir dentro de `.claude`, crie. A pasta `.claude` pode estar oculta no seu sistema.

### Confira a instalação

As pastas devem ficar assim:

```text
.claude/
└── skills/
    ├── orienta-dataset-ml/
    │   └── SKILL.md
    └── vibe-coding-ml/
        └── SKILL.md
```

Abra uma nova sessão do Claude Code e digite `/`. As duas skills devem aparecer na lista.

> **Quer usar em um projeto só?** Copie as pastas para `.claude/skills/` dentro da pasta desse projeto.

## Como usar

Abra o Claude Code na pasta do seu projeto e chame a skill pelo nome, contando o que você quer fazer.

**Para montar a base:**

```text
/orienta-dataset-ml Quero prever quais clientes vão cancelar a assinatura nos próximos 30 dias.
```

**Para construir o modelo:**

```text
/vibe-coding-ml Quero construir um modelo com os dados da pasta dados/.
```

**Para passar da primeira para a segunda**, chame a `vibe-coding-ml` na mesma pasta do projeto. Ela procura o `dataset_config.json` e o `00-dataset.html` e aproveita o que você já respondeu. Se os arquivos estiverem em outro lugar, informe o caminho:

```text
/vibe-coding-ml Use os arquivos da pasta minha_pasta/ como ponto de partida.
```

Não sabe responder a alguma pergunta? Diga "não sei". As skills registram uma hipótese para você confirmar depois.

## Cuidados

- **Dados pessoais:** remova nomes, CPFs, e-mails e outros identificadores antes de usar. O conteúdo que o Claude lê é enviado para processamento pela Anthropic. Se os dados forem da empresa, confira se você tem autorização.
- **Revise os resultados:** a IA pode errar. Leia os relatórios antes de aprovar cada etapa, principalmente se o modelo for apoiar decisões reais.

## Como atualizar

Na pasta `skills-vibe-coding-ml`, rode `git pull` e repita o comando de cópia da instalação. Isso substitui a versão instalada, inclusive mudanças que você tenha feito nela.

## Licença

[MIT](LICENSE). Você pode usar, modificar e compartilhar, inclusive comercialmente, desde que mantenha o aviso de autoria e a licença.

---

Feito por Yukio, da Universidade dos Dados.
