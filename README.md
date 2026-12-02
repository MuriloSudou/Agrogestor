# 🌱 AgroGestor

Sistema multiplataforma de gestão agrícola desenvolvido em **Flutter** com integração em tempo real ao **Firebase**. Projetado para auxiliar produtores rurais no controle de propriedades, acompanhamento de cultivos, gestão financeira, cálculo de sacas e organização de notas fiscais.

> **Contexto Acadêmico:** Projeto desenvolvido em equipe durante os períodos iniciais da graduação em Engenharia de Software com o objetivo de aplicar conceitos de desenvolvimento multiplataforma (Mobile e Desktop), banco de dados em nuvem e engenharia de requisitos na prática.

---

## ✨ Funcionalidades Principais

Com base na arquitetura de telas do sistema, o **AgroGestor** oferece os seguintes módulos:

* **Autenticação e Acesso:** Cadastro de novos usuários e login seguro integrado ao Firebase (`tela_cadastro`, `tela_login`)[cite: 1].
* **Gestão de Propriedades:** Cadastro, visualização e alternância entre múltiplas propriedades rurais (`tela_propriedade`, `tela_selecao_propriedade`)[cite: 1].
* **Controle de Cultivos:** Registro e acompanhamento das safras e plantações ativas (`tela_cultivo`)[cite: 1].
* **Gestão de Custos e Produção:** Controle de despesas operacionais e cálculo/gerenciamento de produção por saca (`tela_custo`, `tela_saca`)[cite: 1].
* **Notas Fiscais:** Lançamento e visualização de notas fiscais vinculadas às operações agrícolas (`tela_notas_fiscais`, `tela_visualizar_nf`)[cite: 1].
* **Calendário Agrícola:** Planejamento de datas, atividades de manejo e prazos importantes (`tela_calendario`)[cite: 1].

---

## 🛠️ Tecnologias Utilizadas

* **[Flutter](https://flutter.dev/) & [Dart](https://dart.dev/):** Framework principal utilizado para garantir a execução nativa tanto em dispositivos móveis (**Android / iOS**) quanto em computadores (**Windows / Linux / macOS**) e **Web** com base de código única[cite: 1].
* **[Firebase](https://firebase.google.com/):** Back-end as a Service (BaaS) responsável pela autenticação de usuários, persistência de dados em nuvem e sincronização entre dispositivos[cite: 1].

---

## 📂 Estrutura do Projeto

```text
lib/
├── img/                   # Recursos visuais e logotipos da aplicação
├── screens/               # Telas e fluxos principais do sistema
│   ├── tela_cadastro.dart
│   ├── tela_calendario.dart
│   ├── tela_cultivo.dart
│   ├── tela_custo.dart
│   ├── tela_home.dart
│   ├── tela_login.dart
│   ├── tela_notas_fiscais.dart
│   ├── tela_propriedade.dart
│   ├── tela_saca.dart
│   ├── tela_selecao_propriedade.dart
│   └── tela_visualizar_nf.dart
├── firebase_options.dart  # Configurações de conexão com o Firebase
└── main.dart              # Ponto de entrada da aplicação
