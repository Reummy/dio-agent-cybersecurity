# Fundamentos de segurança da informação

Este material apresenta conceitos básicos para analisar riscos e proteger sistemas. Segurança não é apenas impedir invasões: também é preservar os dados e manter os serviços confiáveis.

## Vulnerabilidade, ameaça e risco

- **Vulnerabilidade** é uma fraqueza em um sistema, processo ou controle que pode ser aproveitada ou causar falhas. Exemplos: consulta SQL montada com entrada não confiável, senha fraca ou serviço sem atualização.
- **Ameaça** é uma pessoa, grupo, evento ou condição capaz de causar dano. Uma ameaça pode ser intencional, como um invasor, ou acidental, como uma falha humana ou pane de infraestrutura.
- **Risco** é a possibilidade de uma ameaça explorar uma vulnerabilidade e produzir impacto. Ele depende do contexto, da probabilidade, da exposição, dos controles existentes e do valor do ativo afetado.

Em termos simples: a vulnerabilidade é a fraqueza; a ameaça é o que pode causar o dano; o risco combina a chance de isso acontecer com as consequências. Uma falha identificada não significa, por si só, que houve exploração.

## Tríade CID

A tríade CID reúne três objetivos fundamentais:

- **Confidencialidade:** somente pessoas e sistemas autorizados acessam a informação. Controle de acesso e criptografia ajudam a protegê-la.
- **Integridade:** a informação permanece correta e só é alterada de forma autorizada. Permissões, validações e trilhas de auditoria contribuem para isso.
- **Disponibilidade:** sistemas e dados ficam acessíveis quando necessários. Redundância, backups testados, monitoramento e planos de recuperação ajudam a mantê-la.

Uma medida pode beneficiar mais de um objetivo, mas também pode criar compromissos. Por exemplo, controles de acesso protegem a confidencialidade, enquanto uma configuração incorreta pode impedir usuários legítimos de acessar o serviço.

## Boas práticas

1. **Aplique o menor privilégio:** conceda a cada usuário, serviço e componente apenas as permissões necessárias.
2. **Trate entradas como não confiáveis:** valide formato e limites, mas use também mecanismos seguros próprios do contexto. Em SQL, use consultas parametrizadas; validação isolada não substitui parametrização.
3. **Proteja credenciais:** não grave senhas em texto puro; use uma função de hash de senha adequada e parâmetros seguros para sua configuração. Não inclua segredos no código ou em logs.
4. **Use autenticação e autorização apropriadas:** autenticar confirma a identidade; autorizar define o que ela pode fazer. Verifique autorização em cada operação sensível.
5. **Mantenha componentes atualizados:** acompanhe correções de segurança e remova dependências e serviços sem necessidade.
6. **Adote configurações seguras por padrão:** desative recursos desnecessários, proteja dados em trânsito e em repouso conforme o risco e evite expor mensagens internas de erro.
7. **Registre e monitore eventos relevantes:** proteja os logs, limite dados pessoais e segredos neles e estabeleça alertas para atividades suspeitas.
8. **Faça backups e teste a recuperação:** um backup só é confiável quando pode ser restaurado dentro dos objetivos necessários.
9. **Teste com autorização e escopo definidos:** trabalhe apenas em sistemas próprios ou com permissão explícita. Use ambientes controlados e evite afetar dados ou serviços reais.
10. **Revise e melhore continuamente:** considere ameaças, impacto, controles existentes e mudanças no sistema; segurança é um processo, não uma configuração única.

## Como usar estes conceitos numa análise

Descreva a fraqueza observada e os ativos afetados; identifique ameaças plausíveis sem presumir que houve exploração; estime probabilidade e impacto com base no contexto disponível; e recomende controles que reduzam a chance ou as consequências. Separe fatos observados de hipóteses e indique quando faltam informações para concluir.
