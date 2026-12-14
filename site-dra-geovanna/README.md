# Site – Dra. Geovanna Marreiros (proposta Kode Tech)

Site de uma página para a Dra. Geovanna Marreiros, especialista em Harmonização Orofacial e Full Face (CRO-MA 6041), em São Luís – MA.

## Estrutura

- `index.html`: o site inteiro (HTML, CSS e JavaScript puros no mesmo arquivo, sem frameworks e sem build). A única coisa externa são as fontes do Google Fonts.
- `img/`: fotos usadas no site.
  - `dra-retrato.jpg`: foto do topo.
  - `dra-sobre.jpg`: foto da seção "Sobre".
  - `c1-antes.jpg` / `c1-depois.jpg`, `c2-...`, `c3-...`: pares do comparador de antes e depois.
  - `resultado-1.jpg` a `resultado-3.jpg`: as fotos de antes e depois inteiras (não usadas no momento).
  - `orig/`: versões originais das fotos da doutora, antes do ajuste de nitidez.

Para ver, abra o `index.html` no navegador. Para publicar, suba a pasta inteira na Netlify ou na Vercel.

## Dados da clínica (já no site)

- WhatsApp: (98) 98495-2391 (constante `PHONE` no script, formato `5598984952391`)
- Endereço: Av. dos Holandeses, 6916, sala 1013 – Marcus Barbosa Intelligent Office, Calhau, São Luís – MA
- Horário: segunda a sexta, das 9h às 18h
- Atende também em Santa Inês e Buriticupu
- Instagram: @drageovannamarreiros
- Google: nota 5,0 com 71 avaliações

## Visual

- Tema claro em porcelana, nude e blush, com texto em ameixa (#34232A) e destaque em malva (#8A4B57). O modo escuro usa os mesmos tons, em versão ameixa escura.
- Títulos em Bodoni Moda (serifada de alto contraste) e texto em Jost (sem serifa).
- Destaque do topo: retrato em moldura de arco com contorno rosé e cartão de vidro com nome e CRO. Ao abrir o site, linhas finas de proporção facial se desenham sobre o retrato e depois ficam bem suaves.
- Cabeçalho flutuante em cápsula de vidro, com uma linha de progresso de leitura.
- Títulos das seções surgem palavra por palavra ao entrar na tela.
- A foto do "Sobre" se revela conforme a pessoa rola a página (só em navegadores com suporte; nos outros ela aparece normal).
- A seção "Não sabe por onde começar?" fica numa faixa vinho-malva, para dar contraste no meio da página.
- A chamada final tem círculos da proporção áurea desenhados ao fundo.
- Textura de papel bem sutil na página toda.
- As animações respeitam a opção "reduzir movimento" do sistema: com ela ligada, tudo aparece parado.

## Funções

- Modo escuro: botão no topo, lembra a escolha e troca o tema com uma transição circular a partir do botão. O tema é aplicado antes de a página aparecer, sem piscar.
- Menu do topo com um marcador que desliza e mostra a seção em que a pessoa está.
- Menu hambúrguer no celular e em telas até 1080px: fecha com Esc, com clique num link ou ao alargar a tela, e funciona no teclado.
- Barra fixa "Agendar avaliação" no rodapé do celular: aparece depois do topo e some na seção de agendamento e com o menu aberto. O WhatsApp flutuante fica ao lado dela.
- Procedimentos em lista que abre ao clicar, com filtro (indicador deslizante) e botão de agendar pelo WhatsApp em cada um.
- "Não sabe por onde começar?": sugere o procedimento mais comum para o que a pessoa quer melhorar.
- Comparador de antes e depois com 3 casos: arrastar com o mouse ou o dedo, ou usar as setas do teclado. Os casos também trocam pelas setas.
- Montador de agendamento: procedimento, dia (próximos 10 dias úteis), período, cidade e nome. O ticket de resumo se atualiza na hora, as etapas preenchidas ficam marcadas e a mensagem vai pronta para o WhatsApp.
- Cuidados antes/depois em abas (com teclado), FAQ que abre com animação e contadores animados (5,0 no Google, 71 avaliações, 27 mil seguidores).
- Endereço com botões de Google Maps, copiar endereço e Instagram.
- "Indicar para uma amiga": abre o compartilhamento do celular. No computador, copia o link.
- Acessibilidade: link "Pular para o conteúdo", foco visível, textos alternativos nas fotos, abas e acordeão com aria, contraste conferido nos dois temas.

## Testes feitos

Testado no Chrome em 390px e 1280px de largura, nos modos claro e escuro. Os testes clicaram em todas as funções acima e conferiram:
- a mensagem do WhatsApp e o número em todos os links;
- o menu do celular e a barra fixa;
- o "reduzir movimento";
- a ausência de rolagem horizontal no celular.

Nenhum erro de JavaScript apareceu.

## Pendências

- Trocar as fotos por versões em alta resolução (as atuais vieram de print do Instagram). Não usar IA para "melhorar" as fotos de antes e depois. As do comparador são as mais urgentes: têm só 153px de largura, por isso o comparador está limitado a 340px de largura.
- Confirmar com a doutora quais pacientes autorizaram aparecer no site.
- Revisar com a doutora os textos de cuidados antes/depois e as descrições dos procedimentos.
- Quando o site for publicado de verdade: remover `<meta name="robots" content="noindex, nofollow">`, trocar o crédito do rodapé para "Desenvolvido por Kode Tech" e adicionar Open Graph com o domínio final.
