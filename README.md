# Onde devo morar?

Painel em português para comparar 5.571 municípios brasileiros. O servidor calcula as recomendações com Pandas e NearestNeighbors a cada consulta. Os indicadores vêm dos três CSVs em `data/processados`. O salário fica no navegador. A consulta envia o teto de aluguel calculado e os filtros escolhidos.

## Publicação no Render

O arquivo [render.yaml](render.yaml) configura um serviço web Python no plano gratuito. O Render lê a versão do Python em `.python-version`, instala as dependências com `python -m pip install -r requirements-render.txt` e inicia o Waitress com `python -m src.painel --render`. A porta é fornecida pela variável `PORT`.

O caminho `/healthz` responde quando a base está carregada. Para conferir o resultado, abra o painel, pesquise Curitiba e faça uma busca com salário. O serviço gratuito pode levar algum tempo para abrir após um período sem acessos.

O repositório é privado. A página publicada e os indicadores exibidos estão disponíveis para quem acessar o endereço público. As fotos são do Wikimedia Commons, com autoria e licença no detalhe da cidade. Parte das imagens depende de conexão externa.

## Teste local

Na pasta deste repositório, use Python 3.14 e execute os comandos abaixo.

```shell
python -m pip install -r requirements-render.txt
python -m src.painel --abrir
```

Para atualizar os dados, gere novamente os CSVs nos notebooks do projeto principal e publique os três arquivos juntos. Mantenha as fotos e o catálogo em `src/assets/cidades` sincronizados.
