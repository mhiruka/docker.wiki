Welcome to the docker wiki!

1 - Introdução:






Instalando o Docker no Ubuntu:
      - Utilizei o endereço: curl -fsSl https://get.docker | bash
           - Após a instalação realizar a verificação no sistema:
                - groups $USER (Mostra os grupos que o usuário corrente pertence)
Pode acontecer de não exister o grupo docker neste caso:
                 - cat /etc/group |grep docker (Isso verificara se existe o grupo docker)
                 - sudo groupadd docker (Caso não exista o grupo)
Porem caso o grupo venha a existir e esteja faltando apenas adicionar o usuário ao grupo utilize:
            - sudo usermode -aG docker $USER (Para que a alteração tenha efeito é necessario reniciar sistema)
     
