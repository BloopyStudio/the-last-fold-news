# Avisos do The Last Fold

O jogo lê o arquivo [`novidades.json`](novidades.json) e mostra os avisos no "i" do menu.

## Postar um aviso

1. Abra o `novidades.json` e toque no lápis para editar.
2. Coloque o aviso novo no topo da lista, com vírgula entre um aviso e outro.
3. Salve em **Commit changes**. O GitHub leva alguns minutos para publicar.

```json
[
  {"icone": "presente", "titulo": "Versão nova!", "texto": "O Mundo 3 ficou mais bonito."},
  {"icone": "aviso", "titulo": "Outro aviso", "texto": "Este sai depois do dia 13.", "ate": "2027-01-13"}
]
```

Só `titulo` e `texto` são obrigatórios.

## Avisar que tem versão nova

```json
{"versao": "0.9.80", "link": "https://play.google.com/store/apps/details?id=NOME.DO.PACOTE"}
```

Só quem tem uma versão mais antiga que essa vê o aviso, e ele some quando a pessoa atualiza. O título e o texto já vêm prontos, mas você pode escrever os seus. Com o `link`, o menu do jogo também mostra o botão **Atualizar o jogo**. Coloque este aviso só depois que a versão estiver na loja.

## Aviso com botão

```json
{"icone": "coracao", "titulo": "Conheça o Bloopy", "texto": "Nosso outro jogo já está na loja.", "link": "https://...", "botao": "Ver o Bloopy", "ate": "2027-01-15"}
```

## Todos os campos

| Campo | Para que serve |
|---|---|
| `icone` | `info`, `aviso`, `novidade`, `presente`, `coracao` ou `tsuru` |
| `titulo_en`, `texto_en` | O aviso em inglês. Sem eles, aparece o texto em português |
| `ate` | O último dia em que o aviso aparece, no formato `2027-01-15`. Bom para evento ou promoção |
| `link` | Põe um botão no aviso. Precisa começar com `https://` |
| `botao`, `botao_en` | O que está escrito no botão. Sem eles, fica "Abrir" |
| `versao` | Mostra o aviso só para quem tem uma versão mais antiga |
| `data` | O dia do aviso, no formato `2027-01-10` |
| `dias` | Quantos dias o aviso fica, se não tiver `ate`. Sem ele, são 7 |
| `fixa` | Com `true`, o aviso não some sozinho |

- Sem `data`, os dias contam a partir de quando o celular recebeu o aviso.
- Mudar o título ou o texto faz o aviso voltar a ser novo para todos.
- O jogo mostra até 8 avisos, na ordem do arquivo. Para apagar todos, deixe só `[]`.
- Se o arquivo tiver um erro, o jogo continua mostrando a última lista boa.
- Emojis dentro do texto não aparecem no jogo.

## O aviso não apareceu no jogo?

1. Veja em [Actions](https://github.com/BloopyStudio/the-last-fold-news/actions) se a última publicação ficou verde. Amarelo é na fila ou em andamento; vermelho é erro.
2. Abra o [arquivo publicado](https://bloopystudio.github.io/the-last-fold-news/novidades.json). Se o aviso novo já estiver lá, abra o jogo de novo.
3. Se ele estiver lá e não aparecer no jogo, procure uma vírgula ou aspas faltando no `novidades.json`.
