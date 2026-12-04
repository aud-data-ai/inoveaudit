# InovE AUDIT

Site e painel do evento interno da Auditoria do Senado Federal, em 09/12/2026, no Auditório Antônio Carlos Magalhães.

Endereço público: https://aud-data-ai.github.io/inoveaudit/

## O que tem aqui

| Caminho | Conteúdo |
|---|---|
| `index.html` | O site em um único arquivo. No celular mostra a programação e o roteiro por área e objetivo. Em `#telao` (ou seja, `.../inoveaudit/#telao`) abre o modo telão, com cronômetro. |
| `apresentacoes/` | Uma pasta ou arquivo por solução. Veja as instruções abaixo. |
| `qr/` | QR code fixo do site, em PNG e SVG, para o folder e outros materiais. |
| `.nojekyll` | Faz o GitHub Pages servir os arquivos como estão. |

## Como publicar uma apresentação

1. Apresentação em **HTML**: suba a pasta inteira do jeito que o palestrante entregou, por exemplo `apresentacoes/03-atos/index.html`.
2. Apresentação em **PowerPoint**: exporte para PDF (Arquivo, Exportar, PDF) e suba o arquivo, por exemplo `apresentacoes/03-atos.pdf`.
3. No `index.html`, procure o campo `cartilha` da solução correspondente e preencha com o caminho relativo, por exemplo `cartilha: 'apresentacoes/03-atos/'`.
4. Aguarde cerca de 1 minuto. O GitHub Pages atualiza sozinho.

## Antes de publicar qualquer arquivo

- Confira se há CPF, matrícula, nomes de servidores ou outros dados pessoais em prints e tabelas (LGPD).
- Não suba arquivos `.env`, chaves de API ou dados reais de auditoria.
- Este repositório é público. Tudo o que for enviado fica acessível na internet.

## Depois do evento

Para tirar tudo do ar, desligue o GitHub Pages em Settings, Pages, ou apague o repositório. O QR code deixa de funcionar nesse momento.

## Licença

MIT. Veja o arquivo `LICENSE`.
