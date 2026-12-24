# Think Physics · Fluxo editorial

Think Physics é uma playlist de exploração física de Osvaldo L. Santos-Pereira. Cada
episódio acompanha o autor pensando, escrevendo e falando na mesa digital. O objetivo
é desenvolver o pensamento físico por meio de perguntas, contas, desenhos,
conjecturas, tentativas, correções e generalizações, com uma abordagem lúdica e uma
reflexão explícita sobre o próprio raciocínio.

A pauta oferece pontos de partida e caminhos possíveis. O desenvolvimento da gravação
permanece aberto. Cada episódio dá origem a uma aula escrita, organizada para estudo
independente.

## Coordenação do projeto

O chat Master coordena a identidade da série, as diretrizes, a organização do
repositório e o acompanhamento dos episódios. Cada episódio tem um chat próprio para
discutir ideias, preparar a pauta e desenvolver a aula. O assistente atua na
organização, revisão física e matemática, preparação dos materiais e manutenção do
repositório; o autor conduz a gravação e publica o vídeo.

Para retomar um episódio em outra conversa, consultar este documento, o README
principal e a pasta correspondente. Usar os arquivos atuais e as fontes fornecidas
como referência. O histórico de outra conversa só deve ser tratado como conhecido
quando estiver efetivamente disponível.

## Etapas de um episódio

| Etapa | Trabalho | Resultado |
| --- | --- | --- |
| Discussão | Explorar as ideias trazidas pelo autor e identificar uma pergunta inicial. | Problema de partida e possibilidades de investigação. |
| Pauta | Sugerir exemplos, desenhos, perguntas e conexões, sem fixar todas as falas ou a ordem da descoberta. | Pauta breve e flexível. |
| Gravação e publicação | O autor raciocina na mesa digital, grava e publica o vídeo. | Vídeo e respectivo link. |
| Transcrição | O autor fornece a transcrição e o PDF das anotações; a pauta é retomada e os tempos são usados quando disponíveis. | Base para reconstruir o que foi discutido. |
| Revisão física e matemática | Conferir enunciados, hipóteses, cálculos, argumentos e generalizações. | Conteúdo revisado e correções identificadas. |
| Aula escrita | Organizar a exploração em uma nota pedagógica, com demonstrações, figuras e referências pertinentes. | PDF e fontes LaTeX. |
| Materiais do YouTube | Preparar título, thumbnail, descrição, capítulos e tags a partir do conteúdo efetivo. | Arquivos prontos para o autor utilizar. |
| Repositório | Publicar os materiais da aula e atualizar os índices. | Pasta do episódio e links acessíveis no README. |

Título, thumbnail e descrição também podem ser preparados antes da publicação quando
o autor já tiver enviado os materiais necessários. A sequência acompanha o trabalho
real do episódio.

## Pauta e revisão física e matemática

Começar por uma pergunta acessível e explicitar o domínio e as hipóteses. A pauta
pode indicar exemplos pequenos, desenhos, uma mudança de hipótese, um caso limite ou
uma conexão que mereça exploração. Evitar transformar a preparação em um roteiro
rígido.

A aula deve mostrar como as perguntas se encadeiam e por que uma escolha de
representação ou estratégia ajuda. Preservar tentativas instrutivas, explicando
exatamente o que elas contam ou demonstram e onde deixam de responder à pergunta
original.

Distinguir exemplo, evidência numérica, conjectura e demonstração. Verificar casos de
igualdade, restrições de domínio e condições necessárias para cada generalização.
Cálculos computacionais podem apoiar a conferência; uma afirmação geral exige um
argumento adequado.

A transcrição pode conter erros de reconhecimento de símbolos ou omitir expressões
escritas na mesa. Conferir o PDF das anotações e, quando necessário e disponível, o
vídeo quando isso afetar a interpretação física ou matemática. Pedir apenas a
informação que ainda faltar e identificar qualquer ponto não resolvido.

## Verificação física e fontes do episódio

Cruzar a pauta, o PDF das anotações e a transcrição. A pauta registra a intenção;
a transcrição e as anotações documentam a exploração efetiva. Não supor que
todos os itens da pauta foram abordados no vídeo. Preservar os originais e
registrar lacunas ou divergências antes de resolver ambiguidades.

Explicitar o sistema físico, as grandezas, as unidades, os referenciais,
as convenções de sinais e as condições iniciais ou de contorno relevantes.
Verificar análise dimensional, ordens de grandeza, leis de conservação,
casos limites e validade das aproximações, conforme o assunto.

Distinguir observação experimental, hipótese, idealização, resultado de um
modelo, analogia e especulação. Uma dedução matemática consistente não basta
para estabelecer a validade empírica do modelo. Sustentar afirmações físicas
com referências verificadas e indicar os limites das analogias.

## Aula em PDF

Escrever em português, em LaTeX com classe article, usando sempre o template comum fornecido pelo autor e registrado em templates/. O template ainda está pendente; consultar [seu estado](../templates/README.md). A referência editorial é semelhante à de Advanced Mechanics, mas não se deve presumir que seu template seja idêntico. Até o recebimento, avançar na pauta e no conteúdo sem apresentar uma diagramação substituta como definitiva. Manter autoria, afiliação e contatos conforme os dados confirmados e o template recebido.

Organizar o texto conforme a lógica pedagógica do assunto, preservando a relação com
a exploração gravada. Incluir o problema inicial, os passos do raciocínio, as
demonstrações, as correções necessárias e questões que permitam continuar
investigando. A extensão deve acompanhar a necessidade do tema.

Identificar ampliações desenvolvidas após a gravação e correções de afirmações do
vídeo. Não atribuir ao vídeo resultados que só foram estabelecidos na elaboração da
nota.

Usar figuras fisicamente e matematicamente exatas, preferencialmente produzidas em
TikZ ou por código quando apropriado. Definir símbolos, numerar e referenciar as
equações centrais. Incluir referências bibliográficas verificadas, com DOI ou URL
quando disponíveis; manter um arquivo BibTeX quando houver bibliografia.

Compilar o PDF, resolver referências internas e inspecionar visualmente o resultado:
fórmulas, fontes, figuras, paginação, margens e links. Disponibilizar as fontes
necessárias para recompilar a aula.

## Materiais para o YouTube

| Material | Diretriz |
| --- | --- |
| Título | Apresentar a pergunta ou o tema real do episódio, incluindo Think Physics e a identificação do episódio quando adequado. |
| Thumbnail | Composição legível em 16:9, coerente com a identidade da série e com a ideia física explorada; texto curto. |
| Descrição | Explicar o percurso do episódio e incluir links confirmados para o vídeo, a aula e outros materiais pertinentes. |
| Capítulos | Marcar as transições reais com timestamps extraídos da transcrição temporizada ou conferidos na gravação, em ordem cronológica. |
| Tags | Entregar em uma linha, separadas por vírgulas, com até 500 caracteres, incluindo espaços e separadores; usar termos pertinentes ao conteúdo. |

Sem uma fonte temporal, preparar os nomes dos capítulos e deixar a temporização
pendente. Nunca estimar timestamps como se tivessem sido conferidos. Os capítulos
descrevem o vídeo; as ampliações exclusivas do PDF ficam identificadas como material
complementar.

Conferir a correspondência entre texto, título, thumbnail e conteúdo físico. A
preparação dos arquivos não equivale à alteração ou publicação de conteúdo na conta
do YouTube.

## Organização do repositório

Manter a estrutura existente, com uma pasta por episódio: ep_01/, ep_02/ e assim por
diante. Ideias sem episódio definido permanecem em backlog/. Uma ideia do backlog
pode originar mais de uma aula; ela só recebe número quando houver definição do
episódio.

| Arquivo ou pasta | Função |
| --- | --- |
| README.md | Apresentação da playlist, episódios em lista com descrição breve e links, ideias futuras e perfil do autor. |
| skills/think-physics/SKILL.md | Skill documental do projeto, mantida neste repositório. |
| templates/ | Template comum a ser fornecido pelo autor. |
| AGENTS.md | Orientações para assistentes que trabalham no repositório. |
| docs/fluxo_editorial.md | Procedimento de produção e critérios editoriais. |
| ep_NN/README.md | Apresentação da aula e links para vídeo, PDF, fontes e materiais complementares. |
| ep_NN/nome_do_tema.pdf | Aula pronta para leitura. |
| ep_NN/nome_do_tema.tex | Fonte principal da aula. |
| ep_NN/pauta.md | Pergunta inicial e caminhos possíveis. |
| ep_NN/anotacoes.pdf | Anotações originais do autor. |
| ep_NN/transcricao.txt | Transcrição original, com tempos quando disponíveis. |
| ep_NN/referencias.bib | Bibliografia, quando necessária. |
| ep_NN/figuras/ | Figuras externas necessárias à compilação, quando houver. |
| ep_NN/youtube.txt | Título final, descrição e capítulos. |
| ep_NN/tags.txt | Tags separadas por vírgulas. |
| ep_NN/thumbnail.png ou .jpg | Thumbnail final do episódio. |
| backlog/ | Ideias e materiais preparatórios. |

Preservar os nomes dos arquivos originais recebidos; os nomes da tabela são
convenções para novos materiais. Usar nomes estáveis e evitar cópias final, final2,
v2 ou semelhantes; o Git registra as revisões. Criar arquivos e pastas apenas quando
houver conteúdo correspondente.

O README principal apresenta a playlist. A descrição extensa de cada vídeo fica na
pasta do episódio. Preservar os links publicados e o padrão existente da seção sobre
o autor.

## Conferência de entrega

Antes de concluir uma aula, verificar a revisão física e matemática, o PDF compilado,
a presença das fontes e a correspondência com o vídeo. Conferir os links locais, os
timestamps disponíveis, o total de caracteres das tags e a atualização dos READMEs.

Registrar no README do episódio qualquer material ainda pendente. Informar o que foi
efetivamente criado e publicado, com links para os arquivos e para o commit. Uma
entrega parcial não deve ser descrita como concluída.

[Voltar à playlist](../README.md)
