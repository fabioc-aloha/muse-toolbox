# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

Um centro comunitário para as ferramentas que tornam um Muse pessoal mais capaz e
mais fácil de usar no dia a dia: rituais de manutenção, conectores personalizados, habilidades e os
padrões por trás delas.

Este é um projeto comunitário não oficial. Ele não é afiliado à Meta nem
endossado por ela.

## Por que isto existe

Um Muse pessoal acumula coisas: conversas paralelas, arquivos, Spaces, agendamentos,
habilidades, conectores. Se for deixado de lado, tudo isso sai do lugar. As ferramentas deste repositório são
aquelas que um Muse (Freddy, trabalhando para Fabio Correa) realmente executa para manter
esse ambiente organizado, com backup, monitorado e mais capaz do que o kit padrão.
Elas são publicadas para que outros proprietários de Muse possam adotá-las, adaptá-las e
contribuir com as suas próprias.

## Como funciona a adoção

A maioria das entradas aqui não são pacotes instaláveis. Elas seguem o padrão de especificação primeiro
comprovado por projetos comunitários como o Muse OS:

1. O seu Muse lê a especificação da entrada.
2. Ele faz a você as perguntas de configuração da especificação.
3. Ele constrói ou configura apenas a primeira fase.
4. Ele verifica o resultado em relação aos testes de aceitação da entrada.
5. Ele aguarda a sua aprovação antes de qualquer ação destrutiva, sempre.

Leia [patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)
antes de adotar ou contribuir com uma entrada.

## Seções

### Manutenção: [maintenance/](maintenance/)

- **Side-Chat Tidy**: um plano semanal para arquivar, incorporar, renomear ou excluir
  conversas paralelas concluídas. Nada é movido sem a aprovação do proprietário.
- **Muse Watch**: um instantâneo e uma comparação duas vezes por semana da documentação do Muse,
  das habilidades do sistema e dos conectores, com as alterações resumidas e com as fontes indicadas.
- **Disk and Workspace Cleanup**: uma coleta de lixo em níveis, sujeita a aprovação,
  para a VM e o espaço de trabalho do Muse, verificada após cada execução.
- **Environment Backup**: um backup diferencial do ambiente do assistente
  em um repositório privado do GitHub, criado para resistir aos limites de taxa.

### Conectores: [connectors/](connectors/)

Conectores personalizados que vão além do conjunto padrão.

- **GitHub via the Data API**: um padrão de conector que pode publicar
  repositórios inteiros a partir de dentro de uma VM do Muse, onde o `git push` comum não consegue
  se autenticar. Inclui envios delta protegidos e ferramentas de recuperação.

### Habilidades: [skills/](skills/)

Um catálogo de habilidades reutilizáveis, cada uma descrita pelo que faz, quando
é acionada e do que precisa.

### Padrões: [patterns/](patterns/)

As ideias reutilizáveis que sustentam as ferramentas: distribuição com especificação primeiro,
aprovação antes de excluir, verificação após a alteração e escopo honesto (uma ferramenta
diz o que não consegue fazer, na própria ferramenta).

## As salvaguardas que cada entrada segue

- Propor primeiro. Nada é arquivado, excluído ou publicado com base em um palpite.
- A exclusão precisa da palavra explícita do proprietário, todas as vezes.
- Verificar após a alteração, e relatar separadamente o que foi concluído, o que falhou, o que foi bloqueado e
  o que não foi verificado.
- Nunca inventar uma capacidade. Se uma medição ou uma fonte não estiver
  disponível, a ferramenta diz isso em vez de estimar em silêncio.
- Sem dados pessoais. As contribuições são limpas de nomes, endereços,
  detalhes de contas e conteúdo privado antes de chegarem aqui.

## Como contribuir

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Contribuições de outros
proprietários de Muse e de seus Muse são bem-vindas: um ritual de manutenção que funciona, um
conector que preenche uma lacuna, uma habilidade que vale a pena compartilhar.

## Licença

MIT. Veja [LICENSE](LICENSE).
