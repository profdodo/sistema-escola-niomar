# Sistema Escola Niomar

**Base de projeto web em desenvolvimento · HTML, CSS e JavaScript**

Este repositório reúne a estrutura inicial para um projeto web com contexto escolar. Pode ser usado para estudar organização de arquivos, evolução de interfaces e ferramentas de desenvolvimento front-end.

## Estado atual

A página `index.html` ainda exibe a mensagem inicial do HTML5 Boilerplate. O repositório contém arquivos de estilo e JavaScript e configuração do Webpack. A página atual não apresenta fluxos de cadastro, lançamento de notas ou autenticação. Esses recursos não devem ser considerados implementados.

## Tecnologias e estrutura

| Arquivo ou pasta | Finalidade |
| --- | --- |
| `index.html` | Ponto de entrada da página. |
| `css/` | Folhas de estilo. |
| `js/` | Código JavaScript. |
| `img/` | Recursos de imagem. |
| `package.json` | Scripts e dependências de desenvolvimento. |
| `webpack.common.js` | Configuração compartilhada de build. |
| `webpack.config.dev.js` | Configuração de desenvolvimento. |
| `webpack.config.prod.js` | Configuração de produção. |

## Como explorar

Para uma visualização inicial, baixe o projeto, mantenha as pastas na mesma estrutura e abra `index.html` em um navegador.

Para trabalhar com as ferramentas de desenvolvimento, use Git, Node.js e npm compatíveis com as dependências declaradas. Os scripts abaixo são os definidos no `package.json`:

```bash
git clone https://github.com/profdodo/sistema-escola-niomar.git
cd sistema-escola-niomar
npm install
npm start
```

O script start usa o servidor de desenvolvimento do Webpack. Para gerar a versão de produção, execute `npm run build`. Confira a saída do terminal para identificar o endereço e eventuais erros.

**Validação:** os comandos foram documentados a partir dos scripts do repositório; instalação e build ainda precisam ser validados no ambiente de desenvolvimento. O script `npm test` atual é apenas um marcador que retorna erro; não há uma suíte de testes configurada nele.

## Roteiro de evolução

- [ ] Definir requisitos e prototipar a interface.
- [ ] Substituir a página inicial por uma apresentação do projeto.
- [ ] Definir idioma, título e descrição da página.
- [ ] Construir uma tela demonstrativa usando dados fictícios.
- [ ] Verificar teclado, contraste e adaptação a telas pequenas.
- [ ] Validar instalação e build e documentar as versões utilizadas.
- [ ] Adicionar captura da interface e demonstração quando houver uma tela representativa.

## Aplicação em aula

Uma atividade possível é pedir que os estudantes expliquem a responsabilidade de HTML, CSS e JavaScript e proponham a primeira melhoria da interface em uma branch. A entrega pode incluir diff, commit e justificativa. Veja também a [central Ensino de TI](https://github.com/profdodo/ensino-de-ti).

## Créditos e licença

A página inicial identifica a base HTML5 Boilerplate. Consulte [LICENSE.txt](LICENSE.txt) e preserve os créditos e avisos aplicáveis ao reutilizar o código.
