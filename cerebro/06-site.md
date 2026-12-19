# O site

Detalhes técnicos completos no `README.md` da raiz. Aqui fica o essencial para trabalhar rápido.

## Resumo
- Site de uma página, HTML + CSS + JS puro, sem build e sem dependências.
- Publicado pelo GitHub Pages: https://diego235xi.github.io/site-dima-/
- Cada merge na branch `main` atualiza o site em um ou dois minutos.
- Seções: abertura, Sobre, Soluções, Tela tensionada, Ambientes, Arquitetos e reforma, Marcas, Showroom/contato.

## Fluxo de trabalho
1. O Claude faz as mudanças numa branch `claude/...`, testa e envia.
2. Abre um pull request.
3. O dono aprova o merge no GitHub.
4. Em um ou dois minutos o site está no ar.

## Onde mexer
| Quero mudar… | Onde |
|---|---|
| Número de WhatsApp | `WHATSAPP_NUMBER` em `script.js` **e** os números escritos em `index.html` (contato, rodapé, botão flutuante, dados para o Google) |
| Endereço, horário, e-mail, Instagram | `index.html`: seções Sobre e Contato, rodapé e o bloco "Dados da empresa para o Google" |
| Cores e fontes | Variáveis no topo de `styles.css` |
| Foto da abertura | Salvar como `assets/hero.jpg` (vertical ou quadrada, ≥1600 px no lado maior, <300 KB). Substitui a ilustração sozinha |
| Marcas | Seção `#marcas` do `index.html` + `assets/marcas/` |

## Ao trocar o domínio
Atualizar no `index.html`: `canonical`, `og:url`, `og:image` e, no bloco de dados para o Google, `url`, `logo` e `image`. Depois configurar o domínio no GitHub (Settings → Pages) e no registro do domínio.

## Antes de entregar qualquer mudança
- Conferir em celular (390 px) e desktop (1440 px).
- Menu mobile, foco de teclado, contraste e botões de WhatsApp funcionando.
- Sem rolagem horizontal nem links quebrados.
