<div align="center">

# 💼 GestorTech

### Gestão para pequenas empresas de serviços: clientes, serviços, pagamentos, despesas, sócios e projeção financeira num só lugar

![PHP](https://img.shields.io/badge/PHP_8.1-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PHPUnit](https://img.shields.io/badge/PHPUnit-3C9CD7?style=for-the-badge&logo=php&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

> 🔒 **Código privado**: sistema desenvolvido como freelancer. Este repositório apresenta o projeto: problema, solução, arquitetura e telas. Posso demonstrar o código em entrevista.

</div>

---

## 📸 Telas

> Telas capturadas rodando o sistema localmente com dados fictícios.

| Painel inicial | Dashboard financeiro |
|---|---|
| ![Painel](assets/inicio.png) | ![Dashboard](assets/dashboard.png) |

| Gráficos (despesas, pagamentos, faturamento, melhores clientes) | Relatório de serviços |
|---|---|
| ![Gráficos](assets/dashboard-graficos.png) | ![Serviços](assets/servicos.png) |

| Relatório de clientes |
|---|
| ![Clientes](assets/clientes.png) |

---

## 🎯 Problema

Pequenas empresas de serviços controlavam clientes, contratos, recebimentos e despesas em planilhas separadas. Saber quanto entraria nos próximos meses, quanto cada sócio podia retirar e quais pagamentos estavam atrasados exigia juntar tudo à mão.

## 💡 Solução

Um sistema web que reúne a operação e o financeiro:

- **Clientes e serviços:** cadastro de clientes, tipos de serviço e áreas de atuação, com proposta e status de cada serviço.
- **Pagamentos:** parcelas de cada serviço, próximo vencimento e situação de cada pagamento.
- **Despesas:** despesas avulsas e **fixas**, que podem ser replicadas para os meses seguintes.
- **Sócios e pró-labore:** cadastro dos sócios e painel com a parte de cada um.
- **Projeção financeira:** quanto deve entrar e sair nos próximos meses, com gráficos por ano.
- **Relatórios em PDF** e dados da empresa com logotipo.

---

## 🏗️ Arquitetura

```mermaid
graph TD
    UI["Páginas<br/>(interface)"] -->|"formulários"| ACT["Actions<br/>salvar, atualizar, excluir"]
    UI -->|"AJAX"| API["API<br/>gráficos, pagamentos,<br/>projeção financeira"]
    ACT --> DB[("MySQL")]
    API --> DB
    API --> PDF["FPDF<br/>relatórios"]
    CFG["Config / conexão"] --> DB
```

### Decisões técnicas

- **Separação simples por responsabilidade:** páginas só exibem, *actions* gravam e a API responde aos gráficos e consultas por AJAX, sem framework pesado para um sistema desse porte.
- **Docker Compose** sobe a aplicação e o MySQL, com o banco criado na primeira execução.
- **GitHub Actions** valida o `composer.json`, instala as dependências, verifica a sintaxe PHP e roda o **PHPUnit** a cada push.

---

## 🛠️ Stack

| Categoria | Tecnologia |
|---|---|
| Back-end | PHP 8.1 · MySQL |
| Front-end | HTML · CSS · JavaScript |
| Relatórios | FPDF |
| Qualidade | PHPUnit · GitHub Actions |
| Infra | Docker · Docker Compose |

---

<div align="center">

Desenvolvido por **Roberto Kantovitz Lara** · [LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)

</div>
