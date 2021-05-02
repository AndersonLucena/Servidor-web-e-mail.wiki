
O Postfix é um Agente de Transferência de E-mail (MTA) de código aberto popular que pode ser usado para rotear e entregar e-mails em um sistema Linux.

Para instalar, execute o seguinte comando: $ sudo apt-get install postfix


![Instalar Postfix](https://github.com/AndersonLucena/Servidor-web-e-mail/blob/master/Postfix/1.png)

A próxima é a System mail name, use seu domínio:

![](https://github.com/AndersonLucena/Servidor-web-e-mail/blob/master/Postfix/2.png)

Depois de instalado, pode localizar as configurações do postfix em /etc/postfix/main.cf. Verifique a versão e se o postfix está ativo com os seguintes comandos: $ postconf mail_version $ sudo systemctl status postfix

![](https://github.com/AndersonLucena/Servidor-web-e-mail/blob/master/Postfix/3.png)

Para testar o Postfix, use o seguinte comando: $ telnet gmail-smtp-in.l.google.com 25

![](https://github.com/AndersonLucena/Servidor-web-e-mail/blob/master/Postfix/4.png)



