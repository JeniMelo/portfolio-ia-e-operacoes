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

## Minha contribuição e validação com a liderança

Desenvolvimento iterativo a partir de requisitos operacionais, revisão de uma primeira versão após feedback e construção incremental de um núcleo funcional. Apresentação das funcionalidades à liderança, que reconheceu o avanço do projeto e solicitou ajustes orientados à utilização diária por toda a equipe.

Durante a apresentação, foram discutidas limitações de créditos para análise de reuniões e o reaproveitamento de pautas estruturadas por um agente externo, reduzindo a necessidade de novas chamadas de IA na Central. A integração completa continua condicionada à configuração do ambiente.

## Roadmap de evolução — alinhamento de 28/11/2026

**Situação: próxima versão em desenvolvimento; entrega ainda não verificada.**

### Painel executivo orientado a resultados

*Direcionamento da liderança.* Mostrar gráficos e percentuais de entregáveis concluídos por área, progresso dos projetos, o que falta e os impedimentos que exigem intervenção. Manter a tabela detalhada para análise operacional, sem colocá-la no centro da visão executiva.

### Painéis por área, não por nomes

*Direcionamento da liderança.* Organizar painéis conforme áreas e lideranças, em vez de fixá-los em pessoas específicas. Consolidar na visão executiva as áreas que respondem diretamente à direção.

### Progresso dos projetos

*Direcionamento da liderança.* Evidenciar o percentual de conclusão, as entregas restantes e os bloqueios. Diferenciar tarefas realizadas de entregáveis efetivamente concluídos e resultados disponíveis para uso.

### Checklist de continuidade das reuniões

*Direcionamento da liderança.* Criar uma visão objetiva da reunião anterior, com data, combinados, responsáveis, itens resolvidos, em andamento e pendentes, para apoiar a próxima reunião.

### Agente dedicado às reuniões

*Direcionamento da liderança.* Criar um agente corporativo dedicado a participar apenas de reuniões autorizadas, extrair pautas e alimentar a central, inclusive propondo atualizações de tarefas anteriores conforme evidências. A forma de publicação automática precisa ser conciliada com a revisão humana já prevista no sistema.

### Biblioteca de skills reutilizáveis

*Direcionamento da liderança.* Adicionar uma seção de navegação para registrar skills, finalidade, motivo da criação e arquivo instalável, permitindo reutilização por novos integrantes. Identificar autoria, área, uso e status; avaliar periodicamente as skills pouco utilizadas, como evolução sugerida na apresentação do catálogo.

### Prioridade e redução de redundância

*Ajuste discutido com a gestão.* Definir critérios operacionais de prioridade com base na urgência comunicada, prazos e projetos. Quando não estiver clara, permitir consulta à liderança. Reduzir a repetição de indicadores de aprovação em múltiplas telas.

### Tratamento de gargalos

*Ajuste discutido com a gestão.* Complementar a identificação e validação de gargalos com registro da solução, ação necessária e pessoa ou área responsável pelo tratamento; preservar acompanhamento até resolução.

### Integração com a central de demandas

*Evolução proposta e autorizada.* Conectar demandas e evidências de conversas corporativas e reuniões autorizadas à gestão de execução, evitando registros duplicados e preservando permissões e rastreabilidade.

### Adoção e validação com usuários

*Direcionamento da liderança.* Priorizar tornar o sistema funcional no cotidiano de toda a equipe antes de ampliar o escopo com novas abas. Validar fluxos com quem executa, revisar os ajustes com a gestão e obter validação antes de integrar ao ambiente corporativo.

A visão executiva deve priorizar resultados, percentuais de entregáveis e impedimentos. Critérios de cálculo e publicação automática precisam de validação; o sistema atual prevê revisão humana antes da publicação. A transcrição interna e dados reais não são publicados.

