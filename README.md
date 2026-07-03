# MÉLISSE · Casa de Massagem

Site institucional de uma casa de massagem, com carta de rituais (corpo, cabeça,
costas e pés), montagem de sessão pelo cliente e **pagamento via Pix com valor
automático**. Site estático de um arquivo só (`index.html`), pronto para GitHub Pages.

## Estrutura

```
melisse/
├── index.html            # o site inteiro (HTML + CSS + JS + QR embutidos)
├── favicon.svg           # emblema da marca (vetor)
├── favicon-32.png        # ícone da aba do navegador
├── apple-touch-icon.png  # ícone da tela inicial no iPhone (180×180)
├── og-image.png          # imagem de preview ao compartilhar o link (1200×630)
└── README.md
```

## Como testar no Mac

```bash
cd ~/projetos/melisse
python3 -m http.server 8000
# abre http://localhost:8000 no navegador
```

## Publicar no GitHub Pages

```bash
cd ~/projetos/melisse
git init
git add .
git commit -m "MÉLISSE — site inicial"
gh repo create melisse --public --source=. --push   # precisa do GitHub CLI (gh)
```

Depois: **Settings › Pages › Source: Deploy from a branch › main / root**.
Em ~1 min sai no ar em `https://SEU-USUARIO.github.io/melisse/`.

## Pontos de configuração (no topo do `<script>` do index.html)

| Constante        | O que é                                             |
|------------------|-----------------------------------------------------|
| `PIX_KEY`        | Chave Pix do recebedor (hoje o e-mail do Pedrão)    |
| `MERCHANT`       | Nome no comprovante (máx. 25, sem acento)           |
| `CITY`           | Cidade (máx. 15, sem acento)                        |
| `RATE_FALLBACK`  | Cotação R$/US$ de reserva se a busca online falhar  |

- **Contato do Pedrão:** botão abre o iMessage (`sms:`) para o e-mail configurado.
  Só funciona em aparelhos Apple.
- **Cotação USD→BRL:** buscada ao vivo (AwesomeAPI); usa `RATE_FALLBACK` se falhar.
- **og:image:** hoje é caminho relativo. Para preview garantido no WhatsApp/iMessage,
  troque por URL completa depois de publicar
  (`https://SEU-USUARIO.github.io/melisse/og-image.png`).

## Notas

- O código Pix é gerado no padrão BR Code (EMV) do Banco Central, com CRC16.
- O valor em real é decidido pelas escolhas do cliente (duração/intensidade/creme)
  dentro da faixa de cada plano e convertido na hora do pagamento.
