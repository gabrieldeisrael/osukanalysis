# Captura — Planos OsukTune (site de vendas)

URL: https://osuk-tune.vercel.app/planos.html?lang=pt
Capturado em: 2026-12-18 (ambiente de análise)
Arquivo de apoio: `05-imagens/02-vercel-planos-full.png`, `05-imagens/05-preco-3690.png`

## Trechos literais

> "Pague uma vez. Tenha todos os ajustes. Jogue no seu ritmo."

> "60% de desconto no Pro vitalício por tempo limitado"

### Grátis
> R$ 0 — "Para sempre, sem cartão"
> "4 categorias de FPS Boost"
> "FPS Boost básico", "Debloat básico", "Limpeza de arquivos temporários", "Memória, inicialização, Apps e DNS"

### Pro
> ~~R$ 92,25~~ 60% OFF
> **R$ 36,90** pagamento único
> "Ativação por código no aplicativo"
> "Licença vitalícia, sem mensalidade"

> "11 categorias de FPS Boost"
> "FPS Boost para jogos, CPU, GPU e rede", "Input Lag para mouse e teclado", "Game Boost para jogos da Steam", "Atualizações de drivers e programas", "Perfis por jogo", "Debloat avançado", "Limpeza do Windows", "Otimização rápida", "Visual e preferências do Windows", "Gerenciamento de serviços", "Cargo e suporte prioritário no Discord Em breve", "ISO personalizada Em breve"

### Antes e depois
> "Simulações de FPS. Para comparar no seu PC, repita cada teste antes e depois dos ajustes."

> Counter-Strike 2 — "Exemplo ilustrativo" — Antes 100 FPS / Depois 124 FPS
> Valorant — "Exemplo ilustrativo" — Antes 180 FPS / Depois 205 FPS
> Fortnite — "Exemplo ilustrativo" — Antes 90 FPS / Depois 109 FPS

### Comunidade / números exibidos
> "8.348 membros", "308 online no Discord", "15/12/2026"
> "32 usuários", "+9.200 otimizações feitas", "8.348 no Discord", "11 categorias de FPS Boost"
> "Pagamento via Pix pela Torviko", "Compra única, sem mensalidade", "Ativação por código"

> "Após a confirmação do Pix, copie o código na sua conta e ative o Pro no aplicativo."

## API pública

`GET https://osuk-tune.vercel.app/api/price`
Resposta capturada em `api_price.txt`:
`{"price":3690,"offerEnds":null,"enabled":true}`

## Observação para o vídeo

O desconto é apresentado como "por tempo limitado", mas `offerEnds` é `null` na API — sem data de expiração programada.
