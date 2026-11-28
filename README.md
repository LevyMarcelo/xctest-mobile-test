# Automação de Testes Mobile com XCTest e Swift

## 1. Visão geral do projeto

Projeto de automação de testes mobile nativos para iOS com XCTest e Swift, aplicando práticas de organização e reutilização de componentes para validação funcional.

## 2. Objetivos

Desenvolver uma solução de automação de testes mobile nativos, priorizando:

- Automação de fluxos funcionais iOS.
- Utilização do XCTest para interação com elementos da interface.
- Organização e reutilização de componentes de tela.
- Separação entre testes, interações e elementos da interface.
- Validação de informações e elementos apresentados na aplicação.
- Facilidade de manutenção e evolução da automação.

## 3. Aplicação sob teste

Aplicativo de onboarding de uma cooperativa, utilizado para validar o fluxo de preenchimento de dados pessoais e as interações com os elementos da interface.

**Plataforma utilizada:**

- iOS.

## 4. Tecnologias utilizadas

- **Swift:** linguagem utilizada no desenvolvimento dos testes.
- **XCTest:** framework nativo da Apple para organização, execução e validação de testes.
- **Xcode:** ambiente de desenvolvimento e execução dos testes.
- **iOS Simulator:** ambiente de simulação para execução dos testes mobile.

## 5. Estratégia de testes

A estratégia contempla a automação do fluxo de preenchimento de dados pessoais do aplicativo, utilizando o XCTest para interagir com os elementos da interface e validar os resultados apresentados.

Na implementação, são adotadas práticas que favorecem a organização e a manutenibilidade:

- Separação das interações em componentes de tela.
- Utilização de Page Object Model para encapsular elementos e ações.
- Centralização de métodos auxiliares de interação e validação.
- Utilização do XCTest para organização dos testes.
- Aplicação de verificações de existência e conteúdo dos elementos da interface.

## 6. Escopo de testes

O escopo automatizado contempla parte do fluxo de preenchimento de dados pessoais no aplicativo.

| Etapa | Validação |
|---|---|
| CPF | Preenchimento do documento |
| Nome completo | Preenchimento do nome |
| Nome social | Abertura da ajuda sobre nome social |
| Ajuda | Validação e fechamento da mensagem informativa |
| Continuação | Verificação do botão "Continuar" |

## 7. Arquitetura do projeto

A automação utiliza o padrão **Page Object Model (POM)** para separar os elementos e as interações da interface da implementação dos testes.

A arquitetura está organizada em componentes com responsabilidades específicas:

- **Tests:** implementação dos cenários automatizados e definição do fluxo de teste.
- **Screens:** encapsulamento dos elementos e das interações com as telas.
- **Utils:** centralização de métodos auxiliares para preenchimento de campos, cliques, rolagem e validação de textos.

O projeto utiliza os recursos de UI Testing do XCTest para interagir com os elementos da aplicação iOS e validar os comportamentos apresentados.

## 8. Estrutura do projeto

```text
xctest-mobile-test/
│
├── OnboardingUITests/
│   ├── Screens/
│   │   └── PersonalDataScreen.swift
│   │
│   ├── Tests/
│   │   ├── BaseTest.swift
│   │   └── PersonalDataTest.swift
│   │
│   ├── Utils/
│   │   └── Utils.swift
│
├── .gitignore
└── README.md
```

## 9. Pré-requisitos

A execução dos testes requer a configuração do ambiente e a disponibilidade da aplicação sob teste.

**Ferramentas e dependências utilizadas:**

- macOS.
- Xcode.
- Swift.
- iOS Simulator ou dispositivo físico iOS compatível.

## 10. Instalação e configuração

**Clonar o repositório:**

```bash
git clone https://github.com/LevyMarcelo/xctest-mobile-test
```

**Acessar o diretório:**

```bash
cd xctest-mobile-test
```

**Preparar o ambiente:**

- Instalar e configurar o Xcode no macOS.
- Disponibilizar um simulador ou dispositivo iOS.
- Configurar os arquivos de automação no respectivo alvo de UI Testing.

## 11. Execução dos testes

O projeto utiliza XCTest para organizar e executar os testes de interface no ambiente iOS.

**Execução pela IDE Xcode:**

Também é possível executar os testes diretamente pela IDE, selecionando a classe `PersonalDataTest` ou o método `testPersonalData()` no alvo de UI Testing.

## 12. Integração contínua

O projeto não possui pipeline de CI/CD configurada devido à ausência da aplicação sob teste neste repositório, necessária para a execução dos testes automatizados.

## 13. Resultados

O projeto foi executado e validado em ambiente iOS.

As validações contemplam:

- Preenchimento dos campos de CPF e nome completo.
- Apresentação da mensagem informativa sobre nome social.
- Fechamento da mensagem informativa.
- Verificação da visibilidade do botão "Continuar".

## 14. Contexto acadêmico

Este projeto foi desenvolvido como parte do Trabalho de Conclusão de Curso (TCC) da pós-graduação na Universidade Federal do Rio Grande do Sul (UFRGS), relacionado à automação de testes em aplicativos móveis.

O trabalho contemplou diferentes abordagens de automação para o mesmo aplicativo, utilizando Appium, Espresso e XCTest.

**TCC:** [Automação de testes em aplicativos móveis - UFRGS](https://lume.ufrgs.br/handle/10183/231554)
