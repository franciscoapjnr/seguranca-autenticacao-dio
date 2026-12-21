# Segurança de autenticação em FTP, Web e SMB

Projeto do curso **Cibersegurança do Zero à Prática**, na DIO. Este trabalho segue a modalidade documental prevista no desafio. Os cenários são analisados conceitualmente e os sinais descritos são exemplos hipotéticos.

## Objetivo

Comparar força bruta e password spraying, identificar os indícios que cada tentativa pode deixar nos registros e propor controles para reduzir o risco de acesso indevido.

## Ambiente de referência

O desafio propõe Kali Linux como estação de auditoria e Metasploitable 2 como alvo de laboratório. O DVWA representa a aplicação web vulnerável e o Medusa é a ferramenta de auditoria de autenticação discutida no curso. No VirtualBox, a rede **somente anfitrião (host-only)** permite a comunicação entre o computador anfitrião e as VMs ligadas à mesma rede virtual. A configuração de referência mantém as VMs vulneráveis sem adaptadores adicionais em modo bridge ou NAT.

## Cenários e controles

| Serviço | Cenário estudado | Sinais defensivos esperados | Mitigação |
| --- | --- | --- | --- |
| FTP | Força bruta contra uma conta, com várias tentativas de senha | Falhas repetidas para o mesmo usuário, possivelmente seguidas de sucesso | Desativar FTP quando dispensável. Quando a finalidade for transferência de arquivos, avaliar SFTP com autenticação por chaves e restringir os endereços autorizados a se conectar. |
| Web (DVWA) | Automação de tentativas no formulário de login | Aumento de falhas de autenticação por conta ou origem. Um formulário pode retornar HTTP 200 mesmo quando o login falha. | Limitar tentativas por conta e origem, adotar MFA e registrar o resultado da autenticação na aplicação. |
| SMB | Password spraying, com uma senha comum testada contra várias contas | Falhas distribuídas entre vários usuários, com poucas tentativas por conta. Um pico pode aparecer ao agrupar os eventos por origem. | Restringir SMB aos segmentos necessários, revisar contas inativas e permissões de compartilhamento, bloquear senhas comuns onde possível e centralizar os registros. |

A enumeração de usuários, neste cenário, é estudada como risco de exposição de nomes de contas. Restringir a exposição de informações sobre contas reduz os dados disponíveis. No SMB, ter uma sessão autenticada e ter permissão para acessar um compartilhamento são verificações distintas.

## Plano de validação defensiva

1. Em ambiente autorizado, usar uma conta de teste e realizar um login válido e um login inválido manualmente. Conferir se a aplicação ou o serviço registra horário, conta, origem e resultado, sem gravar a senha.
2. Com eventos fictícios, simular dois padrões no painel de monitoramento. No primeiro, concentrar várias falhas em uma conta. No segundo, distribuir falhas por várias contas. Conferir se o painel distingue os padrões por conta e por origem.
3. Revisar a política de limitação de tentativas. Um bloqueio rígido por conta pode afetar usuários legítimos. Atrasos progressivos e alertas combinados ajudam a equilibrar proteção e disponibilidade.
4. Registrar os resultados com data, controle avaliado, evidência e conclusão. Em uma publicação pública, usar somente dados fictícios ou anonimizados.

**Status:** estudo documental. Não houve execução de ataques, validação experimental em VMs ou produção de capturas de tela.

## Conclusão

A força bruta contra uma conta aparece com mais facilidade quando os eventos são agrupados por usuário. O spraying exige também uma visão de falhas distribuídas entre contas. Em ambos os casos, cruzar os registros com autenticações bem-sucedidas ajuda a priorizar a investigação.
