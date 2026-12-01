# Arquitetura

## Ficheiros do projeto
```
index.html        estrutura (semântica: nav, header, main)
css/style.css     estilos, organizados por zona (nav, header, main)
js/script.js      troca de tema
images/           favicon
```

## Componentes
| Zona | Elemento | Conteúdo |
|---|---|---|
| Barra de topo | `nav.nav-bar` | nome "calc" + seletor de tema (3 radio buttons numerados) |
| Visor | `header.output-reader` | `input` só de leitura, alinhado à direita |
| Teclado | `main.content` | 4 linhas de 4 teclas + linha final `RESET` e `=` (metade da largura cada) |

Teclas: `7 8 9 DEL` · `4 5 6 +` · `1 2 3 -` · `. 0 / x` · `RESET =`. A tecla `x` insere `*`.

## Comportamento
- Cada tecla acrescenta o seu carácter ao visor; `=` calcula a expressão.
- O tema muda na hora, ao clicar no radio.

## O que vale a pena seguir
- Visual: hierarquia das três zonas, cantos arredondados, sombra inferior nas teclas, destaque do `=` e do `RESET`/`DEL`.
- Radio buttons personalizados em CSS (escondidos, com `label` estilizada e transições).
- Sem dependências: abre-se o `index.html` e funciona.
