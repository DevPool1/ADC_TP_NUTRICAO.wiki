Esta página descreve o fluxo de trabalho Git (Gitflow) e as políticas de desenvolvimento a seguir neste projeto, conforme os requisitos da UC e as boas práticas de documentação interna.

## Branches Principais

* **main**: Este é o ramo que reflete a versão estável e "em produção" do nosso projeto. Ninguém pode fazer push direto para este ramo.

* **develop**: Este é o nosso ramo principal de integração. Todo o novo código é testado e integrado aqui antes de ir para o main.

## Feature Branches

Todo o trabalho de desenvolvimento é feito em feature branches.

Nunca se trabalha diretamente em main ou develop.

Para começar uma nova tarefa (uma User Story do backlog), deve-se criar um novo ramo a partir do develop.

Convenção de Nomes: Os ramos devem ter o prefixo feature/ 

```txt
Exemplo: feature/user-registration
```

### 3. Processo

Este é o ciclo de vida de cada funcionalidade:

1. Atribuir a Issue: O programador vai ao GitHub Issues, escolhe uma tarefa e atribui-a a si mesmo (requisito de "issue tracking" ), que são os user stories criados no TP1.
2. Sincronizar: Antes de começar, garantir que o develop local está atualizado: 
```bash 
git checkout develop git pull origin develop 
```
3. Criar o Ramo: 
```bash 
git checkout -b feature/user-registration 
```
4. Desenvolver e Fazer Commits: * O trabalho é feito neste ramo. * Os commits devem ser pequenos e tem que ter mensagens claras.
5. Abrir um Pull Request : * Quando a funcionalidade está pronta, faz-se push do ramo para o servidor remoto: 
```bash 
git push origin feature/5-user-registration
```
> No GitHub, abre-se um Pull Request de feature/user-registration para a branch develop. 

6. Revisão de Código: * Pelo menos um outro membro da equipa (que não o autor do código) deve rever o PR. Isto garante "múltiplos utilizadores a fazer commit" e merges. 

7. Fazer o Merge: * Após a aprovação, o PR é "merged" para o develop. * O ramo feature pode ser apagado, neste caso mantem-se para posterior avaliação.