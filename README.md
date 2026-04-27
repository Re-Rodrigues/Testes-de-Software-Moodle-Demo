# Testes de Software — Moodle Demo

Projeto desenvolvido para a disciplina de **Teste de Software** do curso de Sistemas de Informação — UniAcademia (2025).

O sistema testado foi o [Moodle Demo](https://sandbox.moodledemo.net), uma plataforma de cursos online de código aberto amplamente utilizada em contextos educacionais. Os testes cobriram os perfis **Student**, **Teacher** e **Manager**.

---

## Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Selenium (Firefox + plugin) | Testes funcionais e de regressão E2E |
| Cypress | Testes funcionais automatizados E2E |
| JUnit 5 | Testes unitários (Java) |
| JMeter | Testes de carga e desempenho |

---

## Estrutura do repositório

```
/
├── junit/               # Testes unitários em JUnit 5
│   ├── src/main/java/
│   │   ├── Student.java
│   │   ├── Teacher.java
│   │   └── Manager.java
│   └── src/test/java/
│       ├── StudentTest.java
│       ├── TeacherTest.java
│       └── ManagerTest.java
│
├── cypress/             # Testes E2E com Cypress
│   ├── e2e/
│   │   ├── student.cy.js
│   │   ├── teacher.cy.js
│   │   └── manager.cy.js
│   └── cypress.config.js
│
├── selenium/            # Testes de regressão com Selenium
│   ├── testeregressaostudent.js
│   ├── testeregressaoteacher.js
│   └── testeregressaomanager.js
│
├── jmeter/              # Plano de teste de carga
│   └── moodle-load-test.jmx
│
└── relatorio/
    └── Relatorio_Testes_G3.pdf
```

---

## Tipos de teste implementados

### Testes Funcionais — Selenium e Cypress

Validaram os fluxos principais de cada perfil de usuário:

- **Student** — login válido/inválido, acesso a cursos disponíveis
- **Teacher** — autenticação, criação de tópicos em fórum, validação de campos obrigatórios
- **Manager** — acesso ao painel administrativo, criação de cursos, validação de campos

### Testes Unitários — JUnit 5

12 métodos testados nas classes `Student`, `Teacher` e `Manager`:

| Classe | Métodos testados | Resultado |
|---|---|---|
| Student | `testLoginValido`, `testLoginInvalido`, `testAcessarCurso` | ✅ 3/3 passou |
| Teacher | `testLoginValido`, `testLoginInvalido`, `testCriarForumValido`, `testCriarForumInvalido` | ✅ 4/4 passou |
| Manager | `testLoginValido`, `testLoginInvalido`, `testCriarCursoValido`, `testErroNomeInvalido`, `testErroShortNameInvalido` | ✅ 5/5 passou |

**Cobertura de linhas:** ~85–100%  
**Cobertura de branches:** ~75–95%

### Testes de Regressão — Selenium

Validaram a estabilidade das funcionalidades após modificações. Erros encontrados e documentados:

- **Student** — Moodle carrega elementos via AJAX; ajuste nos seletores e tempo de espera foi necessário
- **Teacher** — Botão "Turn editing on" ausente para o perfil Teacher no ambiente demo (limitação do ambiente público)
- **Manager** — Ajuste em um evento de click; após correção, fluxo completo de criação de cursos funcionou sem falhas

### Testes de Carga — JMeter

- **300 requisições** executadas
- **100% de taxa de sucesso**
- Tempo de resposta médio: **0,69 segundos**
- Comportamento estável ao longo do teste; leve redução do tempo de resposta (~1400ms → ~700ms) sugerindo aquecimento de cache

---

## Análise de complexidade ciclomática

| Classe | Métodos | Complexidade total | Média por método |
|---|---|---|---|
| Manager | 6 | 12 | 2,0 |
| Teacher | 5 | 9 | 1,8 |
| Student | 4 | 6 | 1,5 |

Todas as classes apresentaram **baixa a moderada complexidade**, com os métodos de criação (curso e fórum) sendo os mais complexos por conterem múltiplas verificações condicionais.

---

## Observações sobre o ambiente

O Moodle Demo em `sandbox.moodledemo.net` é um ambiente público compartilhado. Alguns comportamentos inesperados durante os testes foram causados por:

- Carregamento dinâmico de elementos via AJAX
- Restrições de CSP (Content Security Policy) que bloquearam execução de scripts inline
- Limitações de permissão do perfil Teacher no ambiente de demonstração

---

## Conclusão

O projeto demonstrou como diferentes camadas de teste se complementam para garantir a qualidade de um sistema. Os testes funcionais e de regressão validaram os fluxos reais de usuário, os testes unitários verificaram as regras de negócio isoladamente, e o teste de carga confirmou a estabilidade da plataforma sob demanda.
