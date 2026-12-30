# Avisos do The Last Fold

O jogo lê o arquivo [`novidades.json`](novidades.json) e mostra os avisos no "i" do menu.

## Postar um aviso

1. Abra o `novidades.json` e toque no lápis para editar.
2. Coloque o aviso novo no topo da lista, com vírgula entre um aviso e outro.
3. Salve em **Commit changes**. O GitHub leva alguns minutos para publicar.

```json
[
  {"icone": "presente", "titulo": "Versão nova!", "texto": "O Mundo 3 ficou mais bonito."},
  {"icone": "aviso", "titulo": "Outro aviso", "texto": "Este some no dia 13.", "data": "2027-01-10", "dias": 3}
]
```

Só `titulo` e `texto` são obrigatórios.

| Campo | Para que serve |
|---|---|
| `icone` | `info`, `aviso`, `novidade`, `presente`, `coracao` ou `tsuru` |
| `titulo_en`, `texto_en` | O aviso em inglês. Sem eles, aparece o texto em português |
| `data` | O dia do aviso, no formato `2027-01-10` |
| `dias` | Quantos dias o aviso fica. Sem ele, são 7 |
| `fixa` | Com `true`, o aviso não some sozinho |

- Sem `data`, os dias contam a partir de quando o celular recebeu o aviso.
- Mudar o título ou o texto faz o aviso voltar a ser novo para todos.
- O jogo mostra até 8 avisos, na ordem do arquivo. Para apagar todos, deixe só `[]`.
- Se o arquivo tiver um erro, o jogo continua mostrando a última lista boa.
- Emojis dentro do texto não aparecem no jogo.
