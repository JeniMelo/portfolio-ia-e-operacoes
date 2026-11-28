# Central de Gestão Financeira Operacional

Sistema web de gestão operacional da inadimplência, negociação, suspensão de acesso, cancelamentos e distratos, com indicadores financeiros consistentes e visão executiva.

**Estado:** Em produção · uso real, conforme documentação.

## Problema

Planilhas com totais divergentes, histórico de cobranças disperso, etapas pouco claras e relatórios quinzenais montados manualmente. Categorias sobrepostas dificultavam a leitura correta dos valores.

## Solução

Uma central única para acompanhar a carteira, organizar contatos, registrar evidências, classificar situações financeiras e gerar relatórios auditáveis para a liderança.

**Público-alvo:** Operações e CS, Financeiro, Jurídico e liderança.

## Funcionalidades

- **Gestão da carteira:** Cadastro e edição de clientes, Kanban com arrastar e soltar, tabela, filtros, etiquetas e subtotais por coluna e faixa de atraso.
- **Ficha do cliente:** Nove abas: resumo, cobrança, histórico, suspensão, cancelamento, financeiro, contrato, ciclo quinzenal e anexos.
- **Régua de cobrança:** Quatro etapas com status, data, canal, responsável, retorno e próximo passo; histórico automático nas mudanças de status.
- **Motor financeiro:** Categorias de saldo mutuamente exclusivas para evitar dupla contagem; acordos separados de pagamentos confirmados; validação de consistência dos totais.
- **Relatório quinzenal:** Nove indicadores, gráficos, movimentações, filtro por período, exportação CSV/PDF e compartilhamento de retrato somente leitura.
- **Central de alimentação:** Importação de planilhas e documentos, identificação de cliente, prévia de sugestões e aceite campo a campo, preservando registros manuais.
- **Acesso e gestão de usuários:** Login, proteção de páginas, perfis de administrador e usuário, gerenciamento de contas e expiração de sessão.

## Fluxo

1. Cadastro ou importação revisada
2. Cobrança e acompanhamento
3. Negociação ou pagamento
4. Suspensão ou cancelamento, se necessário
5. Relatório e acompanhamento gerencial

## Diferenciais

- **Integridade financeira:** Evita contabilizar a mesma dívida em categorias incompatíveis e diferencia reparcelamento de dinheiro efetivamente recebido.
- **Preservação e revisão humana:** Importações não substituem silenciosamente anotações, históricos e etiquetas.
- **Relatórios auditáveis:** Retratos compartilhados preservam o estado do relatório enviado à liderança.

## Arquitetura e tecnologias

Interface web responsiva e funções de servidor na camada edge. O banco gerenciado armazena usuários e retratos de relatórios; a carteira ainda utiliza persistência local no navegador. A autenticação é tratada no servidor.

Lovable · React 19 · TypeScript · TanStack Start / Router · Vite · Tailwind CSS · Radix UI / shadcn · Recharts · dnd-kit · SheetJS · Cloudflare Workers · PostgreSQL

## Benefícios

Centralização da carteira, rastreabilidade de cobranças, padronização dos números financeiros e potencial de reduzir a preparação manual de relatórios. Não há medição formal de economia de tempo na documentação.

## Integrações e evolução

Integrações com ERP, CRM e assinatura eletrônica estão apenas preparadas em campos; não estão ativas. Sincronização multiusuário da carteira em banco central, alertas agendados, mensagens automáticas e permissões mais granulares são evoluções futuras.

## Transparência

Estudo de caso baseado na documentação fornecida; sem acesso independente ao código ou ao ambiente real. Exemplos visuais são ilustrativos e não exibem dados de clientes.

[Ver página do projeto](https://jenimelo.github.io/portfolio-ia-e-operacoes/central-gestao-financeira/)
