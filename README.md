# Editor de PDF

Um editor de PDF simples que roda inteiro no navegador. Nenhum arquivo é enviado a lugar nenhum: tudo acontece no seu computador, e as bibliotecas vêm junto no repositório (não depende de CDN nem de internet).

## O que faz

- **Ler e buscar**: seleciona e copia texto do PDF; busca no documento inteiro (⌘F / Ctrl+F). A busca ignora maiúsculas, acentos e espíritos do grego, e trata σ e ς como a mesma letra.
- **Escrever**: caixas de texto com tamanho, cor, mover, redimensionar, copiar e colar (⌘C / ⌘V). O texto quebra em linhas dentro da largura da caixa; arraste a alça do meio da borda direita para mudar a largura. O texto adicionado usa a fonte Noto Sans, então letras gregas, cirílicas e acentuadas saem corretas no PDF salvo.
- **Grifar**: selecione uma palavra ou frase e escolha a cor (amarelo, verde, rosa, azul, laranja ou roxo) no balão que aparece. Com a ferramenta *Realçar*, a seleção já é grifada na cor escolhida.
- **Texto escondido**: com a ferramenta *Texto*, clique numa caixa e use **Esconder em botão**. A caixa vira um botãozinho na página; clicar nele abre o texto para ler, e clicar de novo fecha. **Mostrar texto** desfaz. Ao salvar, o texto escondido vira uma nota do PDF (ícone de balão nos leitores de PDF) e não fica escrito na página. O app também grava dentro do arquivo a posição, o tamanho da caixa e o texto: ao reabrir o PDF neste app, o botão volta no mesmo lugar, com a mesma caixa, e continua editável. Em outros leitores aparece só a nota.
- **Marcar**: caneta, retângulo, tarja branca e borracha.
- **Apagar do PDF**: remove de verdade as anotações que já vêm no arquivo (comentários, realces, notas, carimbos, texto livre).
- **Miniaturas**: o botão ao lado do zoom (ou a tecla M) esconde e mostra a coluna de páginas; o app lembra a escolha.
- **Páginas**: girar, reordenar (também arrastando as miniaturas), excluir e juntar outro PDF.
- **Desfazer / refazer** (⌘Z / ⇧⌘Z), zoom, ir para a página, e lembra onde você parou em cada documento.

## Como usar

O navegador precisa abrir os arquivos por um endereço `http`, não clicando duas vezes em `index.html`. O jeito mais simples, com Python instalado:

```bash
git clone <endereço deste repositório>
cd editor-de-pdf
python3 -m http.server 8000
```

Depois abra <http://localhost:8000> e escolha ou arraste um PDF para a janela.

Também funciona hospedado como site estático (por exemplo, GitHub Pages): basta publicar a pasta como está.

## Instalar como app e usar offline

Aberto pelo endereço publicado (https), o app pode ser instalado e passa a abrir sem internet depois da primeira visita:

- **Chrome ou Edge**: ícone de instalar na barra de endereço, ou menu ⋮ → *Instalar Editor de PDF*.
- **Safari (macOS Sonoma ou mais novo)**: *Arquivo → Adicionar ao Dock*.

Para atualizar o app depois de mudar arquivos, aumente o número de `CACHE` em `sw.js`.

## Salvando

- **Chrome, Edge e outros navegadores baseados em Chromium**: **Salvar** grava no próprio arquivo, depois de uma confirmação, e **Salvar como…** deixa escolher o nome e a pasta. O navegador pede permissão para o arquivo escolhido.
- **Safari e Firefox**: eles não deixam um site gravar no arquivo original. O app baixa uma cópia chamada `nome-editado.pdf`.

## Limites

- A **tarja branca** cobre o trecho, mas o texto original continua dentro do arquivo (pode ser selecionado e buscado). Não use para esconder informação sensível.
- PDFs digitalizados (só imagem) não têm texto para selecionar nem buscar.
- A fonte das caixas de texto é a Noto Sans. Não há troca de fonte.
- PDF protegido por senha não abre.

## Privacidade

O app não faz nenhuma requisição a servidores externos. A única coisa guardada fica no `localStorage` do seu navegador: a última página e o zoom de cada documento aberto.

## Licenças

O código deste repositório está sob a licença MIT (arquivo `LICENSE`). O repositório inclui, sem alterações, bibliotecas e uma fonte de terceiros, cada uma com a sua licença; veja `THIRD-PARTY-NOTICES.md` e a pasta `licenses/`.
