Documentação detalhada sobre a instalação do ambiente de desenvolvimento e suas especificidades.

- ### Falha de Certificado SSL para download e instalação via PIP (Ubuntu Mate 16.10)

  Baixei o source do python3.6.1 "python3.6_3.6.1-rc1.orig.tar.xz" e descompactei com o comando : 
  ```tar Jxvf python3.6_3.6.1-rc1.orig.tar.xz``` na minha $HOME.
 
   executei os passos : \
   $ ```cd Python-3.6.1rc1``` \
   $ ```./configure``` \
   $ ```make``` \
   $ ```sudo make install``` 

   PS : Para compilar o source é necessário que estejam instalados os pacotes 'build-essential e zlib':

   $ ```sudo apt install build-essential, zlib``` \
   Depois de instalado criei um virtualenv com o comando: \ ```python3 -m venv caminho-da-env``` \, subi a virtualenv
   com : \ $ ```source caminho-da-env/bin/activate ```, \ e ao usar o "pip" para instalar os pacotes que precisava para  meu  projeto , deu o erro de "falha de certificado SSL/TLS...".
   A Solução foi baixar os pacote ssl, e aproveitei e baixei o xml2 com o comando:
   $ ```sudo apt install libssl-dev,libxml2-dev``` \
   Depois disso, acessei a pasta do source do python : \
   Executei os comandos : \
   $ ```cd Python-3.6.1rc1 ``` \
   $ ```./configure ```\
   $ ```make ``` \
   $ ```sudo make altinstall```
   Criei uma nova virtualenv e consegui instalar os pacotes com o pip sem problemas.
   


   
   