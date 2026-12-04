# Página de pedidos do ateliê

Página para os clientes começarem o pedido de **crochê** ou **personalizados** (canecas, chaveiros, camisetas…) e terminarem pelo **WhatsApp**.
É um arquivo único (`index.html`), sem instalação.

## Como o cliente usa

1. Escolhe **Crochê** ou **Personalizado**.
2. Escolhe o **modelo** (com preço "a partir de" e prazo).
3. Personaliza: no personalizado escolhe a **arte** (nome com flores, frase, foto, data comemorativa, profissão, tema de festa, casal, pet, logo ou arte própria), texto e estilo; no crochê escolhe cor, tamanho e detalhes. Pode anexar uma foto de referência só para visualizar.
4. Informa nome, quantidade, data, cidade e forma de entrega.
5. Toca em **Finalizar pelo WhatsApp**: a conversa abre com o pedido pronto e um código (ex.: `P0412-5FVO`).

A **assistente** (botão no canto) ajuda a escolher modelo e arte pela pessoa, ocasião e orçamento. As sugestões aparecem como botões que já preenchem o pedido.

## Configurar (topo do `<script>` no `index.html`)

- `nomeLoja` e `slogan`: nome e frase do ateliê.
- `whatsapp`: número com DDI e DDD, só dígitos (ex.: `5511987654321`). **Obrigatório trocar.**
- `entrega`: formas de receber.
- `MODELOS`: catálogo (nome, emoji, descrição, preço "a partir de", prazo, opções e palavras-chave que a assistente usa).
- `ARTES`, `ESTILOS`, `CORES`: opções de personalização.

Os preços e prazos que estão lá são **exemplos**: ajuste aos valores reais.

## Publicar

No GitHub: Settings → Pages → escolha a branch. A página fica em `https://SEU-USUARIO.github.io/NOME-DO-REPO/loja/`.

## Assistente com IA (opcional)

Sem configurar nada, a assistente funciona com regras simples (entende "presente para mãe até 40 reais", "lembrancinha de festa", "para bebê", prazos e preços).

Para ela conversar de verdade com IA (Claude), publique o pequeno servidor da pasta `assistente-worker/` no Cloudflare Workers (plano gratuito). A chave da API fica guardada no servidor, nunca na página.

1. Crie uma chave de API em https://platform.claude.com (o uso é cobrado por mensagem).
2. No computador, dentro de `loja/assistente-worker/`:
   ```bash
   npm install
   npx wrangler login
   npx wrangler secret put ANTHROPIC_API_KEY   # cole a chave quando pedir
   ```
3. Em `wrangler.toml`, troque `ALLOWED_ORIGIN` pelo endereço onde a página está (ex.: `https://seu-usuario.github.io`). Só esse site pode usar o assistente.
4. `npm run deploy` e copie o endereço que aparecer (ex.: `https://assistente-atelie.SEU-NOME.workers.dev`).
5. Cole esse endereço em `assistenteUrl` no `index.html`.

Se o servidor ficar fora do ar, a página volta sozinha para a assistente simples.

## Privacidade

A página não guarda nada e não envia dados a lugar nenhum além do WhatsApp (e, se ativada, da conversa com a assistente). A foto de referência fica só no aparelho do cliente, que a envia pelo WhatsApp.
