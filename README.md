Assina Família

Controle conjunto inteligente para gerenciar, acompanhar e ratear assinaturas recorrentes no ambiente familiar.

📋 Sobre o Projeto

O Assina Família é um aplicativo móvel nativo desenvolvido para Android que resolve a dor de dividir serviços digitais e contas recorrentes (streaming, internet, educação, telefonia) em residências e repúblicas.

O sistema centraliza assinaturas Gerais (compartilhadas pela casa) e Individuais (exclusivas de um membro), realizando o rateio matemático automático, convertendo valores em moeda estrangeira em tempo real e disparando notificações nativas antes do vencimento.

✨ Principais Funcionalidades

Perfis Hierárquicos (RBAC):

Gestor Familiar: Visão global do orçamento da residência, gestão de moradores, categorias e assinaturas compartilhadas.

Membro (Dependente): Visão focada em privacidade, exibindo exclusivamente suas assinaturas particulares somadas à sua fração nas contas da casa.

Rateio Matemático Automático: Divisão igualitária instantânea de todas as assinaturas ativas marcadas como Uso da Casa entre os moradores ativos.

Conversão Cambial em Tempo Real: Integração com API pública de câmbio (AwesomeAPI) para converter serviços contratados em Dólar (USD) para Reais (BRL) no momento do cadastro.

Notificações Locais Proativas: Agendamento em segundo plano via WorkManager / AlarmManager disparando lembretes nativos 24 horas antes do vencimento.

Arquitetura Offline-First: Leitura e gravação imediata no banco local (Room / SQLite), garantindo operação ininterrupta mesmo sem internet, com sincronização automática para o Firebase Firestore.

Busca e Filtros Dinâmicos: Filtragem rápida por morador, tipo de uso (Da Casa, Individuais) e status (Ativas, Inativas).

🏗️ Arquitetura e Stack Tecnológica

O projeto segue as diretrizes oficiais do Android Developers, adotando o padrão MVVM (Model-View-ViewModel) aliado ao Repository Pattern como Single Source of Truth (Fonte Única de Verdade).

┌─────────────────────────────────────────────┐
│          Camada de UI (XML / Views)         │
└──────────────────────┬──────────────────────┘
                       │ observa estado (LiveData)
┌──────────────────────▼──────────────────────┐
│      Camada de Apresentação (ViewModel)     │
└──────────────────────┬──────────────────────┘
                       │ solicita dados
┌──────────────────────▼──────────────────────┐
│    Camada de Dados (Repository Pattern)     │
└──────┬───────────────┬───────────────┬──────┘
       │               │               │
┌──────▼──────┐ ┌──────▼──────┐ ┌──────▼──────┐
│    Room     │ │  Firestore  │ │  Retrofit   │
│  (SQLite)   │ │   (Nuvem)   │ │ (API Câmbio)│
└─────────────┘ └─────────────┘ └─────────────┘


Tecnologias Utilizadas

Linguagem & SDK: Java, Android SDK, Android Studio

Interface (UI): XML Layouts seguindo Material Design e contraste WCAG 2.1

Persistência Local: Android Jetpack Room (SQLite)

Backend & Nuvem: Firebase Authentication & Firebase Firestore

Comunicação HTTP: Retrofit + Gson (com tratamento de falhas e fallback em cache local)

Tarefas em Segundo Plano: WorkManager / AlarmManager

🗄️ Modelagem de Dados

O núcleo relacional local é estruturado em quatro entidades principais:

USUARIO: Credenciais, status ativo e perfil de acesso (GESTOR ou MEMBRO).

CATEGORIA: Agrupadores lógicos de despesas com suporte à inativação lógica para preservar integridade referencial.

ASSINATURA: Serviço contratado, valor original, moeda (BRL/USD), periodicidade, status e tipo de uso (GERAL/INDIVIDUAL).

COBRANCA: Histórico transacional mensal com controle de ciclo de vida (Pendente, Paga, Atrasada).

🚀 Como Executar o Projeto

Pré-requisitos

Android Studio (versão Ladybug ou superior recomendada)

JDK 11 ou superior

Emulador Android ou dispositivo físico com Android 8.0 (API 26)+

Passo a passo

Clone este repositório:

git clone https://github.com/SD-end/assina-familia-android.git


Abra o projeto no Android Studio (File > Open).

Configure o Firebase:

Crie um projeto no Firebase Console.

Ative o Authentication (E-mail/Senha) e o Cloud Firestore.

Baixe o arquivo google-services.json e adicione-o dentro da pasta app/ do projeto.

Aguarde a sincronização do Gradle (Sync Project with Gradle Files).

Execute o aplicativo (Run 'app') no emulador ou dispositivo conectado.

🎨 Protótipo UI/UX

O design de interface e o fluxo navegável podem ser visualizados no Figma:

🔗 Acessar Protótipo Navegável no Figma

