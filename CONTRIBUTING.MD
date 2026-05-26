# 🤝 Guia de Contribuição

## Regras Gerais

1. **Nunca faça push direto na `main`** — sempre use branches e Pull Requests
2. **Commits pequenos e frequentes** — cada commit deve representar uma mudança lógica
3. **Mensagens de commit claras** — siga o padrão Conventional Commits
4. **Sempre atualize sua branch** antes de abrir um PR

## Fluxo de Trabalho

1. Atualize sua `main`: `git pull origin main`
2. Crie sua branch: `git checkout -b feature/sua-feature`
3. Trabalhe e faça commits
4. Push: `git push origin feature/sua-feature`
5. Abra um Pull Request no GitHub
6. Solicite revisão de pelo menos 1 colega
7. Após aprovação, faça merge pela interface do GitHub

## Padrão de Commits

- `feat:` nova funcionalidade ou análise
- `fix:` correção de erro
- `docs:` documentação
- `data:` adição/modificação de dados
- `refactor:` refatoração de código
- `style:` formatação (sem mudança de lógica)

## Revisão de Código (Code Review)

Ao revisar o PR de um colega, verifique:
- [ ] O código roda sem erros?
- [ ] A análise faz sentido?
- [ ] Os gráficos estão legíveis?
- [ ] A documentação foi atualizada?
- [ ] Segue o padrão de nomenclatura do projeto?

## Resolução de Conflitos

Se houver conflitos ao fazer merge:
1. Atualize sua branch: `git pull origin main`
2. Resolva os conflitos manualmente
3. Faça commit da resolução
4. Avise a equipe no grupo

## Comunicação

- Use **Issues** para reportar problemas e propor tarefas
- Use **Pull Requests** para discutir implementações
- Marque colegas com `@username` quando precisar de input
