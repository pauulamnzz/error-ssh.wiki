(local)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/claves_d
ssh-copy-id -p 50603 [jopae2@pro.ausiasmarch.es](mailto:jopae2@pro.ausiasmarch.es)
(entra bastion)
ssh -A -p 50603 [jopae2@pro.ausiasmarch.es](mailto:jopae2@pro.ausiasmarch.es)
(muestra keys)
cat ~/.ssh/authorized_keys(debe haber 1 key)

(bastion)
ssh-copy-id -p 22 [jopae3@172.16.2.10](mailto:jopae3@172.16.2.10)
(entrar a sevidor)
ssh -A -p 22 [jopae3@172.16.2.10](mailto:jopae3@172.16.2.10) 
(muestra keys)
cat ~/.ssh/authorized_keys(debe haber 2 keys)