# Balcão Flow

Central de atendimento por WhatsApp para lojas com vários vendedores e mais de uma filial.

> **Protótipo funcional**, testado por mim em alguns turnos reais. Não está em uso comercial. O código é privado; esta página mostra o problema e as decisões. Posso apresentar o código completo em entrevista.

## O problema que eu vivi

Fui gerente do turno da noite em uma rede de farmácias. Vários vendedores disputavam um único celular de WhatsApp, e os aparelhos das filiais fechadas iam para a loja que ficava aberta de madrugada. Ninguém sabia quem tinha respondido o quê.

## O que o sistema faz

- Reúne em uma tela as conversas das lojas que o vendedor pode atender.
- Mostra a fila de espera e quem assumiu cada atendimento.
- Separa três papéis: administrador geral, administrador de loja e atendente.
- Registra faltas de produto pedidas pelos clientes.

<!-- ## Telas: imagens com dados fictícios -->

## Arquitetura

```mermaid
flowchart LR
  A[Navegador do vendedor<br/>React + TypeScript] -->|login e dados| B[(Supabase<br/>PostgreSQL + Auth)]
  A <-->|tempo real<br/>Socket.IO| C[Servidor Node.js<br/>Express]
  C -->|valida o login| B
  C <-->|Baileys| D[WhatsApp das lojas]
```

**Interface:** React 18, TypeScript, Vite, Tailwind, shadcn/ui, Zustand, React Query.
**Servidor:** Node.js, Express, Socket.IO, Baileys, Zod.
**Dados:** Supabase, com regras de acesso por linha (RLS).
**Testes:** Vitest, Testing Library e Jest, com GitHub Actions.

## Limites conhecidos

- Usa Baileys, uma biblioteca não oficial do WhatsApp. O próximo passo é a API oficial da Meta.
- Conversas e fila ficam em memória. Gravar o histórico no banco é a próxima etapa.
- As regras de acesso por papel foram revisadas e testadas em um PostgreSQL local. Falta validá-las em um projeto Supabase real.
- O servidor ainda é um arquivo único e precisa ser dividido em módulos.

## Como foi feito

Projeto próprio, desenvolvido com assistência de IA. A definição do problema, as regras de negócio e os testes no balcão são meus.

**Paulo Franco** · [LinkedIn](https://www.linkedin.com/in/paulo-vitor-pereira70x7-franco-2a2708121)
