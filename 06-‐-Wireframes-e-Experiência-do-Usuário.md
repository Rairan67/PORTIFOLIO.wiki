# Portfólio — Wireframes e Experiência do Usuário

## 1. Objetivo

Definir a disposição visual dos elementos do portfólio antes do início da implementação.

Os wireframes serão utilizados para estabelecer:

* Hierarquia das informações;
* Posicionamento dos elementos;
* Organização das seções;
* Fluxo de navegação;
* Comportamento em diferentes dispositivos;
* Relação entre conteúdo e funcionalidades.

Nesta etapa, o foco será a estrutura e a experiência do usuário, não os detalhes visuais finais.

---

# 2. Estrutura geral

O portfólio seguirá uma estrutura vertical de página única.

```text
┌──────────────────────────────────────────┐
│                 NAVBAR                   │
├──────────────────────────────────────────┤
│                                          │
│                  HERO                    │
│                                          │
├──────────────────────────────────────────┤
│                                          │
│               SOBRE MIM                  │
│                                          │
├──────────────────────────────────────────┤
│                                          │
│              HABILIDADES                 │
│                                          │
├──────────────────────────────────────────┤
│                                          │
│             EXPERIÊNCIAS                 │
│                                          │
├──────────────────────────────────────────┤
│                                          │
│                PROJETOS                  │
│                                          │
├──────────────────────────────────────────┤
│                                          │
│             CERTIFICAÇÕES                │
│                                          │
├──────────────────────────────────────────┤
│                                          │
│                CONTATO                   │
│                                          │
├──────────────────────────────────────────┤
│                 FOOTER                   │
└──────────────────────────────────────────┘
```

Cada seção deverá possuir espaçamento suficiente para criar uma separação visual clara.

---

# 3. Grid principal

O conteúdo deverá possuir uma largura máxima para evitar que textos e componentes ocupem toda a largura da tela.

Estrutura conceitual:

```text
┌──────────────────────────────────────────────────┐
│                  Tela inteira                    │
│                                                  │
│      ┌────────────────────────────────────┐      │
│      │            CONTEÚDO                │      │
│      │                                    │      │
│      │          largura máxima            │      │
│      │                                    │      │
│      └────────────────────────────────────┘      │
│                                                  │
└──────────────────────────────────────────────────┘
```

A largura máxima prevista será aproximadamente entre **1200px e 1280px**.

Em telas menores, o conteúdo deverá ocupar a largura disponível respeitando margens laterais.

---

# 4. Hero

O Hero será a seção de maior destaque inicial.

No desktop, será utilizada uma composição de duas colunas.

```text
┌──────────────────────────────────────────────────┐
│                                                  │
│  Olá, eu sou                                    │
│                                                  │
│  [NOME]                         ┌──────────────┐  │
│                                 │              │  │
│  [TÍTULO]                       │   TERMINAL   │  │
│                                 │              │  │
│  Breve apresentação             │              │  │
│                                 └──────────────┘  │
│  [Projetos] [Contato]                            │
│                                                  │
│                    ↓ Scroll                     │
└──────────────────────────────────────────────────┘
```

### Proporção

A divisão inicial poderá utilizar aproximadamente:

```text
Texto       50%
Terminal    50%
```

A proporção poderá ser ajustada durante o desenvolvimento.

---

# 5. Terminal do Hero

O terminal será o elemento visual principal da primeira seção.

Ele deverá parecer integrado ao layout e não apenas uma caixa colocada ao lado do texto.

Estrutura inicial:

```text
┌─────────────────────────────────────┐
│ ● ● ●                              │
│                                     │
│ $ whoami                            │
│                                     │
│ Rairan Pereira                     │
│ Software Developer                 │
│                                     │
│ $ skills                            │
│                                     │
│ Python · JavaScript · SQL          │
│                                     │
│ $ _                                 │
└─────────────────────────────────────┘
```

O terminal poderá possuir:

* Cabeçalho;
* Indicadores visuais;
* Área de saída;
* Linha de comando;
* Cursor;
* Histórico de comandos.

A quantidade de informação exibida inicialmente deverá ser limitada para evitar excesso visual.

---

# 6. Hero — chamadas para ação

Os principais botões ficarão próximos à apresentação.

Estrutura:

```text
[ Ver projetos ]   [ Entrar em contato ]
```

O primeiro botão deverá direcionar para a seção de projetos.

O segundo deverá direcionar para a seção de contato.

O currículo poderá ser disponibilizado como uma terceira ação, porém sem competir visualmente com as ações principais.

---

# 7. Sobre mim

A seção será organizada inicialmente em duas colunas.

```text
┌──────────────────────────────────────────────────┐
│ Sobre mim                                        │
│                                                  │
│ ┌──────────────────────┐ ┌────────────────────┐ │
│ │                      │ │                    │ │
│ │      TEXTO           │ │  INFORMAÇÕES       │ │
│ │                      │ │                    │ │
│ │      SOBRE           │ │  Formação          │ │
│ │      O PERFIL        │ │  Foco              │ │
│ │                      │ │  Tecnologias       │ │
│ │                      │ │  Localização       │ │
│ └──────────────────────┘ └────────────────────┘ │
└──────────────────────────────────────────────────┘
```

O texto deverá ocupar maior espaço que as informações complementares.

---

# 8. Habilidades

As habilidades serão apresentadas através de categorias.

Estrutura inicial:

```text
┌──────────────────────────────────────────────────┐
│ Habilidades                                      │
│                                                  │
│ ┌────────────┐ ┌────────────┐ ┌────────────┐   │
│ │ FRONTEND   │ │ BACKEND    │ │ DATABASE   │   │
│ │            │ │            │ │            │   │
│ │ HTML       │ │ Python     │ │ SQL        │   │
│ │ CSS        │ │ Flask      │ │ MySQL      │   │
│ │ JavaScript │ │ Django     │ │ MongoDB    │   │
│ └────────────┘ └────────────┘ └────────────┘   │
│                                                  │
│ ┌────────────┐ ┌────────────┐                   │
│ │ LINGUAGENS │ │ FERRAMENTAS│                   │
│ │            │ │            │                   │
│ │ Python     │ │ Git        │                   │
│ │ C          │ │ GitHub     │                   │
│ │ C++        │ │ VS Code    │                   │
│ └────────────┘ └────────────┘                   │
└──────────────────────────────────────────────────┘
```

O número de colunas poderá variar de acordo com a quantidade final de categorias.

---

# 9. Experiências

A seção utilizará uma timeline vertical.

```text
┌──────────────────────────────────────────────────┐
│ Experiências                                     │
│                                                  │
│ 2026 ──●──────────────────────────────────────   │
│        │                                         │
│        │ Formação / experiência                  │
│        │ Descrição                               │
│        │                                         │
│ 2026 ──●──────────────────────────────────────   │
│        │                                         │
│        │ Projeto / atividade                     │
│        │ Descrição                               │
│        │                                         │
│        ●                                         │
└──────────────────────────────────────────────────┘
```

Cada item poderá apresentar:

* Data ou período;
* Título;
* Instituição/contexto;
* Descrição;
* Tecnologias, quando relevantes.

A timeline deverá priorizar legibilidade em vez de excesso de elementos gráficos.

---

# 10. Projetos

Os projetos terão uma área de destaque.

Antes dos cards haverá o título e os filtros.

```text
┌──────────────────────────────────────────────────┐
│ Projetos                                         │
│                                                  │
│ Alguns projetos que desenvolvi.                  │
│                                                  │
│ [Todos] [Web] [Python] [Banco] [Acadêmico]       │
│                                                  │
│ ┌────────────┐ ┌────────────┐ ┌────────────┐    │
│ │            │ │            │ │            │    │
│ │  IMAGEM    │ │  IMAGEM    │ │  IMAGEM    │    │
│ │            │ │            │ │            │    │
│ │ Projeto 1  │ │ Projeto 2  │ │ Projeto 3  │    │
│ │ Descrição  │ │ Descrição  │ │ Descrição  │    │
│ │ [Tags]     │ │ [Tags]     │ │ [Tags]     │    │
│ │ Detalhes → │ │ Detalhes → │ │ Detalhes → │    │
│ └────────────┘ └────────────┘ └────────────┘    │
│                                                  │
└──────────────────────────────────────────────────┘
```

No desktop, será utilizado inicialmente um grid de três colunas.

---

# 11. Card de projeto

Cada card deverá possuir uma hierarquia clara.

```text
┌──────────────────────────────┐
│                              │
│          PREVIEW             │
│                              │
├──────────────────────────────┤
│                              │
│ Nome do projeto              │
│                              │
│ Descrição curta do projeto   │
│                              │
│ [Python] [Flask] [MySQL]     │
│                              │
│ Ver detalhes →               │
└──────────────────────────────┘
```

A imagem/preview deverá ocupar uma área relevante do card.

O conteúdo textual deverá permanecer curto.

---

# 12. Modal de projeto

Ao clicar em um projeto, será aberta uma janela sobre a página.

```text
              ┌──────────────────────────────┐
              │ Projeto                  [X] │
              │                              │
              │       [IMAGEM]               │
              │                              │
              │ Descrição completa           │
              │                              │
              │ Objetivo                     │
              │ Solução                      │
              │                              │
              │ Tecnologias                  │
              │ [Python] [Flask] [SQL]       │
              │                              │
              │ [GitHub]       [Demo]        │
              └──────────────────────────────┘
```

O conteúdo externo ao modal deverá ficar visualmente em segundo plano.

No mobile, o modal poderá ocupar praticamente toda a tela.

---

# 13. Certificações

As certificações terão uma estrutura mais compacta.

```text
┌──────────────────────────────────────────────────┐
│ Certificações                                    │
│                                                  │
│ ┌──────────────────┐ ┌──────────────────┐       │
│ │ Certificação     │ │ Certificação     │       │
│ │                  │ │                  │       │
│ │ Instituição      │ │ Instituição      │       │
│ │ Data             │ │ Data             │       │
│ │                  │ │                  │       │
│ │ Ver certificado →│ │ Ver certificado →│       │
│ └──────────────────┘ └──────────────────┘       │
└──────────────────────────────────────────────────┘
```

Caso existam muitas certificações, o layout poderá ser expandido ou receber filtros.

---

# 14. Contato

A seção será dividida em duas áreas.

```text
┌──────────────────────────────────────────────────┐
│ Contato                                          │
│                                                  │
│ ┌──────────────────────┐ ┌────────────────────┐ │
│ │                      │ │                    │ │
│ │ Vamos conversar?     │ │ Nome               │ │
│ │                      │ │ E-mail             │ │
│ │ E-mail               │ │ Assunto            │ │
│ │ GitHub               │ │ Mensagem           │ │
│ │ LinkedIn             │ │                    │ │
│ │                      │ │ [Enviar mensagem]  │ │
│ └──────────────────────┘ └────────────────────┘ │
└──────────────────────────────────────────────────┘
```

O formulário deverá ser simples e não exigir informações desnecessárias.

---

# 15. Footer

O Footer terá uma estrutura simples.

```text
┌──────────────────────────────────────────────────┐
│                                                  │
│ Rairan                                           │
│                                                  │
│ Desenvolvido por [nome]                          │
│                                                  │
│ GitHub · LinkedIn · E-mail                       │
│                                                  │
│ © 2026                                            │
│                                                  │
└──────────────────────────────────────────────────┘
```

O botão voltar ao topo poderá ficar próximo ao final da página.

---

# 16. Wireframe mobile

No mobile, todas as seções deverão ser adaptadas para uma coluna.

### Hero

```text
┌────────────────────────────┐
│                            │
│ Olá, eu sou                │
│                            │
│ NOME                       │
│                            │
│ TÍTULO                     │
│                            │
│ Breve apresentação         │
│                            │
│ [Ver projetos]             │
│ [Contato]                  │
│                            │
│ ┌────────────────────────┐ │
│ │      TERMINAL          │ │
│ │                        │ │
│ │ $ whoami               │ │
│ │ $ skills               │ │
│ │ $ _                    │ │
│ └────────────────────────┘ │
│                            │
└────────────────────────────┘
```

### Seções

```text
SOBRE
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
```

Elementos que ocupavam duas ou três colunas no desktop deverão ser reorganizados verticalmente.

---

# 17. Mobile — Projetos

Os cards serão apresentados em uma única coluna.

```text
┌────────────────────────────┐
│         PREVIEW            │
│                            │
│ Projeto 1                  │
│ Descrição                  │
│ [Tags]                     │
│ Ver detalhes →             │
└────────────────────────────┘

┌────────────────────────────┐
│         PREVIEW            │
│                            │
│ Projeto 2                  │
│ Descrição                  │
│ [Tags]                     │
│ Ver detalhes →             │
└────────────────────────────┘
```

Os filtros poderão possuir rolagem horizontal caso não exista espaço suficiente.

---

# 18. Mobile — Terminal

O terminal deverá permanecer como elemento importante do Hero, mas sua largura será adaptada à tela.

Ele deverá:

* Evitar overflow horizontal;
* Utilizar tamanho de fonte adequado;
* Permitir interação por toque;
* Manter os comandos legíveis;
* Possuir área de interação confortável.

O terminal não deverá obrigar o usuário a utilizar zoom ou rolagem horizontal.

---

# 19. Navegação do usuário

A experiência principal será:

```text
                    INÍCIO
                      │
                      ▼
                   HERO
                      │
                      ▼
                 SOBRE MIM
                      │
                      ▼
                HABILIDADES
                      │
                      ▼
                EXPERIÊNCIAS
                      │
                      ▼
                  PROJETOS
                      │
                      ▼
               CERTIFICAÇÕES
                      │
                      ▼
                   CONTATO
                      │
                      ▼
                   FOOTER
```

Entretanto, o usuário poderá interromper esse fluxo a qualquer momento através da navbar.

---

# 20. Chamadas para ação

As principais chamadas para ação serão distribuídas estrategicamente.

### Hero

* Ver projetos;
* Entrar em contato;
* Baixar currículo.

### Projetos

* Ver detalhes;
* GitHub;
* Demo.

### Contato

* Enviar mensagem.

A quantidade de CTAs deverá ser controlada para evitar competição entre ações.

---

# 21. Hierarquia visual

A hierarquia das informações seguirá aproximadamente:

```text
NOME / IDENTIDADE
        ↓
ÁREA / PROFISSÃO
        ↓
APRESENTAÇÃO
        ↓
PROJETOS
        ↓
HABILIDADES
        ↓
EXPERIÊNCIAS
        ↓
CERTIFICAÇÕES
        ↓
CONTATO
```

O Hero deverá causar impacto inicial, enquanto os projetos deverão receber grande destaque durante a exploração do site.

---

# 22. Experiência de navegação

O usuário deverá perceber uma progressão natural durante a página.

### Primeiro momento

**Conhecer**

O Hero apresenta o desenvolvedor.

### Segundo momento

**Entender**

A seção Sobre apresenta o perfil.

### Terceiro momento

**Avaliar**

Habilidades e experiências demonstram conhecimento.

### Quarto momento

**Explorar**

Projetos permitem verificar o conhecimento na prática.

### Quinto momento

**Validar**

Certificações complementam as informações.

### Sexto momento

**Conectar**

O visitante encontra os meios de contato.

---

# 23. Elementos que não deverão aparecer no wireframe final

O wireframe não deverá ser sobrecarregado com elementos puramente decorativos.

Evitar como elementos estruturais:

* Partículas excessivas;
* Grandes imagens de fundo;
* Gradientes dominantes;
* Elementos 3D sem função;
* Animações representadas como componentes;
* Decorações que dificultem a leitura.

Esses elementos poderão ser avaliados posteriormente durante o design visual.

---

# 24. Decisões tomadas

Nesta etapa ficam definidas as seguintes decisões:

* Página única;
* Navbar fixa;
* Hero em duas colunas no desktop;
* Terminal interativo como elemento principal do Hero;
* Layout predominantemente em uma coluna no mobile;
* Sobre Mim em duas áreas;
* Habilidades em cards categorizados;
* Experiências em timeline;
* Projetos em grid;
* Filtros de projetos;
* Modal para detalhes;
* Certificações em cards compactos;
* Contato dividido entre informações e formulário;
* Footer simples;
* Scroll suave;
* Botão voltar ao topo.

---

# 25. Resultado esperado

O wireframe deverá servir como referência estrutural para a próxima etapa de design.

A partir dele será possível definir:

* Dimensões dos componentes;
* Espaçamentos;
* Cores;
* Tipografia;
* Bordas;
* Ícones;
* Animações;
* Estados de interação;
* Breakpoints;
* Detalhes visuais.

A implementação não deverá começar antes que a estrutura visual esteja suficientemente definida.

> **O objetivo desta etapa é transformar a ideia do portfólio em uma estrutura visual clara, permitindo que o desenvolvimento seja realizado com menos decisões improvisadas.**
