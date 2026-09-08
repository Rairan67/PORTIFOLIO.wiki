# Portfólio Pessoal — Arquitetura e Estrutura do Site

## 1. Objetivo

Definir a estrutura do portfólio, a organização das seções, o fluxo de navegação e o comportamento geral da aplicação antes do início do desenvolvimento.

A arquitetura deverá proporcionar uma experiência simples e intuitiva, permitindo que o visitante encontre rapidamente as principais informações sobre o desenvolvedor.

A estrutura também deverá permitir a evolução futura do projeto sem exigir grandes alterações na organização inicial.

---

## 2. Modelo da aplicação

O portfólio será desenvolvido inicialmente como uma aplicação web de página única (**Single Page**).

As principais informações estarão organizadas em diferentes seções dentro da mesma página.

A navegação entre elas ocorrerá através de:

* Menu principal;
* Links internos;
* Botões de chamada para ação;
* Rolagem suave;
* Botão de retorno ao topo.

Essa abordagem permitirá que o visitante conheça o desenvolvedor seguindo uma sequência lógica.

---

## 3. Fluxo de navegação

A experiência principal seguirá a seguinte ordem:

```text
HOME
  ↓
SOBRE MIM
  ↓
HABILIDADES
  ↓
EXPERIÊNCIAS
  ↓
PROJETOS
  ↓
CERTIFICAÇÕES
  ↓
CONTATO
  ↓
FOOTER
```

A sequência foi definida para construir uma narrativa:

> **Quem sou → O que sei → O que já fiz → O que desenvolvi → O que conquistei → Como entrar em contato**

O visitante poderá acessar qualquer seção diretamente através da navbar.

---

## 4. Estrutura geral

O site será dividido nas seguintes áreas:

```text
┌─────────────────────────────────────┐
│              NAVBAR                 │
├─────────────────────────────────────┤
│                                     │
│               HOME                  │
│          Hero + Terminal            │
│                                     │
├─────────────────────────────────────┤
│                                     │
│            SOBRE MIM                │
│                                     │
├─────────────────────────────────────┤
│                                     │
│           HABILIDADES               │
│                                     │
├─────────────────────────────────────┤
│                                     │
│          EXPERIÊNCIAS               │
│                                     │
├─────────────────────────────────────┤
│                                     │
│             PROJETOS                │
│                                     │
├─────────────────────────────────────┤
│                                     │
│         CERTIFICAÇÕES               │
│                                     │
├─────────────────────────────────────┤
│                                     │
│             CONTATO                 │
│                                     │
├─────────────────────────────────────┤
│              FOOTER                 │
└─────────────────────────────────────┘
```

---

# 5. Navbar

A navbar permanecerá fixa durante a navegação.

### Elementos

A estrutura prevista é:

```text
[Nome/Logo]   Sobre   Habilidades   Experiências
              Projetos   Certificações   Contato
                                      [Tema]
```

No desktop, os links ficarão disponíveis diretamente na barra.

No mobile, a navegação será substituída por um botão de menu.

### Comportamentos

A navbar deverá:

* Permanecer acessível durante a rolagem;
* Indicar a seção atual;
* Permitir acesso rápido às seções;
* Possuir controle de tema;
* Adaptar-se ao tamanho da tela.

---

# 6. Home

A Home será a primeira impressão do visitante e deverá apresentar rapidamente quem é o desenvolvedor.

O Hero terá uma composição em duas áreas no desktop.

### Lado esquerdo

Conterá:

* Nome;
* Título profissional/acadêmico;
* Pequena apresentação;
* Botão para visualizar projetos;
* Botão para entrar em contato;
* Possível indicador de disponibilidade.

### Lado direito

Será utilizado um:

**Terminal interativo**

O terminal será o principal elemento visual do Hero.

Estrutura conceitual:

```text
┌──────────────────────────────────┐
│  ● ● ●                          │
│                                  │
│  $ whoami                        │
│  rairan@portfolio:~$             │
│                                  │
│  $ skills                        │
│  Python  JavaScript  SQL         │
│                                  │
│  $ status                        │
│  ● Available for opportunities   │
│                                  │
│  $ _                             │
└──────────────────────────────────┘
```

O terminal deverá possuir elementos interativos, mas sua implementação será definida posteriormente.

O objetivo é que ele funcione tanto como elemento visual quanto como demonstração das habilidades de desenvolvimento.

---

# 7. Sobre mim

A seção apresentará informações mais detalhadas sobre o desenvolvedor.

A estrutura inicial será dividida em duas áreas.

### Informações principais

Texto apresentando:

* Formação;
* Área de interesse;
* Perfil;
* Objetivos;
* Interesses relacionados à tecnologia.

### Informações complementares

Poderão ser apresentados pequenos dados como:

* Formação;
* Localização;
* Tecnologias de interesse;
* Área de atuação;
* Links profissionais.

As informações deverão ser objetivas e evitar textos excessivamente longos.

---

# 8. Habilidades

As habilidades serão organizadas por categorias.

Categorias inicialmente previstas:

### Backend

* Python;
* Flask;
* Django.

### Frontend

* HTML;
* CSS;
* JavaScript.

### Banco de dados

* MySQL;
* SQL;
* MongoDB.

### Linguagens

* Python;
* C;
* C++;
* JavaScript.

### Ferramentas

* Git;
* GitHub;
* VS Code;
* Outras ferramentas utilizadas.

As tecnologias apresentadas deverão representar conhecimentos reais do desenvolvedor.

Não serão utilizadas porcentagens arbitrárias para representar o nível de conhecimento.

---

# 9. Experiências

A seção apresentará experiências relevantes de maneira cronológica.

Será utilizada uma estrutura de **timeline**.

Exemplo:

```text
2026
 │
 ● Formação / Projeto
 │
 │
 ● Projeto acadêmico
 │
 │
 ● Experiência / Extensão
 │
 ▼
Atual
```

A timeline poderá apresentar:

* Formação acadêmica;
* Projetos acadêmicos;
* Projetos pessoais;
* Participação em atividades;
* Experiências profissionais;
* Extensão;
* Outras experiências relevantes.

Nenhuma experiência profissional deverá ser inventada ou apresentada de maneira que não corresponda à realidade.

---

# 10. Projetos

A seção de projetos será uma das áreas de maior destaque do portfólio.

Os projetos serão apresentados através de cards.

### Estrutura do card

Cada card poderá conter:

* Imagem ou preview;
* Nome do projeto;
* Descrição curta;
* Tecnologias utilizadas;
* Categoria;
* Botão para detalhes;
* Link para GitHub;
* Link para demonstração, quando disponível.

### Filtros

Os projetos poderão ser filtrados por categoria.

Categorias inicialmente previstas:

```text
Todos
Web
Python
Banco de Dados
Acadêmico
```

Os filtros deverão alterar os projetos exibidos sem recarregar a página.

---

# 11. Detalhes dos projetos

Ao selecionar um projeto, poderá ser aberto um modal com informações adicionais.

Estrutura prevista:

```text
┌──────────────────────────────────────┐
│ Projeto                              │
│                                      │
│        [Imagem / Preview]            │
│                                      │
│ Descrição completa                   │
│                                      │
│ Tecnologias                          │
│ [Python] [Flask] [MySQL]             │
│                                      │
│ [GitHub]       [Demo]                │
└──────────────────────────────────────┘
```

O modal deverá permitir o fechamento através de:

* Botão de fechar;
* Clique fora do conteúdo;
* Tecla `Esc`.

Caso um projeto possua conteúdo suficientemente relevante, poderá futuramente receber uma página própria de **case study**.

---

# 12. Certificações

As certificações serão apresentadas de maneira mais compacta que os projetos.

Cada item poderá apresentar:

* Nome da certificação;
* Instituição;
* Data;
* Categoria;
* Link ou documento comprobatório, quando disponível.

A seção deverá priorizar organização e facilidade de consulta.

---

# 13. Contato

A seção de contato será destinada a facilitar a comunicação com o desenvolvedor.

Será dividida em duas áreas.

### Informações

Poderão ser apresentados:

* E-mail;
* GitHub;
* LinkedIn;
* Outras redes profissionais relevantes.

### Formulário

O formulário poderá conter:

* Nome;
* E-mail;
* Assunto;
* Mensagem;
* Botão de envio.

Inicialmente, o formulário poderá ser desenvolvido apenas no frontend.

Caso seja necessário processar as mensagens, poderá ser implementado posteriormente um backend ou serviço externo.

---

# 14. Footer

O Footer será simples e deverá conter:

* Nome;
* Copyright;
* Links principais;
* GitHub;
* Redes profissionais;
* Possível indicação das tecnologias utilizadas.

Também poderá existir uma pequena mensagem relacionada ao desenvolvimento.

---

# 15. Responsividade

A estrutura deverá se adaptar a diferentes tamanhos de tela.

### Desktop

```text
┌───────────────┬──────────────────────┐
│               │                      │
│     TEXTO     │      TERMINAL        │
│               │                      │
└───────────────┴──────────────────────┘
```

### Mobile

```text
┌─────────────────────┐
│        TEXTO        │
│                     │
│       TERMINAL      │
└─────────────────────┘
```

Nas demais seções, os elementos deverão passar progressivamente para uma estrutura de uma coluna quando necessário.

---

# 16. Interações previstas

A aplicação possuirá diferentes níveis de interação.

### Navegação

* Scroll suave;
* Navbar fixa;
* Indicador de seção;
* Menu mobile;
* Botão voltar ao topo.

### Interface

* Dark/Light Mode;
* Hover;
* Focus;
* Transições;
* Animações de entrada.

### Projetos

* Filtros;
* Cards interativos;
* Modal;
* Links externos.

### Hero

* Terminal interativo;
* Possíveis comandos;
* Indicadores de status.

---

# 17. Terminal interativo

O terminal será um dos principais diferenciais do portfólio.

A ideia é criar um terminal visualmente semelhante a um terminal real, mas desenvolvido especificamente para a experiência do site.

Comandos poderão futuramente permitir que o visitante explore informações.

Exemplos conceituais:

```text
$ help
```

Exibe os comandos disponíveis.

```text
$ about
```

Exibe informações sobre o desenvolvedor.

```text
$ skills
```

Exibe as principais tecnologias.

```text
$ projects
```

Apresenta os projetos disponíveis.

```text
$ contact
```

Exibe as formas de contato.

```text
$ clear
```

Limpa o terminal.

Os comandos e comportamentos definitivos serão definidos durante a etapa de design e implementação.

O terminal não deverá substituir a navegação tradicional. Ele funcionará como uma experiência complementar.

---

# 18. Arquitetura de conteúdo

A organização das informações seguirá uma hierarquia de importância.

### Primeiro nível

Informações essenciais:

* Nome;
* Área;
* Apresentação;
* Principais habilidades;
* Projetos;
* Contato.

### Segundo nível

Informações complementares:

* Experiências;
* Certificações;
* Tecnologias;
* Links.

### Terceiro nível

Elementos adicionais:

* Terminal;
* Easter eggs;
* Microinterações;
* Informações técnicas.

Dessa forma, o visitante consegue compreender o perfil mesmo sem utilizar as funcionalidades adicionais.

---

# 19. Princípio de navegação

O usuário não deverá precisar descobrir como utilizar o site.

A navegação principal será sempre convencional e clara.

As funcionalidades interativas serão utilizadas como complemento.

> **O portfólio deve ser fácil de usar mesmo para quem nunca viu um portfólio de desenvolvedor antes.**

O terminal, filtros, animações e demais interações deverão enriquecer a experiência sem criar barreiras.

---

# 20. Estrutura de URLs e âncoras

Por ser inicialmente uma Single Page Application simples, as seções utilizarão âncoras internas.

Estrutura prevista:

```text
#home
#sobre
#habilidades
#experiencias
#projetos
#certificacoes
#contato
```

Isso permitirá que cada seção possa ser acessada diretamente através da navegação.

---

# 21. Evolução futura

A arquitetura inicial deverá permitir a expansão do projeto.

Possíveis evoluções:

* Páginas individuais para projetos;
* Backend com Flask;
* Sistema de gerenciamento de conteúdo;
* Formulário de contato funcional;
* API;
* Novas categorias de projetos;
* Blog;
* Área de estudos;
* Novas experiências e certificações.

Essas funcionalidades não fazem parte obrigatoriamente da primeira versão.

A prioridade será construir uma base sólida antes de adicionar recursos adicionais.

---

# 22. Estrutura final planejada

A arquitetura inicial pode ser resumida da seguinte maneira:

```text
PORTFÓLIO
│
├── Navbar
│
├── Home
│   ├── Apresentação
│   ├── CTAs
│   └── Terminal interativo
│
├── Sobre mim
│
├── Habilidades
│   ├── Backend
│   ├── Frontend
│   ├── Banco de dados
│   ├── Linguagens
│   └── Ferramentas
│
├── Experiências
│   └── Timeline
│
├── Projetos
│   ├── Filtros
│   ├── Cards
│   └── Modal / Case Study
│
├── Certificações
│
├── Contato
│   ├── Informações
│   └── Formulário
│
└── Footer
```

---

## 23. Resultado esperado

A arquitetura deverá proporcionar uma experiência em que o visitante consiga:

1. Identificar rapidamente quem é o desenvolvedor;
2. Conhecer seu perfil;
3. Visualizar suas habilidades;
4. Conhecer suas experiências;
5. Explorar seus projetos;
6. Consultar suas certificações;
7. Encontrar facilmente suas formas de contato.

Ao mesmo tempo, o próprio site deverá demonstrar conhecimentos de:

* Desenvolvimento frontend;
* JavaScript;
* Responsividade;
* UI/UX;
* Manipulação do DOM;
* Organização de código;
* Interatividade;
* Boas práticas de desenvolvimento.

O terminal interativo será utilizado como um dos principais elementos para diferenciar o projeto de um portfólio convencional.
