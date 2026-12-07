# xaiid-project.github.io

Site da organização [xaiid-project](https://github.com/xaiid-project), publicado em <https://xaiid-project.github.io/>.

A página inicial fica em `index.html`, e as marcas e imagens da identidade ficam em `assets/`. A fonte da identidade visual é o arquivo do Figma "XAIID · Identidade visual".

Cada subprojeto ocupa uma pasta com o nome do repositório dele, como `trap-iot/`. O workflow de páginas do repositório do subprojeto monta as páginas e faz push para essa pasta com uma deploy key. Não edite essas pastas à mão, porque o próximo deploy sobrescreve tudo.

Para adicionar um subprojeto, crie o cartão dele em `index.html` e copie o workflow `pages.yml` de `xaiid-project/trap-iot`, trocando o nome da pasta de destino.
