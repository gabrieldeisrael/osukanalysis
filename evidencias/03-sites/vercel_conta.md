# Captura — Conta OsukTune / checkout

URL: https://osuk-tune.vercel.app/conta.html?lang=pt
Capturado em: 2026-12-18
Arquivo de apoio: `05-imagens/03-vercel-conta-full.png`, `05-imagens/08-login-google-discord.png`

## Trechos literais do HTML

> "Sua conta OsukTune"
> "Acesse seu plano, suas compras e seu código de ativação em um só lugar."
> "Licença Pro — Copie o código e ative o Pro no aplicativo."
> "Histórico de compras — Acompanhe cada pagamento até a confirmação."
> "Acesso à sua conta — Use o mesmo método de entrada ao trocar de PC."

Formulário:
> `form method="post" action="/api/login"`
> "Entre com seu e-mail e senha."
> "Use de 10 a 128 caracteres."
> "Ou continue com" → botões `google-auth` e `discord-auth`

Resumo do pedido embutido:
> "OsukTune Pro — R$ 92,25"
> "Desconto de 60% — − R$ 55,35"
> "Total via Pix"
> "Pix — Pagamento único pela Torviko"

> "Após a confirmação, o código Pro aparece nesta conta."
> "Copie o código e abra o OsukTune. No perfil, escolha 'Ativar código', cole a licença e clique em 'Ativar licença'."
> "Solicite a exclusão dos seus dados ao suporte." (via Discord)

## Endpoints encontrados no JS

`assets/account.js` continha:
- `/api/login`
- `/api/register`
- `/api/checkout`
- `fetch('/api/' + path, settings)`

## Contraste com o executável

Strings do EXE (`02-binario/strings_unicode_relevante.txt`):
> "Edição local · OsukTune Desktop"
> "Licença online · indisponível nesta edição local"
> "O licenciamento online ainda não está disponível nesta edição local."

O site pede login com Google/Discord para gerenciar uma licença de um aplicativo que se declara "edição local" com licenciamento online indisponível. A ativação no app é feita por código local (`pro.license`).
