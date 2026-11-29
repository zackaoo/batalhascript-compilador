# BatalhaScript

**NOME:** Isaac Takebayashi Werner Nunes RA 2679538

Projeto final de Compiladores (FMU, Prof. Hercules Ramos). Compilador completo, em Python com Lark,
para uma linguagem de domínio específico que descreve combates de RPG por turnos.

Tema escolhido: **BatalhaScript, RPG por turnos** (tema 2 da lista do professor).

## Como rodar

1. Abra `BatalhaScript.ipynb` no Google Colab (ou VS Code com Jupyter).
2. Menu **Ambiente de execução → Reiniciar e executar tudo**.
3. A célula do Passo 8 roda os 23 testes e falha o notebook se algum não passar.
4. No fim do notebook, o painel **BatalhaScript Studio** permite escolher um exemplo, editar o código
   e ver Execução, Tokens, AST, TAC, TAC otimizado e Gráfico.

Localmente: `pip install -r requirements.txt` e `jupyter notebook BatalhaScript.ipynb`.

## Ficha da linguagem

| Item | Conteúdo |
|---|---|
| Nome | BatalhaScript |
| Domínio | combate de RPG por turnos |
| Tipos | `inteiro`, `decimal`, `texto`, `logico` |
| Fluxo | `se` / `senao`, `enquanto` |
| Variáveis do sistema | `vida_heroi` e `vida_inimigo` (somente leitura) |

### Comandos do domínio

| Comando | O que faz na execução |
|---|---|
| `inimigo <nome>, <vida>;` | cria o inimigo da batalha |
| `atacar <arma>, <dano>;` | o herói causa dano ao inimigo |
| `contra_ataque <dano>;` | o inimigo causa dano ao herói (cai pela metade depois de `defender`) |
| `curar <quantidade>;` | recupera vida do herói, até o máximo de 100 |
| `defender;` | reduz à metade o próximo contra-ataque |
| `usar_item <item>;` | `pocao` (+30 de vida), `elixir` (+60) ou `bomba` (50 de dano); estoque inicial 2, 1 e 1 |

### Regras de negócio

| Regra | Nível | Onde é checada |
|---|---|---|
| dano entre 1 e 999 | erro | semântico e execução |
| vida do inimigo maior que 0 | erro | semântico e execução |
| curar com quantidade maior que 0 | erro | semântico e execução |
| curar acima da vida máxima do herói (100) | aviso | semântico |
| item inexistente (com sugestão "você quis dizer") | erro | semântico e execução |
| escrever em `vida_heroi` ou `vida_inimigo` | erro | semântico |
| variável declarada e nunca usada | aviso | semântico |
| atacar ou contra-atacar sem inimigo vivo | erro | execução |
| usar item esgotado | erro | execução |

## Tabela de tokens (40 tipos)

| Grupo | Tokens |
|---|---|
| Tipos (4) | `T_INTEIRO` `T_DECIMAL` `T_TEXTO` `T_LOGICO` |
| Comandos (7) | `MOSTRAR` `INIMIGO` `ATACAR` `CONTRA_ATAQUE` `CURAR` `DEFENDER` `USAR_ITEM` |
| Controle e lógica (8) | `SE` `SENAO` `ENQUANTO` `E` `OU` `NAO` `VERDADEIRO` `FALSO` |
| Valores e nomes (4) | `NUM_DECIMAL` `NUM_INTEIRO` `TEXTO_LIT` `NOME` |
| Comparação (6) | `MAIOR_IGUAL` `MENOR_IGUAL` `IGUAL_IGUAL` `DIFERENTE` `MAIOR` `MENOR` |
| Aritmética e atribuição (5) | `ATRIB` `MAIS` `MENOS` `VEZES` `DIVIDE` |
| Pontuação (6) | `PONTO_VIRGULA` `VIRGULA` `ABRE_CHAVE` `FECHA_CHAVE` `ABRE_PAR` `FECHA_PAR` |

Palavras reservadas: 19 (tipos, comandos e controle). Comentários começam com `//` e são ignorados.

## Gramática (EBNF do Lark, LALR)

```
programa: comando*
comando: declaracao | atribuicao | mostrar | inimigo | atacar | contra_ataque
       | curar | defender | usar_item | se | enquanto

declaracao: tipo NOME (ATRIB expr)? PONTO_VIRGULA
atribuicao: NOME ATRIB expr PONTO_VIRGULA
mostrar: MOSTRAR expr PONTO_VIRGULA
inimigo: INIMIGO expr VIRGULA expr PONTO_VIRGULA
atacar: ATACAR expr VIRGULA expr PONTO_VIRGULA
contra_ataque: CONTRA_ATAQUE expr PONTO_VIRGULA
curar: CURAR expr PONTO_VIRGULA
defender: DEFENDER PONTO_VIRGULA
usar_item: USAR_ITEM expr PONTO_VIRGULA
se: SE expr bloco (SENAO bloco)?
enquanto: ENQUANTO expr bloco
bloco: ABRE_CHAVE comando* FECHA_CHAVE

expr: disjuncao
disjuncao: conjuncao | disjuncao OU conjuncao
conjuncao: negacao | conjuncao E negacao
negacao: comparacao | NAO negacao
comparacao: soma | soma op_rel soma
soma: termo | soma (MAIS | MENOS) termo
termo: fator | termo (VEZES | DIVIDE) fator
fator: NUM_INTEIRO | NUM_DECIMAL | TEXTO_LIT | VERDADEIRO | FALSO | NOME
     | MENOS fator | ABRE_PAR expr FECHA_PAR
```

Precedência, da mais fraca para a mais forte: `ou`, `e`, `nao`, comparações, `+ -`, `* /`.

## Fases do compilador

| Fase | O que foi feito |
|---|---|
| Léxico | 40 tipos de token, erro com linha, coluna e dica (aspas simples, `&`, `\|`, `!`, `#`, `%`, acento no nome, texto sem fechar) |
| Sintático | Lark LALR, AST com dataclasses, `mostrar_ast`, erro com linha, coluna e o que era esperado |
| Semântico | tabela de símbolos com escopo de bloco, coerção inteiro → decimal, 12 casos na galeria de erros |
| TAC | rótulos e desvios com condição invertida, uma instrução para cada comando de domínio |
| Otimização | dobra de constantes, propagação, identidades algébricas, código morto, junção de temporários |
| Execução | VM com estado de batalha, estatísticas e 5 erros de execução tratados |
| Testes | 23 casos automáticos |
| Interface | painel ipywidgets com 6 visões |

### Exemplo de saída (duelo contra o dragão)

```
  Dragao entra na batalha com 250 de vida
-- turno --
1
  Herói ataca com espada: 30 de dano -> Dragao fica com 220
  Herói levanta o escudo
  Dragao contra-ataca (defendido): herói perde 12 (vida 88)
...
-- turno --
5
  Herói ataca com espada: 50 de dano -> Dragao fica com 50
  Herói se cura em 30 (vida 82)
  Dragao contra-ataca: herói perde 25 (vida 57)
-- turno --
6
  Herói ataca com espada: 50 de dano -> Dragao foi derrotado!
Vitoria!

6 golpe(s) | 250 de dano causado | 73 sofrido | 30 de cura | 1 inimigo(s) derrotado(s) | vida final 57
```

### Otimização: antes e depois

| Programa | Tamanho (instruções) | Executadas na VM | Mesma saída |
|---|---|---|---|
| duelo com o dragão | 25 → 23 | 104 → 92 | sim |
| goblin | 23 → 22 | 62 → 58 | sim |
| torre | 24 → 22 | 98 → 92 | sim |

## Bônus implementados

- "Você quis dizer...?" em nomes não declarados e itens inexistentes (`difflib.get_close_matches`)
- Integração contínua: `.github/workflows/testes.yml` executa o notebook a cada push
- Saída visual: gráfico da vida do herói e do inimigo durante a batalha


