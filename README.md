# Rastreador Correios - n8n

Aplicação de rastreamento automático de encomendas dos Correios usando n8n.

## Descrição

Este projeto implementa um workflow automatizado no n8n que permite consultar o status de rastreamento de encomendas dos Correios Brasileiros em tempo real.

## Características

- Busca automática em tempo real
- Webhook HTTP para integração fácil
- Resposta JSON estruturada
- Tratamento de erros robusto
- Ativado e pronto para usar

## Componentes do Workflow

1. **Webhook (Trigger)** - Recebe códigos de rastreamento
2. **Code in Python (Beta)** - Busca dados na API dos Correios
3. **Respond to Webhook** - Retorna resultado em JSON

## Como Usar

Exemple via cURL:

```bash
curl -X GET "https://seu-n8n.com/webhook/ElW1gJNeTXZFlu5n?codigo=OY686610325BR"
```

## Pré-requisitos

- Conta n8n
- Códigos de rastreamento dos Correios

## Instalação

1. Importe o workflow no n8n
2. Ative o workflow
3. Copie a URL do Webhook
4. Teste com um código válido

## Status da Implementação

- [x] Webhook criado e ativado
- [x] Script Python implementado
- [x] Response handler configurado
- [x] Repositório GitHub criado

---

Desenvolvido com n8n para automação de processos logísticos.
