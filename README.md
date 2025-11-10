# 🧩 Plano de Gerenciamento da Qualidade
**Projeto:** TaskFlow – Gerenciador de Tarefas para Desenvolvedores  
**Equipe:**  
- **Gerente de Projeto:** Lucas Andrade  
- **Desenvolvedores:** Marina Costa, Rafael Nogueira  
- **Equipe de QA:** João Pereira  
- **Designer:** Beatriz Lima  

---

## 1. Objetivos de Qualidade
- Garantir que o sistema seja funcional, estável e fácil de usar.  
- Assegurar 100% de cobertura dos requisitos definidos no backlog.  
- Minimizar defeitos em produção para menos de 2% das entregas.  

---

## 2. Requisitos de Qualidade

**Funcionalidade:**  
O sistema deve permitir criar, editar, excluir e listar tarefas com controle de status e prioridade.  

**Desempenho:**  
As páginas devem carregar em até 2 segundos em conexões comuns.  

**Segurança:**  
Autenticação com senha criptografada e controle de acesso por usuário.  

**Usabilidade:**  
Interface intuitiva e responsiva para uso em desktop e mobile.  

---

## 3. Papéis e Responsabilidades
- **Gerente de Projeto:** Planejar, acompanhar e validar entregas.  
- **Desenvolvedores:** Implementar funcionalidades e corrigir bugs.  
- **Equipe de QA:** Elaborar e executar planos de teste.  
- **Designer:** Criar protótipos e validar a experiência do usuário.  

---

## 4. Processos de Qualidade
- Revisões de código semanais via pull request.  
- Testes automatizados e manuais antes de cada release.  
- Reuniões quinzenais de revisão e retrospectiva.  

---

## 5. Métricas de Qualidade
- **Cobertura de testes:** ≥ 80%.  
- **Taxa de defeitos:** ≤ 5 por sprint.  
- **Tempo médio de correção:** ≤ 2 dias úteis.  

---

## 6. Plano de Testes
- **Testes unitários:** Verificar funções principais (CRUD de tarefas).  
- **Testes de integração:** Garantir comunicação entre módulos (login, tarefas, API).  
- **Testes funcionais:** Validar requisitos de negócio.  
- **Testes de desempenho:** Simular carga de até 100 usuários simultâneos.  

---

## 7. Ferramentas de Qualidade
- GitHub e GitHub Actions (controle de versão e CI/CD).  
- Jest (testes unitários).  
- Postman (testes de API).  
- SonarQube (análise de qualidade de código).  

---

## 8. Auditorias e Revisões
- Revisão de código por pares antes de cada merge.  
- Auditoria de qualidade a cada entrega de versão estável.  

---

## 9. Treinamento e Capacitação
- Treinamento inicial em boas práticas de desenvolvimento.  
- Workshops sobre testes automatizados e integração contínua.  

---

## 10. Gerenciamento de Riscos
**Risco 1:** Atrasos nas entregas por falta de integração entre a equipe.  
**Mitigação:** Reuniões de acompanhamento semanais.  

**Risco 2:** Bugs críticos em produção.  
**Mitigação:** Testes automatizados e fase de homologação antes do deploy.  

---

## 11. Documentação
- Manual do usuário.  
- Guia de instalação e configuração.  
- Relatórios de teste e métricas de qualidade.  

---

## 12. Feedback e Melhoria Contínua
- Coleta de feedbacks dos usuários via formulário interno.  
- Reavaliação dos processos de qualidade a cada sprint.  
