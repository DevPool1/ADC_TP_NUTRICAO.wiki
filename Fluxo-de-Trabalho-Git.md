Esta página descreve o fluxo de trabalho Git e as políticas de desenvolvimento a seguir neste projeto.

## 1. **Branches Principais**

***main***: Este é o ramo que reflete a versão estável e "em produção" do nosso projeto. Ninguém pode fazer push diretamente para este ramo. O merge para main acontece periodicamente, apos uma data de funcionalidades implementadas.

***develop***: Este é o nosso ramo principal de integração. Todo o novo código é testado e integrado aqui antes de ir para o main.

## 2. **Feature Branches**
Todo o trabalho de desenvolvimento é feito em feature branches.

Nunca se trabalha diretamente em main, nem no develop, somente para criação de estrutura.

Para começar uma nova tarefa (uma User Story do backlog), deve-se criar um novo ramo a partir do develop.

Convenção de Nomes: Os ramos devem ter o prefixo feature/....

**Exemplo: feature/5-user-registration**

## 3. **O Processo**
Este é o ciclo de vida de cada funcionalidade:

Atribuir a Issue: O colaborador vai ao GitHub Issues, escolhe uma tarefa e atribui-a a si mesmo.

Sincronizar: Antes de começar, garantir que o develop local está atualizado:

```Bash
git checkout develop
git pull origin develop
```
Criar o ramo:

```Bash
git checkout -b feature/user-registration
```

Desenvolver e Fazer Commits:

O trabalho é feito neste ramo.

Exemplo de mensagem: feat: Adiciona função de registo de utilizador (Closes #5)

Abrir um Pull Request (PR):

Quando a funcionalidade está pronta, faz-se push do ramo:

```Bash
git push origin feature/5-user-registration
```

No GitHub, abre-se um Pull Request (PR) de feature/user-registration para develop.

Revisão de Código :

Pelo menos um outro membro da equipa (que não o autor do código) deve rever o PR.

A revisão serve para garantir a qualidade do código e partilhar conhecimento.

Fazer o Merge:

Após a aprovação, o PR é "merged" para o develop.

