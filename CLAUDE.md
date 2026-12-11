# Site da Pontes · gestaopontes.com

Página de vendas da **Calculadora de CMV** da Pontes – Consultoria e Gestão de iFood.
Converse sempre em português, de forma simples (a dona do projeto não é programadora).

- Páginas: `cmv/index.html` (vendas da Calculadora de CMV), `merlin/index.html` (Merlin, assistente de iFood) e `index.html` (por enquanto só redireciona para /cmv/; depois vira a página da consultoria). Tudo HTML + CSS + JS, sem build. Logo em `assets/pontes-logo.webp`.
- Hospedagem: GitHub Pages deste repositório (site da organização). **Publicar = enviar para `main`**, só com o OK da dona.
- A calculadora fica em outro repositório (`Pontes-Gestao/calculadora`) e aparece em `/calculadora/` deste domínio.
- WhatsApp e links de pagamento: constantes `WHATSAPP` e `CHECKOUT` no topo do `<script>`.
- Arquivo `CNAME` (domínio próprio) só entra depois que o DNS do domínio estiver apontando para o GitHub;
  antes disso ele quebraria o endereço da calculadora das clientes.
- Não usar depoimentos inventados: só frases reais e autorizadas.
