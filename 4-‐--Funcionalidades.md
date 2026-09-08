# Funcionalidades 

## 1. Objetivo

Definir as funcionalidades que estarão presentes no portfólio, seus comportamentos esperados e sua prioridade dentro do desenvolvimento.

As funcionalidades deverão contribuir para pelo menos um dos seguintes objetivos:

* Melhorar a experiência do usuário;
* Facilitar a navegação;
* Apresentar informações de maneira mais eficiente;
* Demonstrar conhecimentos técnicos;
* Diferenciar o portfólio de uma página estática convencional.

Funcionalidades sem utilidade prática ou que prejudiquem a experiência não deverão ser implementadas apenas por efeito visual.

---

# 2. Classificação das funcionalidades

As funcionalidades serão divididas em três níveis:

### Essenciais

Funcionalidades necessárias para que a primeira versão do portfólio esteja completa.

### Interativas

Funcionalidades que melhoram a experiência e demonstram conhecimentos de desenvolvimento.

### Extras

Funcionalidades opcionais que poderão ser adicionadas após a versão principal estar concluída.

---

# 3. Dark Mode e Light Mode

O usuário poderá alternar entre os temas claro e escuro.

### Comportamento

Ao selecionar um tema:

1. A interface deverá alterar suas cores;
2. A transição deverá ser suave;
3. A preferência deverá ser armazenada;
4. Ao retornar ao site, o tema escolhido deverá ser recuperado.

A implementação poderá utilizar **CSS Variables** e **LocalStorage**.

### Prioridade

**Essencial**

---

# 4. Navegação por rolagem suave

Os links da navbar deverão direcionar o usuário para as respectivas seções utilizando rolagem suave.

Exemplo:

```text
Projetos
   ↓
#projetos
```

A rolagem deverá ser natural e não causar deslocamentos bruscos.

### Prioridade

**Essencial**

---

# 5. Navbar fixa

A navbar permanecerá disponível durante a navegação.

Ela deverá permitir acesso rápido às principais seções.

Durante a rolagem, poderá apresentar pequenas alterações visuais, como:

* Redução de altura;
* Alteração de transparência;
* Sombra ou borda;
* Destaque da seção atual.

As alterações deverão ser discretas.

### Prioridade

**Essencial**

---

# 6. Indicador da seção atual

A navbar poderá identificar automaticamente qual seção está sendo visualizada.

Exemplo:

```text
Sobre   Habilidades   Projetos   Contato
         ───────────
```

O indicador poderá ser implementado utilizando **Intersection Observer**.

O objetivo é melhorar a orientação do visitante durante a navegação.

### Prioridade

**Interativa**

---

# 7. Menu responsivo

Em dispositivos menores, os links da navbar serão substituídos por um menu compacto.

Exemplo:

```text
┌─────────────────────────────┐
│ Rairan                 ☰   │
└─────────────────────────────┘
```

Ao abrir:

```text
┌─────────────────────────────┐
│ Sobre                       │
│ Habilidades                 │
│ Experiências                │
│ Projetos                    │
│ Certificações               │
│ Contato                     │
└─────────────────────────────┘
```

O menu deverá fechar após a seleção de uma seção.

### Prioridade

**Essencial**

---

# 8. Terminal interativo

O terminal será uma das principais funcionalidades do projeto.

Ele ficará localizado no Hero e funcionará como elemento visual e interativo.

### Objetivos

O terminal deverá:

* Reforçar a identidade tecnológica;
* Demonstrar conhecimento de JavaScript;
* Permitir interação do visitante;
* Apresentar informações de maneira diferente;
* Funcionar como diferencial do portfólio.

### Comandos previstos

```text
help
about
skills
projects
experience
contact
clear
```

### Exemplo

```text
$ help

Available commands:

about       Sobre o desenvolvedor
skills      Habilidades
projects    Projetos
experience  Experiências
contact     Contato
clear       Limpar terminal
help        Mostrar comandos
```

### Comportamento

O terminal deverá:

* Aceitar entrada do usuário;
* Exibir o comando digitado;
* Processar o comando;
* Apresentar uma resposta;
* Permitir novos comandos;
* Informar quando um comando não existir.

Exemplo:

```text
$ hello

Command not found.

Type "help" to see available commands.
```

### Prioridade

**Interativa — Alta**

---

# 9. Filtro de projetos

Os projetos poderão ser filtrados por categoria.

Categorias inicialmente previstas:

```text
Todos
Web
Python
Banco de Dados
Acadêmico
```

Ao selecionar uma categoria, somente os projetos correspondentes deverão ser exibidos.

O filtro deverá funcionar sem recarregar a página.

### Exemplo

```text
[Todos] [Web] [Python] [Banco de Dados]
```

### Prioridade

**Interativa**

---

# 10. Modal de projetos

Ao selecionar um projeto, será possível abrir uma janela com informações detalhadas.

O modal poderá apresentar:

* Nome;
* Imagem;
* Descrição;
* Problema abordado;
* Solução desenvolvida;
* Tecnologias;
* Principais funcionalidades;
* GitHub;
* Demonstração.

### Fechamento

O modal deverá poder ser fechado através de:

* Botão de fechar;
* Clique fora da janela;
* Tecla `Esc`.

Durante a abertura, o fundo da página deverá permanecer controlado para evitar interação acidental com o conteúdo atrás do modal.

### Prioridade

**Interativa — Alta**

---

# 11. Animações de entrada

As seções poderão possuir animações discretas durante a entrada na tela.

Exemplos:

* Fade;
* Pequeno deslocamento vertical;
* Aparecimento progressivo.

A implementação poderá utilizar **Intersection Observer** e CSS.

As animações deverão ser rápidas e discretas.

### Prioridade

**Interativa**

---

# 12. Microinterações

Pequenas interações serão utilizadas para melhorar a percepção de qualidade da interface.

Exemplos:

* Hover nos cards;
* Alteração dos botões;
* Feedback ao clicar;
* Animação de ícones;
* Transição de links;
* Feedback de seleção de filtros.

As microinterações deverão possuir propósito.

### Prioridade

**Interativa**

---

# 13. Botão voltar ao topo

Após determinado ponto da página, um botão poderá aparecer permitindo retornar rapidamente ao início.

Exemplo:

```text
                    ↑
```

Ao clicar, a página deverá retornar ao Hero através de rolagem suave.

### Prioridade

**Essencial**

---

# 14. Download do currículo

O portfólio deverá disponibilizar uma opção para visualizar ou baixar o currículo.

O botão poderá estar localizado no Hero e/ou na seção Sobre.

Exemplo:

**Baixar currículo ↓**

O arquivo deverá ser mantido atualizado e disponibilizado em formato adequado.

### Prioridade

**Essencial**

---

# 15. Links externos

O site deverá disponibilizar links para plataformas profissionais e projetos.

Possíveis links:

* GitHub;
* LinkedIn;
* E-mail;
* Demonstrações dos projetos;
* Outras plataformas relevantes.

Links externos deverão possuir indicação visual quando necessário.

### Prioridade

**Essencial**

---

# 16. Formulário de contato

O formulário permitirá que o visitante envie uma mensagem.

Campos previstos:

```text
Nome
E-mail
Assunto
Mensagem
```

Botão:

**Enviar mensagem**

### Validações

O formulário deverá verificar:

* Campos obrigatórios;
* Formato do e-mail;
* Tamanho mínimo da mensagem;
* Campos preenchidos corretamente.

Também deverá apresentar feedback ao usuário.

Exemplo:

```text
✓ Mensagem enviada com sucesso.
```

ou:

```text
✕ Verifique os campos preenchidos.
```

### Backend

Inicialmente será avaliada a possibilidade de utilizar somente frontend ou um serviço externo.

Um backend com Flask somente será implementado se houver uma necessidade real.

### Prioridade

**Interativa — Alta**

---

# 17. Indicador de disponibilidade

O Hero poderá apresentar um pequeno indicador de status.

Exemplo:

```text
● Disponível para oportunidades
```

Esse elemento poderá utilizar uma pequena animação para indicar o estado.

O status deverá ser atualizado manualmente quando necessário.

### Prioridade

**Extra**

---

# 18. Indicador de progresso da página

Poderá existir um indicador mostrando quanto da página já foi percorrido.

Exemplo:

```text
━━━━━━━━━━━━━━──────  72%
```

O indicador poderá ficar no topo da página.

Sua implementação poderá utilizar JavaScript para calcular a posição do scroll.

### Prioridade

**Extra**

---

# 19. Animação de texto

Alguns textos poderão possuir pequenas animações.

Possibilidades:

* Texto sendo digitado;
* Alternância entre funções;
* Terminal simulando escrita.

Entretanto, essa funcionalidade deverá ser utilizada com moderação.

O texto principal do portfólio não deverá depender de animações para ser compreendido.

### Prioridade

**Extra**

---

# 20. Easter Eggs

Poderão existir pequenas interações escondidas no site.

Exemplos:

* Comandos secretos no terminal;
* Mensagens especiais;
* Pequenas interações descobertas pelo usuário;
* Referências relacionadas à programação.

Os Easter Eggs deverão ser opcionais e não poderão interferir na navegação.

### Prioridade

**Extra**

---

# 21. Acessibilidade

As funcionalidades deverão considerar acessibilidade desde o desenvolvimento.

Entre os requisitos:

* Navegação por teclado;
* Foco visível;
* Textos alternativos em imagens;
* Labels nos formulários;
* Contraste adequado;
* Botões identificáveis;
* Compatibilidade com leitores de tela quando possível;
* Respeito à preferência `prefers-reduced-motion`.

As funcionalidades interativas não deverão depender exclusivamente de efeitos visuais.

### Prioridade

**Essencial**

---

# 22. Persistência de preferências

As preferências que fizerem sentido poderão ser armazenadas no navegador.

Inicialmente:

* Tema escolhido.

Outras preferências somente serão armazenadas caso exista uma necessidade real.

A tecnologia prevista será:

**LocalStorage**

### Prioridade

**Essencial**

---

# 23. Comportamento em caso de erro

As funcionalidades interativas deverão apresentar feedback adequado quando algo não funcionar.

Exemplos:

### Terminal

```text
$ teste

Command not found.
Type "help" for available commands.
```

### Formulário

```text
Não foi possível enviar a mensagem.
Tente novamente.
```

### Links

Links indisponíveis não deverão ser apresentados como se estivessem funcionando.

O objetivo é evitar que o usuário fique sem saber o que aconteceu.

---

# 24. Priorização

As funcionalidades serão organizadas da seguinte maneira:

### Primeira prioridade — Obrigatórias

* Dark Mode;
* Light Mode;
* Scroll suave;
* Navbar fixa;
* Menu mobile;
* Responsividade;
* Acessibilidade básica;
* Cards de projetos;
* Links externos;
* Download do currículo;
* Botão voltar ao topo;
* Persistência do tema.

### Segunda prioridade — Diferenciais

* Terminal interativo;
* Filtro de projetos;
* Modal de projetos;
* Indicador da seção atual;
* Microinterações;
* Animações de entrada;
* Formulário de contato.

### Terceira prioridade — Extras

* Indicador de progresso;
* Animação de texto;
* Indicador de disponibilidade;
* Easter Eggs;
* Página individual de projetos;
* Outras funcionalidades experimentais.

---

# 25. Regra para funcionalidades extras

Novas funcionalidades poderão ser adicionadas durante o desenvolvimento.

Entretanto, antes da implementação deverá ser analisado:

1. Qual problema a funcionalidade resolve?
2. Ela melhora a experiência do usuário?
3. Ela demonstra alguma habilidade relevante?
4. Ela aumenta significativamente a complexidade?
5. Ela pode prejudicar desempenho ou acessibilidade?

Caso a resposta não justifique sua implementação, a funcionalidade deverá ser descartada.

> **O objetivo não é ter o maior número de funcionalidades, mas ter funcionalidades que façam sentido.**

---

# 26. Resultado esperado

Ao final da implementação, o portfólio deverá ser mais do que uma página estática.

O visitante deverá conseguir:

* Navegar facilmente;
* Alternar entre temas;
* Explorar projetos;
* Filtrar projetos;
* Visualizar detalhes;
* Interagir com o terminal;
* Consultar habilidades e experiências;
* Baixar o currículo;
* Entrar em contato;
* Utilizar o site confortavelmente em diferentes dispositivos.

Ao mesmo tempo, o projeto deverá demonstrar conhecimentos de:

* HTML;
* CSS;
* JavaScript;
* DOM;
* Eventos;
* LocalStorage;
* Intersection Observer;
* Responsividade;
* Acessibilidade;
* Organização de componentes;
* Experiência do usuário.

A implementação deverá priorizar qualidade, clareza e propósito em vez de quantidade de funcionalidades.
