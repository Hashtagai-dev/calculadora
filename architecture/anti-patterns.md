# Anti-padrões

| No original | Fazer assim |
|---|---|
| `eval()` para calcular | avaliador próprio da expressão (ou parser simples) |
| `=` com o visor vazio mostra `undefined`; expressão inválida falha em silêncio | validar a expressão e mostrar um estado de erro |
| Número com zero à esquerda é lido como octal (`010+1` dá 9) | tratar os números como decimais |
| `0.1+0.2` mostra `0.30000000000000004` | arredondar o resultado apresentado |
| `DEL` apaga tudo, como o `RESET` | `DEL` apaga só o último carácter |
| `onclick` inline em cada tecla | um único listener no teclado (delegação) com `data-key` |
| Teclas são `div`; há um `</span>` a fechar uma `div` | usar `<button type="button">` |
| Temas aplicados com `element.style` repetido para cada tecla | atributo `data-theme` + variáveis CSS |
| Variáveis CSS definidas mas cores escritas à mão nas regras | usar as variáveis, com nomes por função (`--key-bg`) |
| `id="color"` repetido | ids únicos ou classes |
| Larguras fixas em px, sem media queries | layout fluido (mobile 375px, desktop 1440px) |
| `sans-serif` | League Spartan 700, como no guia de estilo |
| Tema não é guardado | `localStorage` + `prefers-color-scheme` |
