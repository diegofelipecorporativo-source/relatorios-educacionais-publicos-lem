# Portal de relatórios educacionais

**Rede:** Luis Eduardo Magalhães - LEM (LEM)

Este pacote contém os painéis gerados nesta execução e o Módulo 04 de impressão em PDF.
Para publicar: crie um repositório, envie o conteúdo de portal_para_github.zip à raiz da branch main, ative GitHub Pages em Settings > Pages (Deploy from a branch, main, /root) e incorpore a URL da página inicial no Google Sites.

Os arquivos dados_impressao.json e 04_dados_escolas.json contêm resultados educacionais agregados por habilidade e escola, sem IDs de alunos. Confira todos os arquivos HTML antes de tornar o repositório público.

O PDF é gerado e baixado automaticamente no navegador, sem links adicionais ou prévia de PDF.

ARQUIVOS GRANDES: preserve integralmente a pasta recursos/ (quando existir), incluindo subpastas. Os caminhos relativos do HTML dependem dela. Confira o manifesto_publicacao.json. O carregamento de HTML em partes requer servidor HTTP (GitHub Pages), e não abertura direta por file://. Cada arquivo foi limitado de acordo com a configuração do Colab; o limite padrão de 20 MiB é apropriado para o envio pelo navegador do GitHub.
