# Horta Urbana – Modelo Experimental

Site institucional de uma página para apresentar o projeto acadêmico Horta Urbana – Modelo Experimental, com foco na integração entre hidroponia, automação e energia solar.

## Visualizar localmente

1. Extraia a pasta do projeto.
2. Abra `index.html` no navegador. Não é necessário instalar dependências ou executar servidor.
3. Para uma experiência de desenvolvimento mais próxima da hospedagem, use a extensão **Live Server** do Visual Studio Code (opcional).

## Publicar no GitHub Pages

1. Entre em https://github.com e crie um repositório público, por exemplo `horta-urbana`.
2. Extraia o ZIP e envie todo o conteúdo da pasta `horta_site` para a raiz do repositório. O arquivo `index.html` deve ficar na raiz.
3. No repositório, abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
6. Aguarde a publicação. O endereço será semelhante a `https://SEU-USUARIO.github.io/horta-urbana/`.
7. Para atualizar, edite os arquivos e envie um novo commit para a branch `main`. O Pages publicará a atualização automaticamente.

## Estrutura

```text
horta_site/
├── index.html
├── README.md
├── css/
│   └── style.css
├── js/
│   └── script.js
└── assets/
    ├── docs/
    │   ├── apresentacao-horta-urbana.pdf
    │   └── dimensionamento-sistema-solar.pdf
    └── images/
        ├── favicon.svg
        ├── capa-01.jpg
        └── slide-01.jpg ... slide-12.jpg
```

## Personalização

- **Textos e seções:** edite `index.html`.
- **Cores, fontes e layout:** edite as variáveis no início de `css/style.css`.
- **Menu, galeria e animações:** edite `js/script.js`.
- **Imagens:** substitua os arquivos em `assets/images/`, mantendo os nomes ou atualizando os caminhos no HTML/CSS.
- **Documentos:** substitua os PDFs em `assets/docs/` e ajuste os links no HTML se os nomes mudarem.

## Observações de conteúdo

- A apresentação identifica Henrique Lindemute Barra, HT3025071, 8º ECA. Não foram inventados nomes de docentes, parceiros ou participantes.
- O dimensionamento solar está apresentado como **parcial**. A compatibilidade entre módulo, driver, banco de baterias e controlador ainda precisa ser validada antes da montagem.
- A área de aproximadamente 150 m² aparece como área de referência discutida na apresentação, não como dimensão confirmada de uma instalação concluída.
- O link do GitHub no site direciona para a criação de um repositório; substitua-o pelo endereço do repositório real quando estiver disponível.

## Testes realizados

- Verificação estrutural dos arquivos e caminhos relativos.
- Verificação sintática do JavaScript com Node.js.
- Conferência das imagens e PDFs locais incluídos no pacote.

A aparência responsiva deve ser conferida em navegadores/dispositivos reais antes da publicação definitiva. O formulário de contato não foi incluído porque os materiais não fornecem contato institucional ou canal oficial.

## Informações complementares da edição

- **Histórico:** não há registro de edições anteriores deste projeto.
- **Público alcançado:** os alimentos foram fornecidos somente aos alunos atuantes no projeto. A quantidade de pessoas atendidas não foi contabilizada; por isso, o site não apresenta número de beneficiários.
- **Equipe docente:** professores Fabiano, Marina e Naur. Estudante identificado na apresentação: Henrique Lindemute Barra, HT3025071, 8º ECA.
- **Atividades práticas realizadas:** alguns testes das baterias, simulação da ligação elétrica, testes no painel solar e testes no inversor e no controlador de carga. Não foram acrescentados resultados numéricos, pois eles não foram informados.
