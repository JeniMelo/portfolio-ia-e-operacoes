# Gestão de Colaboradores PMC

Sistema web voltado à cultura organizacional, proximidade, reconhecimento e celebração, centralizando informações dos colaboradores com consentimento e acesso administrativo restrito.

## O desafio e a solução

### O problema

Informações sobre aniversários, preferências e trajetória dos colaboradores estavam dispersas. Faltava um canal padronizado de coleta consentida e um controle de acesso às informações pessoais.

### A solução

Um formulário responsivo de seis etapas, sem necessidade de conta para o colaborador, conectado a um painel privado que organiza cadastros e apoia ações de reconhecimento.

### Público-alvo

Colaboradores, Administração, Operações e liderança responsável por cultura e engajamento. Não substitui sistemas de folha de pagamento, ponto ou gestão trabalhista.

## Fluxo

1. Colaborador preenche o formulário
2. Confirma consentimento e envia
3. Dados registrados no banco
4. Administrador autorizado consulta o painel
5. Planejamento de reconhecimento e celebrações

## Funcionalidades implementadas conforme documentação

- **Formulário guiado:** Seis etapas: Sobre você, Endereço, Família, Sua jornada, Conhecendo você e Perfil de trabalho. Barra de progresso, campos condicionais e opções de preferências.
- **Consentimento e privacidade:** Consentimento obrigatório antes do envio e opção “Prefiro não informar” em diversos campos. O acesso público permite apenas enviar respostas, não consultar cadastros.
- **Cadastro inteligente:** Busca de endereço pelo CEP via ViaCEP, campos de família condicionais e seleção de hobbies e preferências.
- **Painel administrativo:** Indicadores gerais, busca e filtros por setor e localização, perfil individual, edição e exclusão com confirmação.
- **Calendário de aniversários:** Organização mensal, próximos aniversariantes, avisos no dia e na véspera no horário de Brasília e cálculo automático de idade e dias restantes.
- **Jornada e reconhecimento:** Cálculo de tempo de casa, histórico de formulários e informações que apoiam o planejamento de celebrações e brindes.
- **Controle de acesso:** Autenticação por e-mail e senha, autorização de administrador, políticas de segurança por linha no banco de dados e encerramento de sessão.

## Diferenciais

- **Cultura em primeiro lugar:** A solução foi concebida para conhecer e valorizar as pessoas, sem replicar a burocracia de um sistema tradicional de RH.
- **Baixa fricção:** O colaborador pode preencher o formulário pelo celular ou computador, sem criar uma conta.
- **Separação de responsabilidades:** Coleta pública separada de consulta, edição e exclusão administrativas; dados pessoais não são exibidos publicamente.

## Arquitetura e tecnologias

Arquitetura web responsiva com formulário público e área administrativa autenticada, funções de servidor e PostgreSQL gerenciado. A documentação descreve autorização na interface e políticas RLS no banco, cache e atualização de dados via TanStack Query, além de integração externa com ViaCEP.

Lovable · React 19 · TypeScript · TanStack Start / Router · TanStack Query · Tailwind CSS v4 · shadcn/ui · Vite 7 · PostgreSQL · Lovable Cloud · Cloudflare Workers · ViaCEP

## Valor para o negócio

Apoia o reconhecimento do time, o planejamento de celebrações personalizadas e a organização de informações com consentimento. Pode ser adaptado a empresas, programas, comunidades, escolas e associações. Não foram fornecidas métricas de impacto ou auditoria independente de conformidade.

## Evoluções futuras

Envio automático diário de e-mails de aniversariantes, múltiplos administradores com níveis de permissão, exportação CSV/PDF, notificações via WhatsApp ou Slack e lembretes de aniversário de empresa são propostas futuras, não recursos em funcionamento.

## Transparência

Estudo de caso baseado na documentação fornecida. Exemplos ilustrativos, sem conexão com sistemas reais ou exposição de dados pessoais. Implementação não verificada de forma independente.

[Ver página do projeto](https://jenimelo.github.io/portfolio-ia-e-operacoes/gestao-colaboradores-pmc/)
