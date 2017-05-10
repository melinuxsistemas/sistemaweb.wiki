## Executar Testes

### Testes unitários no front-end

Para executar os teste basta abrir a pagina de testes:
``` Acessar: sistemaweb/test/unit/frontend/run_test.html  ```

*Cobertura de testes ainda está sendo configurado para o front-end.

### Testes unitários no back-end
Para executar os teste no back-end:
``` python manage.py test test.unit  ```

Para verificar a cobertura de testes no back (Falta configurar para ignorar arquivos indesejados)
``` coverage run manage.py test test.unit  ```


Os principais testes realizados no sistema são:
- Testes de Unidade (models, views, forms, urls)
- Testes de Integração (Validar as unidades em conjunto)
- Testes Funcionais (Testar a interface do Sistema integrando com o Behavior)

Leituras Recomendadas:
- Estruturas e Tipos de Testes: https://realpython.com/blog/python/testing-in-django-part-1-best-practices-and-examples/
- Boas Praticas de Django e Coverage: https://dezoito.github.io/2015/09/21/how-to-test-django-applications_pt1.html
- Coverage: http://coverage.readthedocs.io/en/latest/
