# Declaração de Ciência – ISPS

Aplicativo para gerar a **Declaração de Ciência** do modelo ISPS (Embarcação x Instalação Portuária) em PDF, seguindo fielmente o modelo oficial.

## Como usar

1. Preencha os dados da embarcação: nome do navio, número IMO, porto de registro, responsável a bordo (Comandante ou Oficial de Proteção) e o nome do responsável. Preencha também os dados da instalação portuária e o local.
2. Clique em **Gerar PDF** e confira a pré-visualização.
3. Clique em **Baixar PDF**, imprima em A4 em tamanho real (100%) e assine.

O nome do arquivo sai no formato `DC_NOME_DO_NAVIO_AAAA-MM-DD.pdf`.

## Privacidade

- Nada é enviado para outro lugar. Os dados da embarcação são limpos depois do download.
- Os dados da instalação só ficam guardados no aparelho se você marcar "Lembrar".
- O PDF fica no seu aparelho.

## Funciona sem internet

Depois do primeiro acesso, o aplicativo fica guardado no navegador e funciona offline. Para instalar na tela inicial do celular, use a opção **Adicionar à tela inicial** do navegador.

## Versão offline em um arquivo

No aplicativo publicado, toque em **Baixar versão offline** e abra o arquivo `DC_Generator_offline.html` no navegador. Nessa versão os dados da instalação são salvos na primeira emissão. Para removê-los, use **Apagar dados salvos da instalação**.

## Observações

- O documento gerado **não substitui a assinatura** do Comandante ou do Oficial de Proteção do Navio, nem do Supervisor de Segurança da Instalação Portuária. Imprima e assine pessoalmente.
- Os dados da instalação portuária são digitados por quem usa; o aplicativo não traz nenhum dado de instalação.
- Os campos Nº, Observações e as linhas de assinatura ficam em branco, como no modelo.

## Publicação no GitHub Pages

1. Crie um repositório e envie todos os arquivos desta pasta para a raiz do repositório.
2. Vá em **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`.
4. Aguarde alguns minutos e acesse o endereço indicado pelo GitHub.

Os arquivos estão todos na raiz, sem subpastas:

- `index.html`: o aplicativo completo, com o modelo oficial embutido.
- `manifest.webmanifest`: dados para instalação como aplicativo.
- `sw.js`: permite o uso offline.
- `icon-192.png` e `icon-512.png`: ícones do aplicativo.
- `README.md`: este documento.
