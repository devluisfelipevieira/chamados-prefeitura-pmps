# Pendências do desenho — 2026-12-01

Base: [design_draft.md](./design_draft.md) e decisões posteriores às listas históricas de pendências. Este mapa organiza o trabalho restante; não aprova soluções nem substitui a reconciliação final de todas as seções.

## Ponto de retomada ao encerrar a sessão de 2026-12-01

Retomar pela correção de vínculo entre diferença de hardware e chamado: retirar com histórico e retorno à retenção original, ou invalidar preservando a evidência. Decisão ainda aberta. O vínculo inicial já exige registro técnico e fechamento, acesso ao chamado e à evidência e justificativa.

Além da matriz, foram aprovados os blocos de autenticação SupriTI, execução e recuperação de estoque, validade de operações, persistência e regularização de operações vencidas, autenticação interna, identidade por hostname, comparação inicial e agenda e retenção de hardware. As listas temáticas abaixo foram produzidas antes desse detalhamento; usar esta atualização e as decisões posteriores do rascunho para não reabrir escolhas encerradas.

Escolhas registradas: token de integração pela implantação e entrada HTTPS exclusiva; conta técnica restrita; execução na requisição e reenvio idempotente; 90 dias desde criação de operação; regularização assistida por gestão de pendências, com controle no SupriTI; tokens internos; histórico global por hostname, renomeação segue o novo nome; sugestão de agente com confirmação por administração de cadastros; memória, discos e processador, com GPU futura; último inventário válido como referência; rotina às 23h30 em America/Sao_Paulo; diferenças por 90 dias e eventos vinculados protegidos.

Continuam necessários os contratos concretos de API e validade, configuração e rotação de segredos, acesso e validade de dados Wazuh, normalização de hostname e campos, múltiplos agentes, regras restantes de limpeza e execução, supervisão, backup, cadastros e conhecimento. Não considerar o plano técnico completo aprovado nem iniciar implementação. Alternativas, plano detalhado de arquivos e reconciliação final com o brief ainda serão redigidos nas etapas próprias.

## 1. Encerrar a matriz de permissões

- Revisar a [matriz consolidada](./matriz_permissoes.md), que reúne as concessões aprovadas. O autor definiu criação dos grupos de atendimento pelo painel, sem grupos adicionais automáticos na instalação; N1, N2 e N3 não possuem privilégios fixos implícitos.
- A iniciativa técnica de reabertura de cancelados já foi definida: mesma concessão de cancelamento e decisão de reabertura, preservando janela técnica e condições do fluxo.
- Matriz completa aprovada pelo autor em 2026-12-01. Prosseguir pelos contratos e fluxos técnicos; este bloco não exige nova aprovação.

## 2. Concluir os fluxos e contratos técnicos

- Integração com a instalação real do SupriTI: contratos, credenciais, compatibilidade, resultados desconhecidos, restauração e retirada da integração com operações ativas.
- Chamados e operações: transições de estado, concorrência, revisão de fechamento e prevenção de efeitos duplicados, incluindo associação de equipamentos e regularização dos materiais.
- Seção independente de pendências: informações exibidas, filtros e sinais de falta de progresso. As permissões de consulta aprovadas não encerram o desenho da página.
- Notificações: contratos entre serviços, prevenção de duplicidade e recuperação de falhas de entrega, além dos avisos documentais ainda pendentes.
- Abertura pública: origem confiável do IP, recebimento e interrupção de uploads, aplicação concorrente dos limites e prevenção de chamados duplicados.

## 3. Completar inventário, cadastros e conhecimento

- Wazuh: vínculo entre computador e agente, referência quando faltar coleta, componentes comparados, critérios de validade e retenção mínima.
- Cadastros configuráveis: modelo e limites, campos concretos permitidos em listas externas e internas e validações de alterações concorrentes.
- Base de conhecimento: autoria, revisão, versões, vínculos com soluções, retirada e republicação. As permissões de consulta e publicação já aprovadas não definem esses procedimentos.

## 4. Fechar operação e recuperação

- Backup consistente: mecanismo efetivo de pausa das gravações dos três serviços, operações em andamento, retomada após falha e verificação de restauração. Agenda e retenção locais já foram escolhidas.
- Supervisão dos serviços: persistência dos controles locais, recuperação de gravações interrompidas, coordenação entre arquivos e PostgreSQL, perda de exclusividade e intervenção operacional.
- Implantação e reversão: procedimentos concretos, tratamento de falhas e metas verificáveis de capacidade e tempo de resposta. A escolha de Docker Compose e da VM não encerra esses procedimentos.

## 5. Completar as etapas restantes do egm-draft

- Consolidar o plano técnico, atualizar as listas antigas de questões abertas e obter aprovação da seção completa.
- Redigir e aprovar as alternativas consideradas a partir das decisões documentadas.
- Redigir e aprovar o plano detalhado de implementação: todos os arquivos afetados, justificativas e verificação, sem implementar nesta etapa.
- Reconciliar rascunho e brief, submeter divergências materiais ao autor e definir o destino final do desenho.
- Finalizar o documento e encaminhá-lo para egm-review.

## Já resolvido nesta conversa

- Solicitação de reabertura em sete dias, com aceite posterior permitido, sem anotação prévia ou preenchimento de datas; o técnico confere o prazo no canal externo e o sistema registra a decisão automaticamente.
- Aplicação da mesma avaliação aos pedidos após cancelamento técnico.
- Permissão de reabertura técnica direta de chamados resolvidos.
- Dispensa dos avisos de divergência de localização e leitura das próprias notificações.
- Retomadas operacionais de materiais com estoque e reservas, sem liberar suspensão administrativa indevidamente.
- Consulta das pendências de materiais e de vínculo de equipamento pelo acesso vigente ao chamado.
- Registro provisório de materiais com registro técnico e fechamento; identificação oficial posterior com estoque e reservas.

As listas antigas do rascunho ainda contêm questões respondidas por decisões posteriores. Não devem ser usadas isoladamente como lista atual de trabalho.
