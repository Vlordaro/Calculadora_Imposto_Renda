# Organizador de Documentos para Imposto de Renda

Este projeto foi desenvolvido como parte do desafio de projeto da **DIO (Digital Innovation One)**. O objetivo foi criar um agregador de dados robusto no Excel para auxiliar na organização e reunião de informações essenciais para a declaração de Imposto de Renda.

## 📝 Descrição do Projeto

A ferramenta funciona como um centralizador de informações fiscais, permitindo ao usuário controlar seus dados pessoais, informes de rendimentos bancários e registros de receitas mensais em um único local. A solução foca na validação de dados e na facilidade de acesso às informações necessárias para a declaração anual.

O projeto foi estruturado para ser intuitivo, com abas específicas para cada tipo de registro e bases de dados auxiliares para padronização.

## 🚀 Funcionalidades

### 1. Dados do Titular (Aba TITULAR)
* **Centralização de Dados:** Formulário completo para registro de informações pessoais (Nome, CPF, Título de Eleitor, Endereço, Contato).
* **Gestão de Dependentes/Cônjuge:** Campos dedicados para informações familiares relevantes para a declaração.
* **Histórico de Alterações:** Checkbox para indicar se houve mudanças em relação à declaração anterior.

### 2. Informes de Rendimentos (Aba INFORMES)
* **Agregador Bancário:** Registro organizado dos saldos e informes de diferentes instituições financeiras.
* **Cálculo Automático:** Somatória automática do patrimônio total investido/guardado em bancos.
* **Padronização:** Seleção de bancos baseada em uma lista oficial (código e nome da instituição).

### 3. Controle de Receitas (Aba NOTAS)
* **Registro de Entradas:** Tabela para lançamento mensal de receitas (ex: Holerites, Notas Fiscais).
* **Categorização:** Classificação das entradas por data e categoria, facilitando a conferência dos valores recebidos ao longo do ano.

### 4. Base de Referência (Aba TABELAS)
* **Validação de Dados:** Lista completa de códigos e nomes de bancos para alimentar as listas suspensas, garantindo a integridade dos dados inseridos nas outras abas.

## 🛠️ Tecnologias Utilizadas

* **Microsoft Excel:**
    * **Validação de Dados:** Listas suspensas para seleção de bancos e categorias.
    * **Fórmulas:** Soma e referências entre planilhas para consolidação de valores.
    * **Formatação Condicional e Layout:** Interface amigável para melhor experiência do usuário.

## 📂 Estrutura do Arquivo

O arquivo `Case_Imposto.xlsx` está organizado nas seguintes abas:

1.  **TITULAR:** Dados cadastrais da Pessoa Física.
2.  **INFORMES:** Resumo dos saldos e informes bancários.
3.  **NOTAS:** Extrato de receitas e holerites mês a mês.
4.  **TABELAS:** Base de dados auxiliar com lista de bancos.

## 👱 Autor

**Vinicius Lordaro**

---

*Projeto desenvolvido para o Bootcamp da DIO.*
