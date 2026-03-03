# 🌐 Exposição Segura de Web Server com Cloudflare Tunnel + Docker

Este repositório contém a infraestrutura como código (IaC) para subir um servidor web **Nginx** em um **Raspberry Pi** (ou qualquer servidor Linux), expondo-o para a internet de forma segura através do **Cloudflare Tunnel**, utilizando **Docker Compose**.

## 🚀 O Cenário
O objetivo deste laboratório é servir uma página HTML estática para um domínio personalizado (ex: `lab.dinfratech.com.br`) sem a necessidade de:
1. Abrir portas no roteador (Port Forwarding).
2. Expor o IP real da rede local.
3. Configurar certificados SSL manualmente no host.

## 🛠️ Pré-requisitos
Antes de começar, você precisará de:
* **Hardware:** Raspberry Pi (ou VM Linux) com Docker e Docker Compose instalados.
* **Cloudflare:** Uma conta ativa e um domínio configurado na Cloudflare.
* **Tunnel Token:** Criar um túnel no painel [Cloudflare Zero Trust](https://one.dash.cloudflare.com/) e copiar o `TOKEN`.

## 📂 Estrutura do Projeto
```text
.
├── html/
│   └── index.html        # Sua página web
├── .env.example          # Modelo de variáveis de ambiente
├── docker-compose.yml    # Orquestração dos containers
└── README.md
