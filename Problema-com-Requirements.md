## Problemas na importação de recursos via pip

Na instalação das dependencias para o [django-conversor](https://django-compressor.readthedocs.io/en/latest/quickstart/#installation) ocorreu o seguinte erro:

`error: Microsoft Visual C++ 14.0 is required. Get it with "Microsoft Visual C++ Build Tools": http://landinghub.visualstudio.com/visual-cpp-build-tools`

Para resolve-lo pode ser necessário instalar as dependencias rjsmin e rcssmin antes utilizando o comando:

`pip install rjsmin --install-option="--without-c-extensions"`

`pip install rcssmin --install-option="--without-c-extensions"`

`pip install django-compressor --upgrade`

Fonte: **https://github.com/django-compressor/django-compressor/issues/807**