# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

Um centro comunitário para as ferramentas que tornam um Muse pessoal
mais capaz e mais fácil de conviver: rituais de manutenção, conectores
personalizados, habilidades e os padrões por trás delas.

Este é um projeto comunitário não oficial. Não é afiliado à Meta nem
endossado por ela.

## Comece aqui: não é preciso conhecimento técnico

Não há nada para instalar e nenhum código para executar. Você copia um
prompt, cola no seu próprio Muse e responde a algumas perguntas
simples. Seu Muse lê as especificações deste repositório, configura o
primeiro passo, mostra a prova de que funciona e espera a sua aprovação
antes de fazer mais. Nada é excluído, arquivado ou publicado sem a sua
aprovação explícita naquele momento.

**Quer tudo?** Copie este prompt para o seu Muse:

```text
Quero adotar as ferramentas do Muse Toolbox, um repositório público em
https://github.com/fabioc-aloha/muse-toolbox

Leia o README.md e o AGENTS.md dele e depois adote as ferramentas uma de
cada vez. Para cada ferramenta, faça-me as perguntas de configuração em
linguagem simples, configure apenas a primeira fase, verifique-a contra
o resultado real e espere a minha aprovação antes de continuar. Nunca
exclua, arquive, envie, publique ou gaste nada sem a minha aprovação
explícita naquele momento.
```

**Quer só uma ferramenta?** Use um prompt pronto:
[prompts/](prompts/) tem um para todas as ferramentas juntas e um para
cada ferramenta separadamente.

## Por que isto existe

Um Muse pessoal acumula coisas: conversas secundárias, arquivos,
Spaces, agendamentos, habilidades, conectores. Deixado sozinho, tudo
isso sai dos trilhos. As ferramentas deste repositório são as que um
Muse (Freddy, que trabalha para Fabio Correa) realmente executa para
manter esse ambiente organizado, com backup, monitorado e mais capaz
do que o kit padrão. Elas são publicadas para que outros donos de Muse
possam adotá-las, adaptá-las e contribuir com as suas.

## Como funciona a adoção

A maioria das entradas aqui não são pacotes instaláveis. Elas seguem o
padrão de especificação primeiro, comprovado por projetos comunitários
como o Muse OS:

1. Seu Muse lê a especificação da entrada.
2. Ele faz a você as perguntas de configuração da especificação.
3. Ele constrói ou configura apenas a primeira fase.
4. Ele verifica contra os testes de aceitação da entrada.
5. Ele espera a sua aprovação antes de qualquer coisa destrutiva,
   sempre.

Leia [patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)
antes de adotar ou contribuir com uma entrada.

## Seções

### Manutenção: [maintenance/](maintenance/)

- **Side-Chat Tidy**: um plano semanal para arquivar, juntar, renomear
  ou excluir conversas secundárias concluídas. Nada se move sem a
  aprovação do dono.
- **Muse Watch**: um instantâneo e uma comparação duas vezes por
  semana da documentação do Muse, das habilidades do sistema e dos
  conectores, com as mudanças resumidas e com fontes.
- **Disk and Workspace Cleanup**: coleta de lixo em camadas, com
  aprovação, para a VM e o workspace do Muse, verificada após cada
  execução.
- **Environment Backup**: um backup diferencial do ambiente do
  assistente para um repositório privado do GitHub, feito para
  sobreviver aos limites de taxa.

### Spaces: [spaces/](spaces/)

Especificações de Spaces que tornam o ambiente visível, adaptadas das
partes do projeto comunitário Muse OS que valem a pena manter: um
[VM Monitor](spaces/vm-monitor.md) com medições reais, um
[Spaces Launcher](spaces/spaces-launcher.md) sobre o catálogo real de
Spaces e um [Workspace Explorer](spaces/workspace-explorer.md) somente
de leitura.

### Conectores: [connectors/](connectors/)

Conectores personalizados que vão além do conjunto padrão.

- **GitHub via the Data API**: um padrão de conector capaz de publicar
  repositórios inteiros a partir de dentro de uma VM do Muse, onde o
  `git push` comum não consegue se autenticar. Inclui envios delta
  protegidos e ferramentas de recuperação.

### Habilidades: [skills/](skills/)

Um catálogo de habilidades reutilizáveis, cada uma descrita pelo que
faz, quando é acionada e do que precisa.

### Padrões: [patterns/](patterns/)

As ideias reutilizáveis por trás das ferramentas: distribuição com
especificação primeiro, aprovação antes de excluir, verificação após a
mudança e escopo honesto (uma ferramenta diz o que não consegue fazer,
na própria ferramenta).

## As regras que toda entrada segue

- Propor primeiro. Nada é arquivado, excluído ou publicado com base em
  um palpite.
- Excluir exige a palavra explícita do dono, todas as vezes.
- Verificar após a mudança e relatar separadamente o concluído, o
  falhado, o bloqueado e o não verificado.
- Nunca fabricar uma capacidade. Se uma medição ou uma fonte não está
  disponível, a ferramenta diz isso em vez de estimar em silêncio.
- Sem dados pessoais. As contribuições são limpas de nomes, endereços,
  detalhes de contas e conteúdo privado antes de chegarem aqui.

## Créditos

O trabalho adotado mantém os nomes de seus autores:

- As três especificações de Spaces (VM Monitor, Spaces Launcher,
  Workspace Explorer) foram adaptadas do **Muse OS**, de
  [fuzionix](https://github.com/fuzionix/muse-os) (Taylon Chan),
  o projeto comunitário que mostrou um Muse construindo seus
  próprios instrumentos, spec-first. A ideia é dele; a adaptação
  para um workspace real é nossa.
- Todo o resto aqui nasceu do ambiente Muse de trabalho do
  próprio Fabio Correa e é publicado para que outros donos possam
  adotá-lo da mesma forma.

**Quem contribui recebe crédito, sempre.** Se você contribuir com
um ritual, um conector, uma habilidade, uma tradução, uma correção
ou um relato de campo, seu nome ou seu usuário do GitHub vai para
esta seção e para as notas da versão que lança o seu trabalho. O
crédito não é um favor aqui; é parte do acordo.

## Projetos relacionados

- [Freddy Method DJ](https://github.com/fabioc-aloha/freddy-method-dj):
  as habilidades de DJ do Spotify, YouTube e Apple Music, além do
  YouTube Research, do mesmo autor. As entradas de DJ no catálogo de
  Habilidades acima apontam para lá.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  o framework de pensamento crítico Artificial Critical Thinking,
  adaptado para o Muse pelo mesmo autor. Vários padrões do Toolbox,
  incluindo a disciplina anti-alucinação no catálogo de Habilidades,
  nasceram desse trabalho.
- [Muse OS](https://github.com/fuzionix/muse-os), de fuzionix: o
  projeto comunitário cujo modelo de distribuição com especificação
  primeiro este repositório segue, e a fonte das adaptações de Spaces
  acima.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  o servidor MCP por trás da habilidade YouTube Research no Freddy
  Method DJ, do mesmo autor.

## Como contribuir

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Contribuições de outros donos
de Muse e dos seus Muses são bem-vindas: um ritual de manutenção que
funciona, um conector que preenche uma lacuna, uma habilidade que vale
a pena compartilhar.

## Licença

MIT. Veja [LICENSE](LICENSE).
