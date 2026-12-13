Desafio DIO - Brute Force com Kali e Medusa
Esse repositório é da entrega do laboratório de cibersegurança da DIO. A ideia aqui foi entender na prática como funciona um ataque de força bruta e password spraying usando o Medusa no Kali Linux, e também anotar o que dá pra fazer pra evitar que isso aconteça em sistemas reais.
Como montei o ambiente
Pra testar tudo sem problema e sem sair da minha máquina, subi duas VMs no VirtualBox ligadas em rede interna (Host-Only):
Kali Linux (192.168.56.102) pra rodar os comandos do Medusa
Metasploitable 2 (192.168.56.101) como alvo dos testes
Deixei aqui no repo dois arquivos de texto simples (usuarios.txt e senhas.txt) com algumas combinações básicas só pra validar os comandos.
Os testes que fiz
FTP
Primeiro rodei o Medusa apontando pras duas wordlists contra o serviço FTP do Metasploitable:
```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp
```
Como o Metasploitable vem com login padrão de fábrica, ele achou bem rápido o usuário msfadmin com a senha msfadmin e já mostrou o SUCCESS na tela.
Password Spraying no SMB
Depois testei uma abordagem um pouco diferente no SMB. Em vez de jogar várias senhas em um usuário só, usei o -p minúsculo pra testar a mesma senha (msfadmin) em todos os usuários da lista. Na vida real isso ajuda a não travar a conta por excesso de erro:
```bash
medusa -h 192.168.56.101 -U usuarios.txt -p msfadmin -M smbnt
```
Formulário Web (DVWA)
No caso do login web da DVWA, o comando muda um pouco porque precisa passar o caminho do formulário e a mensagem de erro que a página devolve quando o login falha:
```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M web-form -m FORM:"dvwa/login.php" -m DENY-SIGNAL:"Login failed" -m FORM-DATA:"post?username=&password=&Login=Login"
```
O que fazer pra proteger
Vendo o quanto foi fácil acertar o login, dá pra notar que alguns cuidados básicos já resolveriam boa parte do problema:
Configurar bloqueio temporário se alguém errar a senha umas 3 ou 5 vezes seguidas.
Ativar autenticação em dois fatores (MFA) sempre que der, porque só a senha não garante mais nada.
Usar alguma ferramenta tipo o Fail2Ban pra bloquear automaticamente o IP de quem fica tentando várias vezes.
Trocar qualquer senha padrão antes de colocar um servidor no ar.
Parar de usar FTP comum e mudar pra SFTP.
Conclusão
O teste mostra na prática por que senha fraca ou padrão cai tão rápido quando alguém usa uma ferramenta automatizada. Hoje em dia tem que juntar várias camadas de proteção (bloqueio de tentativas, MFA, monitoramento de IP) pra não deixar uma porta aberta desse jeito.
