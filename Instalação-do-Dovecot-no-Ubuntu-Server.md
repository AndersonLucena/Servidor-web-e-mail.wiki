Dovecot é um servidor de IMAP e POP3 open source para sistemas Linux e UNIX.
vamos utilizar o seguinte comando de instalação: $ sudo apt-get install dovecot-imapd dovecot-pop3d

Depois , reinicie o dovecot: $ sudo service dovecot restart

https://github.com/AndersonLucena/Servidor-web-e-mail/blob/master/Dovecot/2.png

Para testar se está tudo certo com o dovecot, utilize: telnet localhost pop3