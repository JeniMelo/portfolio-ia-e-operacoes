# Central de Execução

Sistema de gestão do ciclo de execução operacional: tarefas, projetos, reuniões, prazos, gargalos e indicadores, com inteligência artificial assistida e revisão humana obrigatória.

**Estado:** Núcleo funcional documentado · integrações condicionadas ao ambiente.

## Problema

Combinados de reuniões se perdiam, demandas se duplicavam, lideranças tinham baixa visibilidade e extrações automáticas de transcrições podiam inventar responsabilidades ou prazos.

## Solução

Uma base operacional integrada que separa tarefas, decisões, projetos e pautas futuras. A IA propõe ações com evidências, a gestão revisa e somente a publicação explícita cria ou atualiza tarefas oficiais.

**Público-alvo:** Colaboradores, gestores de setores, gestão operacional e liderança executiva.

## Funcionalidades

- **Gestão de tarefas:** Tabela, Kanban, calendário, pastas por setor, acompanhamentos e arquivadas; responsáveis múltiplos, checklist, filtros avançados e histórico.
- **Projetos e áreas:** Carteira por status, setores envolvidos, responsáveis, diretrizes e acompanhamento de iniciativas; pautas futuras separadas de tarefas oficiais.
- **Reuniões e análise assistida:** Importação manual de texto/documento e busca em agendas Google quando conectadas. Análise em blocos, evidências literais, conflitos, confiança e comparação com tarefas existentes.
- **Revisão e publicação:** Fila de rascunhos: aprovar, editar, aguardar, ignorar, descartar ou vincular a projeto. Publicação explícita pela gestão.
- **Gargalos e follow-ups:** Sinais explicáveis de atrasos, bloqueios ou falta de responsável; confirmação humana de gargalos e registro histórico de acompanhamentos.
- **Visão gerencial:** Painéis executivo, operacional, individual e do time, modo de apresentação e relatórios PDF/HTML e compartilhados autenticados.
- **Segurança e colaboração:** Controle por perfil, autenticação, autorização no servidor e banco, sincronização em tempo real e arquivamento reversível.

## Fluxo

1. Reunião ou demanda manual
2. Extração de propostas com evidências
3. Fila de revisão
4. Validação humana e publicação
5. Tarefas oficiais, projetos e painéis

## Diferenciais

- **IA sugere, humano publica:** Nenhuma sugestão de transcrição vira tarefa oficial ou conclui uma atividade sem decisão explícita.
- **Rastreabilidade e controle de ruído:** Responsáveis e prazos sem evidência não são inventados; decisões e avisos ficam separados da execução.
- **Automação semanal sem novas chamadas de IA na Central:** O conector consome pautas já estruturadas por agente externo, se agendamento e fonte estiverem configurados.
- **Gargalos explicáveis:** Diferencia possíveis gargalos de ocorrências confirmadas; mantém histórico e permite ação corretiva revisada.

## Arquitetura e tecnologias

Arquitetura full-stack modular com funções de servidor, estado versionado e sincronização em tempo real, persistência PostgreSQL, filas de processamento e permissões por perfil. A análise sob demanda utiliza blocos retomáveis para preservar o progresso.

Lovable · React 19 · TypeScript · TanStack Start / Router · Vite · Tailwind CSS · Radix UI · PostgreSQL · Realtime · RLS · Zod · Claude / Anthropic · Google Calendar / Docs · Node Test Runner

## Benefícios

Maior visibilidade de prazos e responsabilidades, governança de IA, rastreabilidade das decisões e redução potencial de duplicidades. Aplicável a PMOs, consultorias, equipes de produto e operações multidisciplinares. Não foram fornecidas métricas de produtividade ou adoção.

## Integrações e evolução

Google Calendar/Docs, Claude e sincronização semanal dependem de permissões, credenciais, créditos quando aplicáveis e agendamento/fonte externa. O exportador complementar foi testado com dados sintéticos, mas sua ingestão automática ainda não está integrada. WhatsApp, CRM, importação nativa do sistema hospedeiro e painéis individuais totalmente configuráveis são propostas futuras.

## Transparência

Estudo de caso baseado na documentação fornecida; sem acesso independente ao código ou ao ambiente real. Exemplos visuais são ilustrativos e não exibem dados de clientes.

[Ver página do projeto](https://jenimelo.github.io/portfolio-ia-e-operacoes/central-de-execucao/)
