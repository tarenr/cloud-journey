# Fase 0 — Construção do Laboratório

## Objetivo

Montar um ambiente Linux local para estudos de infraestrutura, administração remota, automação, troubleshooting e monitoramento.

## Ambiente Utilizado

- Windows como máquina principal
- VirtualBox como ferramenta de virtualização
- Ubuntu como sistema operacional convidado
- Windows Terminal para acesso remoto
- PowerShell para automação da inicialização

## O que foi configurado

- Ubuntu instalado no VirtualBox
- Sistema atualizado
- Guest Additions configuradas
- OpenSSH Server instalado
- Rede em modo NAT
- Redirecionamento da porta `2222` do host para a porta `22` da VM
- Acesso SSH pelo Windows Terminal
- Inicialização da VM em modo headless
- Script PowerShell para iniciar o laboratório
- Atalho automatizado para facilitar o acesso ao ambiente

## Arquitetura Básica

```text
Windows
↓
VirtualBox
↓
Ubuntu Lab
↓
OpenSSH Server
↓
Acesso via Windows Terminal