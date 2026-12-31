# Toyoteiro: landing page

Página de apresentação do Toyoteiro, controle de frota para quem faz passeio e transfer na Rota das Emoções, com um carro só ou vários. Minha primeira landing page.

## O que tem aqui

| Arquivo | Pra que serve |
| --- | --- |
| `index.html` | A página inteira: estrutura (HTML), aparência (CSS) e movimento (JavaScript) |
| `img/` | Telas do app, com empresa, clientes e valores fictícios |
| `favicon.svg` | Ícone da aba do navegador |
| `vercel.json` | Configurações de segurança da hospedagem |

Não usa framework e não precisa instalar nada.

## Ver no computador

Dê dois cliques no `index.html`. Ele abre no navegador.

## Onde mexer

- **Número do WhatsApp:** procure por `WHATS` no fim do `index.html`.
- **Cores:** ficam em `:root`, no começo do CSS.
- **Endereço da página:** se mudar, troque também em `og:url` e `og:image`, no começo do `index.html`. É o que mostra a imagem quando o link é enviado no WhatsApp.
- **Dores, passos e funções:** são as listas `dores`, `passos` e `props`, no JavaScript. Mude o texto da lista e a página se atualiza.

## O que falta preencher

Procure por `PREENCHER` no `index.html`. Esses pontos não aparecem para quem visita a página:

- [ ] Foto própria da Rota das Emoções, no lugar do desenho da abertura
- [ ] Frases de quem usa, com nome e cidade (só reais e com autorização)
- [ ] Cidade-base, no rodapé
- [ ] Política de privacidade e termos de uso
- [ ] O que está incluído no valor e em quanto tempo a conta fica pronta, na seção "Quanto custa?"

## Publicar

No ar em https://conheca-toyoteiro.vercel.app

O projeto fica ligado à Vercel. Cada mudança enviada pra `main` vai pro ar sozinha.
