# Como publicar na Vercel

1. Baixe o arquivo `5-mil-prompts.zip` (não precisa descompactar).
2. Entre em https://vercel.com/drop com a sua conta.
3. Arraste o zip, escolha o nome do projeto e clique em **Deploy**. A página já sai em produção.

Para atualizar depois: abra o projeto no painel da Vercel e arraste a pasta nova em cima dele. Soltar em vercel.com/drop cria outro projeto.

## O que já está configurado (topo do `index.html`)
- Pixel 1544359462766316
- Básico R$ 10: https://pay.kiwify.com.br/gSEhk1J
- Popup R$ 17: https://pay.kiwify.com.br/FzuYFTd
- Premium R$ 27: https://pay.kiwify.com.br/LTt8jCE
- UTMs e fbclid passam da página para a Kiwify

## Eventos do pixel
PageView (abrir), ViewContent (ver os planos), InitiateCheckout com o valor (ir para a Kiwify), e os personalizados BasicPlanClick, Upgrade17Accepted, Upgrade17Declined e Premium27Click. A compra (Purchase) é enviada pela Kiwify.

## Antes de anunciar
- O produto de R$ 10 precisa entregar os 5 mil prompts completos.
- O produto de R$ 17 precisa entregar os 5 mil prompts e o bônus Zero Aparência de IA.
