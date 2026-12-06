# Contexto do portfólio artístico

## Objetivo do projeto

Transformar o antigo portfólio de UGC em um portfólio artístico para Walquíria Meireles, com foco em teatro, circo e performance. O site é feito em HTML, CSS e JavaScript sem frameworks ou etapa de build, e deve funcionar localmente e no GitHub Pages.

## Arquivos principais

- `index.html`: página inicial do portfólio.
- `linguagem.html`: página de trabalhos por linguagem. Recebe o parâmetro `tipo` na URL:
  - `linguagem.html?tipo=teatro`
  - `linguagem.html?tipo=circo`
  - `linguagem.html?tipo=performance`
- `assets/`: fotos usadas no site e subpastas com imagens otimizadas.
- `CONTEXTO-PORTFOLIO.md`: este resumo para retomar o trabalho em outra conversa.

## Identidade visual e comportamento

- Paleta principal: terracota (`#c66a4a`), verde-musgo (`#78845a`), bordô (`#742d3d`) e preto (`#171515`), com papel claro como fundo neutro.
- Fontes: Bagel Fat One, Permanent Marker, Caveat e Spectral, carregadas do Google Fonts.
- Estética expressiva/editorial, com sombras marcadas, formas arredondadas e assimétricas.
- Layout responsivo, navegação adaptada para celular e preferências de movimento reduzido respeitadas.
- Cursor decorativo com brilho em dispositivos com mouse e efeito de brilho ao passar sobre itens interativos.
- As seções da página inicial têm divisores luminosos com uma estrela no centro.

## O que já foi implementado

### Página inicial (`index.html`)

- Capa com:
  - Nome: Walquíria Meireles.
  - Chamada: “Teatro, Circo & Performance”.
  - Texto: “Raízes maranhenses, vivência brasiliense. Criando pontes entre o corpo, a cena e o público.”
  - Foto de capa.
- Menu com links para Sobre, Trabalhos, Formação e Contato. “Trabalhos” leva à seção que mantém o título “Linguagens artísticas”.
- Seção “Sobre mim” com a apresentação de multiartista, trajetória desde a infância no teatro e atuação na cena desde 2014, além da relação com circo, performance, bastidores e produção.
- Seção “Linguagens artísticas” com cards clicáveis, nesta ordem: Performance, Teatro e Circo. Cada card leva à página de trabalhos da respectiva linguagem. Cor e moldura de cada card vêm das classes `lang-performance`, `lang-teatro` e `lang-circo` (Performance: forma orgânica que se transforma; Teatro: arco de palco com cortinas que abrem; Circo: foto redonda em anel listrado que gira). A inclinação depende só da posição.
- Foto do “Sobre mim” em moldura orgânica com bolha terracota atrás, fita, adesivo “multi artista” e estrelinhas. Na seção “Produção & criação”, o antigo adesivo “A arte acontece por inteiro” virou uma frase que gira em volta da foto (ver “Onde paramos (30/11/2026)”).
- Seção de produção e criação, formação artística, contato e rodapé.
- A seção “Trabalhos em cena” e os filtros de trabalhos foram removidos da página inicial, conforme solicitado.
- Contatos:
  - WhatsApp: `(61) 99121-2653`, link para `https://wa.me/5561991212653`.
  - E-mail: `waalmeireles@gmail.com`, link `mailto:` que abre o app de e-mail do visitante.
  - Instagram: `@euwalmeireles`, link para o perfil.
- A antiga área de formulário foi substituída por uma foto artística com moldura arredondada assimétrica. Os três contatos flutuam em volta dela, em triângulo, como selinhos clicáveis com ícone próprio.

### Página de trabalhos (`linguagem.html`)

- Exibe trabalhos conforme a linguagem escolhida na URL.
- O nome da linguagem fica em preto, circulado por uma linha terracota em forma de cápsula, como traço de caneta, que se desenha ao abrir a página. As letras sobem suavemente. A usuária achou exagerado um disco bordô com anel e estrela girando: manter este visual simples. O nome de cada empresa entra "puxado" por uma linha que se desenha com uma ✳ na ponta, quando o cabeçalho aparece na tela. As letras são separadas por `splitLetters()`, que mantém o nome inteiro para leitores de tela.
- Teatro e Circo têm os títulos de trabalhos que foram informados, ainda sem imagens.
- Trabalhos sem foto aparecem como lista de títulos, sem caixas de imagem vazias. Trabalhos com `imagem` aparecem na grade de fotos.
- Empresas sem nenhum registro ficam ocultas. Hoje é o caso da Entretenimento Go, que aparece sozinha assim que receber itens.
- Performance foi organizada por empresa, em seções separadas:
  - **Posers**: as 28 fotos antigas foram removidas a pedido da usuária. As fotos novas entram na ordem em que ela envia, cada card com o nome do evento (`titulo`) e a empresa. Até agora: 3 fotos do evento **Caixa Corporativo**, 3 do **BodyTech - Colônia de Férias**, 3 do **Conjunto Nacional - Dia das Crianças**, 3 do **Clube Naval - Ano Novo**, 3 do **Aniversário BodyTech**, 3 do **Base - Festa Junina CasaPark**, 3 do **Divulgação Porão do Rock nas ruas**, 2 do **Visit Brasil**, 1 do **SID**, 3 do **Prêmio Sebrae de Jornalismo** e 3 do **Confra CNI** (no fim, depois do SID). A pedido dela, as do Prêmio Sebrae foram puxadas para a 3ª fileira (logo depois da BodyTech - Colônia de Férias); as demais seguem na ordem de envio. No Aniversário BodyTech e na Festa Junina CasaPark, a foto da pasta `img` fica no meio, a pedido dela. A usuária avisou que as próximas fotos que mandar também serão da Posers.
  - **Fantastic**: aparecem quatro registros/títulos que já estavam no portfólio, mas ainda sem fotos específicas.
  - **Entretenimento Go**: seção criada, aguardando fotos e informações de eventos.
- Os cards de foto têm tamanho/proporção consistentes e molduras arredondadas assimétricas, com variações entre os cards. O enquadramento usa `object-fit: cover`.
- Nunca inventar nomes de eventos pela aparência das fotos: usar só o que a usuária informar.

## Fotos atualmente no projeto

Em `assets/`:

- `walquiria-capa.jpg`: foto da capa.
- `walquiria-sobre.jpg`: foto da seção “Sobre mim”.
- `walquiria-contato.jpg`: foto da seção de contato.
- `walquiria-criacao.jpg`: foto da seção “Produção & criação”, com a frase “a arte acontece por inteiro” girando em volta.
- `linguagem-teatro.jpg`: foto do card de Teatro.
- `linguagem-circo.jpg`: foto do card de Circo.
- `linguagem-performance.jpg`: foto do card de Performance.
- `posers/caixa-corporativo-01.jpg` até `-03.jpg`, `posers/bodytech-colonia-de-ferias-01.jpg` até `-03.jpg`, `posers/conjunto-nacional-dia-das-criancas-01.jpg` até `-03.jpg`, `posers/clube-naval-ano-novo-01.jpg` até `-03.jpg`, `posers/aniversario-bodytech-01.jpg` até `-03.jpg`, `posers/base-festa-junina-casapark-01.jpg` até `-03.jpg`, `posers/porao-do-rock-nas-ruas-01.jpg` até `-03.jpg`, `posers/visit-brasil-01.jpg` e `-02.jpg`, `posers/sid-01.jpg`, `posers/premio-sebrae-de-jornalismo-01.jpg` até `-03.jpg` e `posers/confra-cni-01.jpg` até `-03.jpg`: fotos da Posers. Padrão de nome: `posers/<evento>-NN.jpg`.

Todas são JPG de verdade e estão otimizadas: as fotos principais têm até cerca de 170 KB, e as da Posers têm no máximo 1200px no lado maior. Antes, algumas eram PNG com extensão `.jpg` e chegavam a 2 MB. Novas imagens devem seguir o mesmo padrão.

Na raiz do projeto também ficam:
- `favicon.svg`: ícone da aba.
- `apple-touch-icon.png`: ícone de atalho no iPhone.
- `og-imagem.jpg`: imagem de prévia do link, 1200×630.

## Pendências e próximos passos

1. Receber as fotos e, se houver, os nomes dos eventos da **Fantastic** e da **Entretenimento Go**. Colocar cada registro sob a empresa correta na página de Performance.
2. Receber fotos específicas para os cards e trabalhos de **Teatro** e **Circo**, caso a usuária queira substituir as imagens ou espaços reservados atuais.
3. Fotos HEIC (iPhone) e DNG (RAW) podem ser convertidas no próprio Windows: PowerShell + `PresentationCore` (`BitmapDecoder`), redimensionando para no máximo 1200px e salvando como JPEG com qualidade 82. Aplicar a orientação EXIF (inclusive 5 e 7, que são espelhadas). A pasta `img/` guarda os originais enviados e **nunca vai pro GitHub** (está no `.gitignore`), a pedido da usuária: ela não quer os originais públicos.
4. Seguir a ordem de envio das fotos e confirmar o evento de cada lote.
5. Ao receber novas imagens, sempre ajustar o enquadramento para valorizar a pessoa/ação e manter a grade visual consistente. Usar texto alternativo descritivo e otimizar imagens grandes quando possível.
6. Confirmar com a usuária os nomes de eventos quando eles não puderem ser identificados com segurança; evitar criar créditos, funções, datas ou contexto não fornecidos.
7. **Publicação:** o repositório é `https://github.com/waalmeireles/artistico.git` e o endereço final será `https://waalmeireles.github.io/artistico/`. `og:url` e `og:image` já apontam para esse endereço. Publicado em 2026-10-23: GitHub Pages ativo (branch `main`, pasta raiz). Para atualizar, basta commit + `git push`; o site atualiza em 1–2 minutos.
8. **Melhorias planejadas:** ampliar fotos ao clicar (lightbox), abas Teatro/Circo/Performance em `linguagem.html`, separar o CSS/JS repetido em arquivos compartilhados, ficha dos trabalhos (ano, função, direção, local), vídeos e currículo em PDF.

## Onde paramos (06/12/2026)

Tudo o que está abaixo já foi publicado.

- **Posers:** entraram 3 fotos da **Confra CNI** (`assets/posers/confra-cni-01.jpg` até `-03.jpg`), no fim do álbum, depois do SID. Figurino: macacão de estampa geométrica, chapéu de triângulos e capacete espelhado. As fotos vieram coladas na conversa (não da pasta `img/`).
- **Contador de visitas (feito hoje, mais cedo):** `index.html` e `linguagem.html` gravam cada visita na tabela `visitas` do Supabase, com `pagina` começando em `/artistico` (e `?tipo=teatro|circo|performance` na página de trabalhos). Não guarda nada de quem visitou. O painel mostra isso na aba **Artístico**.
  - Se a Wal disser que "as visitas não aparecem": o login do painel marca o navegador dela com `wal-nao-contar-visita`, e isso vale para **todos** os sites em `waalmeireles.github.io`. As visitas dela mesma não contam. Para testar, abrir o site numa janela anônima ou noutro celular.
  - Uma visita de teste (`/artistico/teste-claude`) foi gravada sem querer; o painel apaga sozinho as visitas de teste (`eTeste` em `admin/painel.js`).
- **Link da bio** (repo `waalmeireles/waalmeireles.github.io`, pasta local `C:\Users\wal_m\biosite`, endereço https://waalmeireles.github.io/): a parte **Cupons & links** foi para logo depois da capa (foto, nome e redes), antes do "escolha seu caminho" e dos portfólios. Os cupons continuam vindo do painel (tabela `cupons`).
- **Painel** (repo `waalmeireles/ugc`, pasta local `C:\Users\wal_m\portfolio`, em `/ugc/admin/`): aba nova **Sites**, no grupo "minha rotina", antes de Pagamentos. É uma lista simples dos sites onde ela costuma ter campanhas: **nome**, **link** e **obs**. Tabela `sites` no Supabase, com RLS (só ela, logada, vê e mexe), criada pelo `sites.sql`. Ela pediu para deixar simples e pedir mais campos depois, se sentir falta.
  - Sites cadastrados: Playnest, L'Oréal iStar, Yoou Group, Squid, TIM House e Picsart Creators (nomes tirados dos endereços; ela pode trocar no lápis).
  - O Claude não consegue gravar nessas tabelas (só tem a chave pública). Para criar tabela ou colocar dados, entregar o SQL pronto num bloco de código na resposta, para ela colar em Supabase > SQL Editor > New query > Run. Na primeira vez ela colou o comando do git por engano.

### Mais tarde, no mesmo dia (06/12/2026), tudo publicado

- **Natal nos três sites** (portfólio artístico, portfólio UGC e link da bio): `js/natal.js` (o mesmo arquivo nos três repos) põe neve, pisca-pisca embaixo do topo, Papai Noel de trenó, duende espiando, gorro, caixinhas de presente, cores vermelho/verde (troca as variáveis de cor do site) e a faixa "Feliz Natal & boas festas!" antes do rodapé (em inglês no UGC, pelo `js/idioma.js`). Tudo é configurado pela linha `<script src="js/natal.js" data-...>` de cada página.
  - **Some sozinho à meia-noite de 26/12/2026.** Depois disso, pode apagar a linha do script e o `js/natal.js` (e as duas linhas do Natal no `idioma.js`). `?natal=1` mostra a decoração para teste; `?natal=0` esconde.
  - A versão exata de antes ficou guardada na tag `antes-do-natal-2026` nos três repos.
  - Ela pediu a frase "Feliz Natal" menor (ficou `clamp(1.1rem,2.4vw,1.55rem)`). No link da bio, o gorro fica na foto (no nome ficava grande demais).
- **Painel, aba Portfólio:** cartão "Vídeos mais vistos no portfólio" (30 dias ou desde o começo). O `index.html` do UGC grava cada play na tabela `videos_vistos` (play pelo botão ou 3 s de prévia com o mouse; uma vez por vídeo por visita; o navegador da Wal não conta). Tabela criada pelo `videos_vistos.sql`, com RLS (o site só insere).
- **Link da bio, só no celular (até 699px):** foto e texto lado a lado no topo, redes e "+3 milhões" logo abaixo; cartões de "escolha seu caminho" mais compactos, serviços em etiquetinhas; no contato, só "Bora criar juntos?" (o "vamos conversar?" some só no celular). Ela aprovou ("tá perfeito").

## Onde paramos (30/11/2026)

Tudo o que está abaixo já foi publicado (último commit: "Contato: WhatsApp, Instagram e e-mail flutuando em volta da foto, em triângulo").

- **Posers:** entraram 3 fotos do **Prêmio Sebrae de Jornalismo**. A pedido dela, elas ficam na **3ª fileira** (logo depois da BodyTech - Colônia de Férias). As demais seguem na ordem de envio.
- **Encenação realística (Teatro):** entraram mais 3 fotos (`assets/teatro/encenacao-realistica-10.jpg` até `-12.jpg`), no fim da aba. Na foto com quatro gestantes, o texto alternativo fala em "quatro atrizes", porque ela não disse qual delas é ela.
- **Galeria em `linguagem.html`:** sempre **3 fotos por fileira** no computador e no tablet. Ela não quer 2 por fileira ("a página fica muito grande"). No celular (até 520px) continua o carrossel de deslizar.
- **"Produção & criação" (Dentro e fora da cena), em `index.html`:** o quadro bordô "A arte acontece por inteiro" e o selo redondo foram **removidos**. No lugar deles fica a foto `assets/walquiria-criacao.jpg`, em moldura arredondada e assimétrica, com a frase "a arte acontece por inteiro ✳" escrita em volta da moldura e girando devagar (SVG `textPath` com `<animate>`). A animação é desligada para quem pede movimento reduzido. Ela aprovou ("perfeito").
- **Contato ("Bora criar juntos?"):** a foto fica dentro de `.contact-stage`, e os três contatos viram selinhos flutuando em volta dela, em triângulo: WhatsApp em cima à esquerda, Instagram no meio à direita e e-mail embaixo no centro. Eles balançam de leve. No celular aparece só o nome do canal.
- **Armadilha de CSS:** o script dá a classe `.shine-target` (que tem `position: relative`) a todo `a` e `button`. Elementos com `position: absolute` precisam de um seletor mais específico (como `.contact-links .contact-link` ou `.making-art .making-photo`), senão a posição se perde.
- **Conversor de fotos:** chamar no próprio PowerShell, com `& .\ferramentas\converter-fotos.ps1 -Saida ... -Base ... -Fotos @(...)`. Com `powershell -File`, a lista de fotos chega quebrada. O script numera a partir de `-01`, então, para continuar uma série que já existe, converter numa pasta temporária e renomear para os números seguintes. **Nunca reaproveitar nomes de arquivo.**
- **Ver como ficou antes de publicar:** prints com o Edge headless (`msedge.exe --headless=new --screenshot=...`) de uma cópia da página com `<base href>` apontando para o projeto e `.reveal { opacity: 1 }` forçado. O print de celular sai mais largo que um celular de verdade (cerca de 500px).
- **Depois do push:** o GitHub Pages leva cerca de 1 minuto e guarda a página em cache por 10 minutos. Mandar o link com `?v=N` para ela ver a versão nova.

## Onde paramos (23/10/2026)

- O site está no ar em `https://waalmeireles.github.io/artistico/`, com a Posers (24 fotos, 9 eventos), as molduras temáticas e as animações dos títulos.
- Aguardando a usuária mandar mais lotes de fotos. Os próximos também serão da **Posers**, salvo aviso contrário.
- Como cada lote chega: algumas fotos coladas na conversa e outras na pasta `img/`. Quando ela disser "coloque essa no meio", a foto da pasta `img/` fica entre as coladas. Identificar o arquivo novo da pasta pela data de modificação.
- Converter com `ferramentas/converter-fotos.ps1` (aceita JPG, HEIC e DNG, aplica a rotação e redimensiona para 1200px). Depois, adicionar os itens em `linguagem.html`, com `imagem`, `titulo` (nome do evento) e `descricao`, e conferir a página.

## Como trabalhar com a usuária

- **Sempre perguntar antes de publicar** (`git push`), mesmo que a mudança seja pequena. Commits locais podem ser feitos.
- **A pasta `img/` nunca vai pro GitHub.** O repositório é público.
- Ela prefere visuais expressivos, mas não exagerados: o disco bordô no título foi rejeitado, e a linha circulando o nome foi aprovada. Mostrar uma versão simples primeiro.
- Para ela ver localmente, abrir `file:///C:/Users/wal_m/portfolio-artistico/...` no navegador. O site publicado só muda depois do push.

## Dados confirmados da artista

- Nome: Walquíria Meireles.
- Origem maranhense; vive em Brasília.
- Teatro desde a infância.
- Atua na cena artística desde 2014.
- Linguagens: teatro, circo e performance.
- Também tem interesse por bastidores e produção.
- Instagram: `@euwalmeireles`.
- E-mail: `waalmeireles@gmail.com`.
- WhatsApp: `61991212653`.
- Cidade: Brasília, DF.

## Validação

As páginas foram abertas no navegador durante o desenvolvimento. As verificações mais recentes do editor não apontaram erros em `index.html` e `linguagem.html`. O projeto não tem configuração de build ou suíte de testes dedicada.
