---
layout: paginas
title: colofão
description: Bastidores técnicos e inspirações do site
image: /assets/og_image/og-image-colofao.jpg
permalink: "/colofao"
---
<h2 id="topo"><span aria-hidden="true">|<span class="h2-menor">o </span></span>colofão<span class="h2-menor"> deste cantinho</span></h2>

[Colofão<sup>[en]</sup>](https://indieweb.org/colophon "mais sobre o que é Cólofon") (ou Cólofon e em inglês Colophon) é um espaço para contar um pouco dos bastidores técnicos deste cantinho: como ele é feito, quais ferramentas e de onde vêm algumas inspirações. _Hoje no Globo Reporter_.  

A ideia, é claro, foi [retirada da literatura](https://pt.wikipedia.org/wiki/C%C3%B3lofon_(tipografia) "o que sao cólofon de livros") onde se apresenta as informações da obra.

<hr>

<h4 id="descricao-do-site"> Descrição do site</h4>
A tipografia é dividida entre a fonte [**Montserrat<sup>[en]</sup>**](https://github.com/JulietaUla/Montserrat "a fonte deste cantinho") que é usada nos títulos, a fonte **Lexend** que é uma fonte supostamente [com melhor leitura<sup>[en]</sup>](https://www.lexend.com/) e a [**Artifika<sup>[en]</sup>**](https://www.cyreal.org/fonts/artifika/ "fonte para citações, não sei se definitiva") usada nas citações.  
As setas são [elementos unicode<sup>[en]</sup>](https://symbl.cc/pt/unicode-table/#arrows "as setas") e os ícones da [Font Awesome<sup>[en]</sup>](https://fontawesome.com "os ícones do site, inclusive de mídias-sociais").  

<h5>As cores são:</h5>
- Tech White (cinza claro, quase branco) é a cor de fundo ([#F5F5F5<sup>[en]</sup>](https://www.color-name.com/hex/f5f5f5 "o fundo"));
- Shiny Black (cinza escuro, quase preto) usado nos textos ([#252525<sup>[en]</sup>](https://www.color-name.com/hex/252525 "o texto"));
- Charisma (um roxo), para os links ([#651366<sup>[en]</sup>](https://www.color-name.com/hex/651366 "os links"));  
- Mysterious (um roxinho claro?) para o hover dos links e firulas no site, como os balões de comentários _a la Fleabag_ ([#A71A5B<sup>[en]</sup>](https://www.color-name.com/hex/A71A5B "as firulas")) e
- Sunburst (um amarelo), para o _modo de código_, janelas de aviso, algum informativo e seleção dos textos ([#F0C505<sup>[en]</sup>](https://www.color-name.com/hex/F0C505 "os códigos e avisos"));

**Não temos um modo escuro**, sempre vira uma dificuldade pensar em cor pra dois modos e eu gosto mais do modo claro, aqui não teremos mais (já teve), por enquanto.  

<blockquote class="fleabag">Sempre pode mudar, as coisas não estão escritas na pedra.</blockquote>

<h5>Alguns detalhes de ícones:</h5>
Nas páginas que encontrar o ícone <i class="fa-solid fa-camera-retro"></i> significa que a postagem está no [Fotolog](/fotolog).  

Quando tiver o ícone <i class="fa-solid fa-book-open"></i> significa que estou lendo o livro participando de um _Clube do Livro_. Se o ícone estiver vermelho <i style="color: red" class="fa-solid fa-book-open"></i> significa que eu estou _atrasado_ na leitura.  

<blockquote class="fleabag">Isso será bem comum...</blockquote>

<p id="sobre-comentarios">O blog e o fotolog tem uma seção de comentários, fique a vontade para usá-los.</p>

<blockquote class="fleabag">Apesar de termos uma seção de comentários, fica sempre o convite para me <a href="mailto:pedro@dalbo.me?subject=Contato pelo site" title="Onde falar comigo">enviar um email</a> (pedro [arroba] dalbo [ponto] me), acho que esse modo de conversa permite uma profundidade maior no bate-papo.</blockquote>  

O [favicon e o avatar](/assets/favicon/favicon_cartoon-180.png) dos comentários são _arte relâmpago_ do [@naldojunioartwork](https://www.instagram.com/naldojunioartwork).

<h5>Especial de junho:</h5>
Para o mês de junho tem um tema especial de [**Festa Junina**](/blog/um-tema-festivo), se ainda não o viu, marque dia 01 de junho na sua agenda e venha curtir.

<h5>Sobre os links do site</h5>
Sempre que você avistar o símbolo <a>↗</a> ao lado de algum link significa que ele te levará para uma página externa deste pequeno _proto-jardim-digital_. A excessão são os links associados a imagem no rodapé, apesar de irem para páginas externas não tem o símbolo, ~~por questão estética e~~, porquê claramente vão para uma página externa.  

Os links que não levarem para páginas em português coloco uma _etiqueta_ sobreescrita <a><sup>[idioma]</sup></a>, assim tem como saber que estou indicando um texto em outro idioma e qual é.  

**Todos os links abrem a página sobre a página atual**. Adoto essa configuração porque se houver o desejo de abrir em uma nova aba/janela é possível de várias formas. Mas se o interesse não for esse e a configuração padrão for abrir em outra aba/janela não temos como fazê-lo.  

<h4 id="desenvolvimento-do-site"> Desenvolvimento do site</h4>
- **Publicação:**  
  - O site é construído com [Jekyll<sup>[en]</sup>](https://jekyllrb.com/), um gerador de sites estáticos;  
  - O código-fonte é versionado e armazenado no [GitHub<sup>[en]</sup>](https://github.com/dalbo1201/ondeando). Para a edição e gestão dos arquivos, utilizo o [Visual Studio Code<sup>[en]</sup>](https://code.visualstudio.com/) (editor) e o [GitHub Desktop<sup>[en]</sup>](https://github.com/apps/desktop?locale=pt-BR) (cliente Git);  
  - A compilação (build) e a hospedagem final do site acontecem via [Netlify<sup>[en]</sup>](https://app.netlify.com/), que publica automaticamente as alterações a cada atualização no repositório.  
- **Escrita dos posts:** (na maioria das vezes) escrevo no celular, usando o aplicativo [Markor<sup>[en]</sup>](https://github.com/gsantner/markor "o aplicativo em que escrevo"), que me permite trabalhar diretamente em arquivos Markdown;
- **Revisão:** (em sua maioria) os textos são lidos pela S. (minha companheira) que faz o trabalho de revisar absurdos que escrevo errado;
- **Comentários:** O sistema de comentários do blog é bem ~~artesanal~~ manual, com uma ferramenta construída ~~feita com ajuda de IA~~ para atender alguns desejos meus ~~algumas frescuras minhas~~ e falo mais sobre a [implementação aqui](/blog/uma-secao-de-comentarios-pra-chamar-de-sua/#minha-solucao).

Mais detalhes de como é [o processo de escrita por aqui](/blog/como-as-coisas-acontecem-por-aqui/).

<h4 id="inspiracoes">Inspirações</h4>
- O tema inicial do site foi inspirado no site do [Paulo Higa](https://web.archive.org/web/20151103091229/http://higa.me/ "site do Higa quando me inspirei");
- Quando ampliei o site para algo próximo de um _proto-jardim-digital_, acabei me inspirando visualmente no site/blog do [Rodrigo Ghedin](https://web.archive.org/web/20250301092841/https://rodrigo.ghed.in/ "site do Ghedin quando me inspirei") (de quem pedi autorização. Se forem analisar os códigos, o site do Ghedin tem uma elegancia que aqui não existe, mas arrumarei em algum momento); 
- Hoje o espaço tem visual inpirado em algo como o [Minimal<sup>[en]</sup>](https://orderedlist.com/minimal/), mas vários sites apresentam essa dinâmica da coluna à esquerda em telas maiores se tronar o topo do site em telas menores; 
- O [Fotolog](/fotolog "meu fotolog") foi inspirado na página do [Beaumont Photography<sup>[en]</sup>](https://beaumontphotography.bearblog.dev/ "site do Bruce"). Escrevi mais sobre isso [neste texto](/blog/criei-meu-fotolog/) e tento explicar num [tutorial](/dicas-do-blog "como fiz o Fotolog") como o montei;  
- Para o tema de **Festa Junina** me inspirei no [tema especial<sup>[en]</sup>](https://robertbirming.com/bear-halloween-theme/ "postagem com o tema de Halloween") de Halloween criado pelo [Robert Birming<sup>[en]</sup>](https://robertbirming.com).


<h4 id="filosofia">Filosofia</h4>
- O site não tem [nenhum sistema de _analytics_<sup>[en]</sup>](https://themarkup.org/blacklight?url=https%3A%2F%2Fpedro.dalbo.me&device=mobile&location=us-ca&force=false) ou plugins de mídias-sociais;  
- Apesar de estar hospedado no GitHub, tento evitar o máximo possível depender de _Big Techs_ – embora nem sempre seja totalmente viável dado minha completa inexperiência nesse mundo de programações e linguegens web;  
- A tipografia do site é carregada a partir do site [Bunny Fonts<sup>[en]</sup>](https://fonts.bunny.net/family/montserrat), que oferece um nível de privacidade superior aos concorrentes;
- O uso de _LLM_ por aqui se restringe a auxílios na revisão de códigos, já que esse claramente não é meu forte.  

O porquê de todo esse espaço [falo mais aqui](/blog/porque-todo-esse-esforco/ "porquê criei esse cantinho?").  

<aside class="aviso-caixa"><div class="aviso-texto">
Esta página foi criada por influência do <a href="https://cosmoliko.com/" title="blog do Eliel">Eliel Guilhen</a> que comentou sobre a <del>falta da</del>  existencia dela num email.
</div></aside>
