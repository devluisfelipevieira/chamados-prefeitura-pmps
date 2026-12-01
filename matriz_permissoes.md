# Matriz consolidada de permissões — para revisão

Fonte: [decisões do desenho](./design_draft.md). Esta tabela reúne as concessões aprovadas; não cria permissões novas. Os nomes são descritivos e não fixam identificadores de API.

Toda ação protegida exige conta ativa, sessão válida e verificação no servidor. As concessões de todos os grupos do técnico se acumulam. Acesso ao chamado e demais condições do fluxo continuam obrigatórios quando aplicáveis.

| Concessão por grupo | Ações abrangidas e limites principais |
| --- | --- |
| Administrar grupos e permissões | Gerir grupos e vínculos, conceder qualquer permissão, inclusive à própria conta; alterar retenção de anexos; trocar avaliador e cancelar solicitações documentais de outros autores enquanto pendentes. Não decidir no lugar do avaliador. Proteger a última conta administradora ativa. |
| Criar usuários | Criar contas da equipe. O grupo inicial recebe esta concessão e administração de grupos; não recebe automaticamente todas as funções operacionais. |
| Gerir contas existentes | Redefinir senha, desativar e reativar contas conforme o fluxo aprovado. Suspender operações por suspeita exige também gestão de pendências. |
| Consultar triagem | Consultar chamados novos na fila, quadro e detalhes. Não concede acesso aos demais chamados. |
| Consultar demais chamados | Consultar os chamados fora da triagem. Não concede acesso à triagem. |
| Assumir e alterar participantes | Assumir exige também ambas as consultas; alterar participantes após triagem exige acesso ao chamado e preservação de substituto antes de remover o último participante. |
| Alterar prioridade e categoria | Alterar ambas com acesso ao chamado, sem exigir assumir ou participar. Preservar formulário, respostas e histórico. |
| Registro técnico e fechamento | Registrar intervenções, diagnóstico e solução; confirmar fechamento por resolução; registrar material provisório durante indisponibilidade; vincular diferença de hardware a chamado, com acesso vigente ao chamado e à evidência e justificativa, conforme complemento escolhido pelo autor. Fechamento com consumo exige a autorização de materiais prevista no fluxo. |
| Cancelamento e decisão de reabertura | Cancelar; aceitar ou recusar pedidos; reabrir por iniciativa técnica chamados resolvidos ou cancelados dentro de sete dias, com motivo. Pedidos externos feitos dentro do prazo podem ser aceitos depois. |
| Estoque e reservas | Consultar estoque, reservar, ajustar e liberar; confirmar consumo na revisão de fechamento; identificar produto de material provisório; solicitar retomada operacional ou nova sincronização após correção de saldo; confirmar devolução física e autorizar entrada estritamente vinculada ao consumo original, conforme complemento escolhido pelo autor após aprovação da matriz. Não libera suspensão administrativa por suspeita nem autoriza correção livre de saldo. |
| Gerir pendências de materiais | Autorizar retomada ou cancelar intenção suspensa administrativamente, conforme estado. Suspensão no fluxo de desativação exige também gestão de contas. Conforme complemento escolhido pelo autor, conduzir e concluir regularização assistida de operações vencidas, com acesso vigente ao chamado e protocolo de exclusão de efeitos antigos e substituição controlada. Não desfaz efeitos externos nem resolve resultado desconhecido por simples confirmação humana. |
| Configurar e publicar formulários | Configurar e publicar formulários externos e internos conforme as validações aprovadas. |
| Administrar cadastros | Administrar tipos, campos e registros conforme o fluxo aprovado; com acesso ao computador, confirmar, corrigir e remover vínculos com agentes Wazuh, conforme complemento escolhido pelo autor. Não contorna a permissão específica de retificação de localização nem autoriza alterações no Wazuh externo. |
| Consultar cadastros e ativos | Consultar registros e histórico técnico do ativo. Não concede acesso aos chamados referenciados nem edição do cadastro. |
| Retificar localização | Corrigir diretamente a localização de ativo acessível, registrando autoria e histórico e validando concorrência. Não equivale à transferência oficial. |
| Preparar e publicar artigos | Preparar, publicar e retirar artigos da consulta da equipe. Procedimentos de versões, revisão e republicação ainda precisam ser detalhados. |
| Baixar backups | Download autenticado de arquivos de backup, com registro administrativo e sem acesso público. |
| Consultar histórico administrativo | Ler registros administrativos; não concede as ações registradas nem download de backups. |

## Ações sem concessão própria adicional

| Ação | Autorização e limites |
| --- | --- |
| Consultar e marcar próprias notificações como lidas | Conta técnica ativa e autenticada, somente destinatária. Abertura do chamado exige acesso separado. |
| Consultar base de conhecimento | Conta técnica ativa e autenticada, independentemente do grupo, para artigos disponibilizados à equipe. |
| Usar formulário interno | Pertencer a grupo associado ao formulário. A associação autoriza abrir e não amplia a consulta posterior. |
| Acrescentar, visualizar e baixar anexos em chamado comum | Acesso vigente ao chamado, conforme estados e limites do fluxo. |
| Marcar ou desmarcar preservação de anexos | Acesso vigente ao chamado, sem participação ou concessão administrativa adicional. |
| Dispensar avisos de divergência de localização | Acesso vigente ao chamado; dispensa conjunta com histórico, sem alterar localização. |
| Consultar pendências de materiais e vínculo de equipamento | Acesso vigente ao chamado; não concede ações operacionais nem acesso adicional ao cadastro do ativo. |
| Associar, acrescentar ou substituir computador no chamado | Acesso ao chamado e ao computador ativo selecionado. Remover vínculo sem substituto exige acesso ao chamado. |
| Criar solicitação documental | Acesso vigente ao chamado; sem participação obrigatória. Decisão exige avaliador designado, versão e estado válidos; o autor original não pode ser seu próprio avaliador. |
| Editar e decidir proposta como avaliador | Designação e acesso vigente ao chamado; edição fora de bloqueio de análise; decisão sobre versão atual conferida. Preservar autoria original e histórico. |
| Trocar avaliador ou cancelar a própria solicitação | Autor técnico, conforme estado pendente e demais condições do fluxo. Intervenção sobre outros autores exige administrar grupos. |
| Operar transferência conforme fluxo aprovado | Acesso vigente ao chamado para solicitar conclusão, cancelar antes do processamento, corrigir documentos e reabrir para correção documental sem limite de prazo. Validar documentos, estado e demais condições específicas. Editar itens antes do processamento exige registro técnico e fechamento. |

## Configuração inicial escolhida

O autor escolheu criar os grupos de atendimento pelo painel. A instalação cria apenas a conta inicial e o grupo administrativo restrito já definidos, com administração de grupos e criação de usuários. Não criar automaticamente grupos de atendimento adicionais. O administrador cria os demais grupos, escolhe suas permissões e vincula as contas pelo painel. N1, N2 e N3 não têm privilégios fixos nem recebem concessões por causa do nome.

O autor aprovou a matriz completa em 2026-12-01. Os contratos de implementação continuam no plano técnico; esta aprovação não autoriza implementação nem encerra os demais blocos do desenho.
