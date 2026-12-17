# Argentina e Uruguai | GS Infinity Travel

Landing page de **05 a 14 de fevereiro de 2027**. Abra [index.html](index.html) no navegador ou publique o conteúdo da pasta `site`. Mantenha `assets/` ao lado do HTML. O site usa HTML, CSS e JavaScript puro, com fontes e imagens locais.

A página apresenta o roteiro sugerido, inclusões, hospedagem, passeios, investimento, FAQ, agência, publicações do Instagram da GS e formulário de consulta. A página inclui as condições pendentes da oferta e identifica as imagens provisórias.

## Onde editar

Procure os identificadores no `index.html`.

| Item | Local | Como editar |
| --- | --- | --- |
| WhatsApp | `const WHATSAPP` | O contato da GS é (11) 94085-6046. Use 55, DDD e número, só com algarismos. Atualize os links `data-whatsapp`, seus endereços iniciais e o número escrito no rodapé para preservar o contato direto. |
| CNPJ | `const CNPJ` | Escreva o CNPJ da GS no formato 00.000.000/0000-00. Ele aparece no rodapé, na linha abaixo do “© GS Infinity Travel”. Enquanto estiver vazio, a linha fica escondida. |
| Rastreamento (GTM) | `window.GTM_ID` no `<head>`, o `<noscript>` logo após o `<body>` e a função `track` | O contêiner é o GTM-M5TN559F (conta GS Infinity Travel, no Tag Manager do Grupo Vilane), com o GA4 G-PRS7PCQMKS e o Pixel do Meta 1945120836111732. Para trocar, mude o ID em `window.GTM_ID` e no `<noscript>`. Vazio, o Tag Manager não carrega. A página manda estes eventos para a `dataLayer`: `form_open` (abriu o formulário), `form_step` (etapa do formulário), `generate_lead` (lead de verdade, com `lead_source` = `formulario_whatsapp`, `whatsapp_direto` ou `email`, e `local` = onde foi o clique), `instagram_click`, `video_start` e `video_complete`. Nenhum dado pessoal vai para a `dataLayer`. |
| E-mail | `const EMAIL` | O contato é `gsinfinitytravel@gmail.com`. Atualize também os endereços `mailto:` e o texto dos links `data-email`. |
| Mensagem | `const VIAGEM` e `const MSG` | A mensagem inclui “Argentina e Uruguai, 05 a 14/02/2027”. O formulário acrescenta ao texto os dados revisados pelo visitante. |
| Preço | `const PRECO` e elementos `data-preco` | A informação recebida é R$ 12.999,00. Confirme a unidade de cobrança e o quarto antes de atualizar as ressalvas no hero, no investimento e na FAQ. |
| Datas | `2027`, `.hero__when`, `.agenda` e `VIAGEM` | Revise texto, atributos `datetime`, título, metadados, faixa, etapas, roteiro, investimento, rodapé e formulário. |
| Hospedagem, passeios e exclusões | `#hospedagem`, `#passeios`, `#incluso` | Valide as pendências abaixo antes de alterar as condições apresentadas. |
| Sobre nós | `#sobre` | Textos, fundadoras e três destaques (suporte humanizado, caravana experiente, tudo conferido) vindos da página do Beto Carrero. As fotos de Gelsiane Julião e Solange Costa estão em `assets/equipe/`. A linha “Agente desta viagem: Nome a confirmar” saiu daqui. Se a GS quiser indicar quem atende esta viagem, é preciso acrescentar de novo. |
| Fotos e legendas | `.acc-cell`, `.acc__caption` e `.hotel` | A hospedagem reutiliza cenas do roteiro. Confira todos os usos quando atualizar um arquivo. |
| Vídeo da fundadora | `.fala`, `assets/equipe/depoimento.mp4` e `depoimento-capa.jpg` | Seção “Ouça uma das donas da GS sobre essa viagem”, com o vídeo vertical (9:16) dentro da moldura celeste do hero. O vídeo tem 1 min 11 s, 720 × 1280, MP4 H.264 com áudio AAC e 10 MB, com o índice no início para começar rápido. Foi convertido do `.mov` original do iPhone (100 MB, HEVC de 10 bits com HDR), com o HDR mapeado para SDR para manter as cores. O original não faz parte do site e foi guardado na pasta `video-original`, ao lado da pasta do site. A capa `depoimento-capa.jpg` é um quadro do próprio vídeo e aparece antes de apertar o play. O vídeo só começa a baixar ao apertar o play. Para trocar, mantenha os nomes ou ajuste o `src` do `<source>` e o `poster` dentro de `.fala`. Ao converter outro vídeo de iPhone, mapeie o HDR para SDR, senão as cores ficam lavadas. |
| Instagram | `const INSTAGRAM`, `const FEED_INSTAGRAM` e `#instagram` | A seção “Siga a GS”, no fim da página, mostra as 6 publicações mais recentes de @gsinfinitytravel pelo feed do Behold, o mesmo da página do Beto Carrero. Os reels ganham um ícone de vídeo. Sem conexão ou com o feed fora do ar, aparecem quadrados com a marca, que levam ao perfil. O rodapé também tem o botão @gsinfinitytravel. Para trocar a conta, gere um novo feed no Behold e cole o endereço em `FEED_INSTAGRAM`. |
| Cores, raio e movimento | `:root`, `RMAX`, `photoAccordion`, `routeTick` | O raio comum das fatias é de 12 px. A rota é esquemática. O avião marca a sequência de paradas. A legenda identifica os dois trechos aéreos de fato. |

O formulário abre o WhatsApp com a mensagem preenchida depois da revisão. Ele não armazena dados nem envia mensagens automaticamente. WhatsApp e fontes oficiais precisam de conexão para abrir.



## Roteiro proposto, sujeito a confirmação

| Datas de fevereiro de 2027 | Etapa | Sugestão |
| --- | --- | --- |
| 05 a 08 | Buenos Aires | Voo LATAM de GRU a EZE, transfer, city tour histórico, Madero Tango, vinícola e Tigre ou Campanópolis. |
| 09 | Colonia del Sacramento | Travessia e passeio a pé pelo bairro histórico. A inclusão do ferry está pendente. |
| 10 e 11 | Montevidéu | City tour e tempo livre na capital. Mercado del Puerto e Rambla são sugestões. |
| 12 e 13 | Punta del Este | Casapueblo, city tour e Los Dedos. |
| 14 | Volta a Guarulhos | Transfer até Montevidéu e voo LATAM de MVD a GRU. |

Os pontos retratados nas fotos contextualizam os destinos. Uma legenda por si só não indica visita contratada, ingresso, refeição ou degustação incluída.

## O que a GS ainda precisa confirmar

- **Hospedagem.** De 05 a 14/02 são 9 noites. Foram informadas 3 diárias no centro de Buenos Aires, 2 no centro de Montevidéu e 2 no centro de Punta del Este. São 7 no total. Faltam definir 2 noites, as cidades e a cobertura. O roteiro não atribui essas noites a nenhum destino.
- **Preço e ocupação.** R$ 12.999,00 é por pessoa ou por casal? O valor considera quarto duplo?
- **Pagamento.** Foram indicados Pix e cartão de crédito, com taxas no parcelamento. Faltam o número de parcelas e as condições das taxas.
- **Deslocamento e seguro.** Confirmar a inclusão da travessia de ferry entre Buenos Aires e Colonia e do seguro viagem, separadamente.
- **Agenda.** Validar os dez dias, a ordem dos passeios, os deslocamentos, o dia livre e a alternativa entre Tigre e Campanópolis. Os horários dos voos e dos passeios não foram informados.
- **Responsável pelo atendimento.** [PREENCHER NOME].
- **Imagens.** Manter as cenas geradas até receber as fotos autorizadas da GS. Priorize cenas sem pessoas identificáveis.

**Sugestão de exclusões.** A seção “O que pode ficar por sua conta” lista refeições e bebidas fora da programação, despesas pessoais, gorjetas, excesso de bagagem, passeios e ingressos fora do roteiro. A lista está marcada como sugestão a confirmar. Ferry e seguro aparecem como pendências separadas.

## Como trocar as fotos

1. Escolha uma foto autorizada por ponto e mantenha o assunto principal perto do centro. A faixa fechada mostra só o centro da imagem.
2. Exporte em WebP e substitua os pares da tabela, mantendo os nomes. O hero usa 1350 × 1080 e 720 × 576 px. Cada foto do roteiro usa 960 × 720 e 480 × 360 px, sempre em 4:3. As versões menores têm o sufixo `-sm` antes da extensão.
3. Se alterar dimensões ou nomes, ajuste `src`, `srcset`, `sizes`, `width` e `height` e, para a abertura, `og:image`. Edite a descrição, o nome acessível e a legenda. Atualize a origem e os direitos na tabela e remova o aviso sobre IA quando todas as fotos geradas tiverem sido substituídas.

## Origem e uso das imagens

Cada linha cobre as versões padrão e pequena. Todos os caminhos partem de `assets/`.

- **GS** indica o logotipo fornecido no projeto de referência, arquivo original `assets/logo-light.png`, convertido para WebP com transparência. Uso da marca nesta página conforme solicitação da GS. Não foi fornecida licença pública para redistribuição.
- **IA** indica uma imagem criada individualmente com a ferramenta integrada de geração de imagens da OpenAI para esta prévia, por autorização do solicitante. As cenas são ilustrativas e podem divergir dos locais reais. Não há licença de banco de imagens associada. O uso segue os termos aplicáveis à conta que gerou o material. Não foram coletadas fotos de buscadores. Os textos usados na geração estão no [registro de prompts](../revisao-fase-1/prompts-imagens.md).

| Etapa | Imagem | Arquivo padrão | Versão pequena | Origem e uso |
| --- | --- | --- | --- | --- |
| Marca | GS Infinity Travel | `gs.webp` | `gs-sm.webp` | GS |
| Abertura | Caminito, Buenos Aires | `hero.webp` | `hero-sm.webp` | IA |
| Buenos Aires | Obelisco | `roteiro/ba-obelisco.webp` | `roteiro/ba-obelisco-sm.webp` | IA |
| Buenos Aires | Casa Rosada | `roteiro/ba-casarosada.webp` | `roteiro/ba-casarosada-sm.webp` | IA |
| Buenos Aires | Tango portenho | `roteiro/ba-tango.webp` | `roteiro/ba-tango-sm.webp` | IA |
| Buenos Aires | Vinícola | `roteiro/ba-vinicola.webp` | `roteiro/ba-vinicola-sm.webp` | IA |
| Buenos Aires | Delta de Tigre | `roteiro/ba-tigre.webp` | `roteiro/ba-tigre-sm.webp` | IA |
| Colonia del Sacramento | Calle de los Suspiros | `roteiro/co-rua.webp` | `roteiro/co-rua-sm.webp` | IA |
| Colonia del Sacramento | Portón de Campo | `roteiro/co-portao.webp` | `roteiro/co-portao-sm.webp` | IA |
| Colonia del Sacramento | Farol de Colonia | `roteiro/co-farol.webp` | `roteiro/co-farol-sm.webp` | IA |
| Colonia del Sacramento | Bairro histórico | `roteiro/co-carro.webp` | `roteiro/co-carro-sm.webp` | IA |
| Colonia del Sacramento | Rio da Prata | `roteiro/co-rio.webp` | `roteiro/co-rio-sm.webp` | IA |
| Montevidéu | Palacio Salvo | `roteiro/mv-palacio.webp` | `roteiro/mv-palacio-sm.webp` | IA |
| Montevidéu | Ciudad Vieja | `roteiro/mv-puerta.webp` | `roteiro/mv-puerta-sm.webp` | IA |
| Montevidéu | Mercado del Puerto | `roteiro/mv-mercado.webp` | `roteiro/mv-mercado-sm.webp` | IA |
| Montevidéu | Teatro Solís | `roteiro/mv-teatro.webp` | `roteiro/mv-teatro-sm.webp` | IA |
| Montevidéu | Rambla de Pocitos | `roteiro/mv-rambla.webp` | `roteiro/mv-rambla-sm.webp` | IA |
| Punta del Este | Los Dedos | `roteiro/pe-mano.webp` | `roteiro/pe-mano-sm.webp` | IA |
| Punta del Este | Playa Brava | `roteiro/pe-praia.webp` | `roteiro/pe-praia-sm.webp` | IA |
| Punta del Este | Casapueblo | `roteiro/pe-casapueblo.webp` | `roteiro/pe-casapueblo-sm.webp` | IA |
| Punta del Este | Porto de Punta | `roteiro/pe-porto.webp` | `roteiro/pe-porto-sm.webp` | IA |
| Punta del Este | Farol de Punta | `roteiro/pe-farol.webp` | `roteiro/pe-farol-sm.webp` | IA |
| Volta a Guarulhos | Voo de volta | `roteiro/rt-voo.webp` | `roteiro/rt-voo-sm.webp` | IA |
| Volta a Guarulhos | Playa Mansa | `roteiro/rt-costa.webp` | `roteiro/rt-costa-sm.webp` | IA |
| Volta a Guarulhos | Estrada costeira | `roteiro/rt-transfer.webp` | `roteiro/rt-transfer-sm.webp` | IA |
| Volta a Guarulhos | Aeroporto de Carrasco | `roteiro/rt-aeroporto.webp` | `roteiro/rt-aeroporto-sm.webp` | IA |
| Volta a Guarulhos | São Paulo | `roteiro/rt-gru.webp` | `roteiro/rt-gru-sm.webp` | IA |

As bandeiras e os ícones são vetores no HTML. As fontes locais, obtidas pelo Fontsource, incluem a licença SIL Open Font License 1.1 de cada família em [Titan One](assets/fontes/titan-one-OFL.txt), [Fredoka](assets/fontes/fredoka-OFL.txt) e [Poppins](assets/fontes/poppins-OFL.txt).

## Fontes da FAQ

Verificadas em 15/12/2026. Reveja as exigências de entrada antes do embarque.

- [Polícia Federal sobre documentos no Mercosul](https://www.gov.br/pf/pt-br/assuntos/passaporte/suporte/duvidas_/inicio/mercosul)
- [Migrações da Argentina](https://www.argentina.gob.ar/migraciones/documentacion-para-ingresar-al-pais-como-turista)
- [Ministério do Interior do Uruguai](https://www.gub.uy/ministerio-interior/comunicacion/noticias/1930-policias-participaran-del-operativo-seguridad-para-final-conmebol)
- [Polícia Federal sobre viagens de menores](https://www.gov.br/pf/pt-br/assuntos/imigracao/duvidas-frequentes/controle-migratorio/quais-as-regras-de-viagem)
- [Consulado argentino sobre seguro e entrada](https://creci.cancilleria.gob.ar/es/node/73566)
- [Ministério da Saúde do Uruguai](https://www.gub.uy/ministerio-salud-publica/comunicacion/publicaciones/requisitos-para-ingreso-uruguay-personas-nacionales-extranjeras)
- [Turismo de Buenos Aires sobre moeda](https://turismo.buenosaires.gob.ar/es/visit/dinero-br)
- [Ministério de Turismo do Uruguai sobre moeda](https://uruguaynatural.com/pt/datos/dinero-y-cambio/)

## Interação e validação

- Os cinco carrosséis usam cinco molas por etapa. A primeira foto abre por padrão. No celular, toque na foto ou nos botões numerados, e arraste para rolar a página. Tab entra na galeria, as setas mudam a foto e Enter ou espaço acionam o botão em foco. Home e End selecionam as pontas.
- O modo de movimento reduzido congela a faixa e a rota, troca as fotos de imediato e interrompe as transições. A faixa e a rota também têm controles de pausa.
- A FAQ usa acordeões nativos. O formulário usa uma caixa de diálogo nativa com foco restaurado ao fechar. O campo de WhatsApp aplica a máscara brasileira com DDD. A contagem de adultos é separada. Se houver menores de idade, a quantidade define quantos campos individuais de idade aparecem na etapa seguinte. O resumo e a mensagem do WhatsApp incluem as quantidades e as idades.
- Veja [testes e capturas](../revisao-final/validacao.md) e [relatório do Lighthouse mobile](../revisao-final/lighthouse-mobile.html).

O projeto usa fotos ilustrativas. A seção de depoimentos fica reservada para quando a GS fornecer relatos verificáveis.
