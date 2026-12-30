# Checklist Segurança Privada – versão web

Consulta rápida à legislação de segurança privada (Lei 14.967/2024, Decreto 13.012/2026, IN 340/2026 e portarias): documentos exigidos, o que a fiscalização verifica, passo a passo dos processos, perguntas frequentes, entendimentos, normas e glossário.

Página estática (HTML + JavaScript), sem servidor, sem cadastro e sem coleta de dados. Depois de aberta uma vez, funciona sem internet e pode ser instalada no celular ou no computador (menu do navegador › Instalar aplicativo).

## Conteúdo
- `data.js` – base de consulta: itens do checklist, cada um com o dispositivo normativo específico (artigo, parágrafo, inciso ou item do Anexo da Lei 14.967/2024), perguntas frequentes em linguagem simples, normas com link para o texto oficial e glossário. Contém apenas conteúdo público.
- `index.html`, `app.js`, `style.css` – aplicativo.
- `sw.js`, `manifest.webmanifest`, `icons/` – instalação e uso offline.

## Entendimentos e lista da intranet
A aba **Entendimentos** organiza pareceres, ementas, despachos e orientações por assunto, em ordem alfabética (o mesmo entendimento aparece em todos os assuntos de que trata).

No topo da aba há links para as páginas da intranet. Opcionalmente, servidores da Polícia Federal podem colar a lista da intranet para que cada resposta mostre o número e o link direto do parecer ou da ementa de origem: o botão abre a página da intranet (com o login do próprio servidor); copia-se a página (Ctrl+A, Ctrl+C) e cola-se no quadro do aplicativo. A lista fica guardada apenas no navegador de quem a importou; nada é enviado a servidores nem publicado neste repositório.

## Consultar com IA
O aplicativo não se conecta a nenhuma IA. Na aba **Consultar IA** descreve-se a situação; o app separa, por palavras-chave, os trechos da base ligados a ela e monta um pedido para copiar na IA escolhida. A resposta pode ser colada de volta, salva e impressa. Consultas ficam apenas no navegador. A lista importada da intranet nunca entra no pedido. CPF, CNPJ, e-mail, telefone e placa são ocultados automaticamente; nomes, não.

## Situação e observações
Cada item do checklist aceita situação e observação, que ficam guardadas apenas no navegador de quem as escreveu e saem na impressão e na cópia.

## Atualizar a base
1. Gerar `data.js` a partir dos arquivos-fonte mantidos pela unidade responsável (o mesmo script troca `VERSAO` em `sw.js`, para que os aparelhos baixem a nova versão).
2. Em alteração manual, mudar `VERSAO` em `sw.js`.
3. Publicar (GitHub Pages: Settings › Pages › Deploy from branch › `main` / raiz).

## Aviso
Ferramenta de apoio à consulta. Não substitui a leitura das normas nem as decisões da Polícia Federal. Confira sempre o texto oficial vigente.