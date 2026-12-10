# Modelo de proposição legislativa cidadã

Use este modelo para manter **uma proposição por repositório**, com autoria, versões e discussão públicas. Você pode criar quantos repositórios precisar. O exemplo sobre bibliotecas mostra como organizar uma minuta.

**[Abrir o guia ilustrado para a primeira publicação](docs/guia.md)**

Use o [gerador de fichas](https://tmureebe.github.io/catalogo-legislativo-brasil/gerador.html) para preencher ou importar os metadados e obter o arquivo `proposicao.json` no navegador. O exemplo principal descreve um projeto de lei. Veja também uma [ficha de exemplo para uma PEC](docs/exemplo-pec.json).

| Arquivo | O que editar |
|---|---|
| `texto.md` | Texto integral, artigos e justificação. |
| `proposicao.json` | Título, ementa, autor, tema, tipo, esfera, situação e versão do esquema. |
| `schema.json` | Contrato JSON Schema v1 usado pelos catálogos. Lista as opções apresentadas no gerador e mantém a aceitação das fichas v1 com a antiga grafia de PEC. |

Cada commit registra uma versão. Para testar em um computador, execute `python3 validar.py` na pasta do repositório. O mesmo comando roda na aba **Actions** a cada edição. Use **Issues** para discutir o texto e **Pull requests** para propor alterações. Quem preferir outra redação pode manter um **fork** e decidir se deseja catalogá-lo.

Publique com o tópico `proposicao-legislativa-br`. Retire o tópico para sair da próxima coleta. Os leitores encontram a cópia validada no [catálogo](https://tmureebe.github.io/catalogo-legislativo-brasil/). A situação é autodeclarada. Publicar uma minuta aqui é uma etapa independente do protocolo legislativo.

O material do modelo usa a licença [Apache 2.0](LICENSE). Ao criar sua própria proposição, identifique a licença que deseja aplicar ao seu texto.

