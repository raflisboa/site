# Portfólio Pessoal — Rafael Lisboa

**Status:** Publicado · **Deploy:** GitHub Pages (`master`) · **Stack:** HTML | CSS | JS · **Licença:** Unlicense

## Objetivo

Apresentar o portfólio profissional de Rafael Lisboa (atuação em Analista de Projetos, DevSecOps e Segurança da Informação), reunindo áreas de atuação prática, formação acadêmica e certificações verificáveis, além de abrigar a estrutura estática de notas técnicas.

## Arquitetura e tecnologias

- **Base visual:** tema *Satner* (Colorlib), preservando sua paleta gradiente (`#4458dc` → `#854fee`), tipografia e estrutura de componentes.
- **Tecnologias:** HTML5, CSS3, Bootstrap, JavaScript e Owl Carousel para exibição responsiva das seções *Na prática*, *Formação* e *Certificações*.
- **Acessibilidade e conformidade:** skip link de navegação, `<main>` identificado, rótulos `aria-label` e contraste de texto ajustado.
- **Hospedagem:** GitHub Pages servido a partir da branch `master`.
- **Estado do blog:** a aba **Blog** permanece temporariamente oculta na barra de navegação principal (`index.html`), mantendo `blog/index.html` preservado e rascunhos técnicos isolados na branch `rascunhos` (não publicada).

## Estrutura do repositório

```text
.
├── _layouts/            # Layouts legados
├── blog/                # Estrutura estática do blog técnico
├── css/                 # Folhas de estilo (Bootstrap e tema Satner)
├── fonts/               # Fontes locais
├── img/                 # Ativos gráficos e ilustrações do tema
├── js/                  # Scripts do tema e inicialização dos carrosséis
├── scss/                # Arquivos fonte Sass originais
├── vendors/             # Bibliotecas de terceiros (ex.: Owl Carousel)
├── contact_process.php  # Script legado do tema original (não utilizado no Pages)
├── index.html           # Página inicial do portfólio
├── index.md             # Arquivo legado
├── new_index.html       # Cópia de referência
├── LICENSE              # Licença Unlicense
├── prepros-6.config     # Configuração legada de pré-processador
└── README.md            # Documentação do repositório
```

## Como executar e publicar

Por se tratar de um site estático em HTML/CSS/JS, basta iniciar um servidor HTTP local na raiz do projeto:

```bash
python3 -m http.server 8000
```

Em seguida, acesse `http://localhost:8000` no navegador. A publicação ocorre automaticamente via GitHub Pages a cada push na branch `master`.

## Links úteis

- **Portfólio publicado:** [raflisboa.github.io/site](https://raflisboa.github.io/site/)
- **Currículo web:** [raflisboa.github.io/cv](https://raflisboa.github.io/cv/)
- **Credly:** [credly.com/users/rafael-lisboa](https://www.credly.com/users/rafael-lisboa)
- **Lattes:** [busca-cv-lattes.cnpq.br/curriculo/1317910056605705](https://busca-cv-lattes.cnpq.br/curriculo/1317910056605705)

## Licença e contato

O código deste repositório é distribuído sob a licença **Unlicense** (consulte `LICENSE`). Os créditos de design do tema original *Satner* pertencem à **Colorlib**.

- **E-mail:** rafael.lisboa0@gmail.com
- **LinkedIn:** [linkedin.com/in/raflisboa](https://www.linkedin.com/in/raflisboa/)
