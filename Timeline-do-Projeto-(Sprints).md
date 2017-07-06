### Sprint1: Definição de modelos e ferramentas para o processo de desenvolvimento (25 PTS)

**Descrição:**

Configuração de repositório de código para controle de versão e integração continua. Definir configurações locais de cada desenvolvedor para padronizar o ambiente de desenvolvimento. Criação da estrutura base do projeto seguindo padrões estabelecidos pelo próprio frameworks e boas práticas.

**Cronograma:**

`Inicio:    28/03/2017`
`Previsão:  28/04/2017`
`Conclusão: 28/04/2017`

***

### Sprint2: Cadastro de Usuário e Autenticação (149 PTS - HORAS: X)

**Descrição:**

Cadastrar um usuário no site da plataforma. Criar função para o usuário se autenticar (logar). Pesquisar e adaptar um modelo de interface existente para o projeto. Criar configuração para gerenciar a execução dos trabalhos feitos por cada desenvolvedor de forma prática e ágil.

**Cronograma:**

`Inicio:    01/05/2017`
`Previsão:  15/05/2017`
`Conclusão: 23/05/2017 - Atraso: 6 dias úteis`

O sprint realizado teve seu cronograma atrasado em seis dias úteis em função de problemas como:
* Adaptação da equipe às novas praticas e tecnologias é um processo que toma um tempo adicional e esse tempo não foi bem dimensionado.
* Para cada funcionalidade (ou a maioria delas) foram desenvolvidos casos de testes e esse trabalho foi tão grande quanto a implementação das próprias funcionalidades visto que a equipe ainda estava se adaptando à essa prática e esse tempo não foi considerado no planejamento adequadamente.
* A equipe nem sempre pode estar alocado integralmente ao projeto. Pelo menos 2 ou 3 dias com trabalho concorrente.


**Qualidade de Código**

![SONARREPORT_2017-05-23](https://lh6.googleusercontent.com/xG1TA56wWN3V8I_OSkxot1t4s7c0-v1fPlMWX_fophmA2zc_Pdfn0qboKFrDoHPKyMVrMEkQ2cCZlJ0=w1366-h659)

***
### Sprint3: Ativar conta de usuário e gerenciamento de senhas (X PTS - X HORAS)

**Descrição:**

Após o cadastro do usuário o sistema deve enviar um email para endereço de email informado para garantirmos a segurança e propriedade do email informado. O código gerado deve ser único e possui validade de 24 horas após a sua criação, o usuário pode solicitar um novo código caso não consiga ativar sua conta no período estipulado. Adicionalmente a essa funcionalidade é preciso implementar os controles de senhas de acesso ao sistema, devendo permitir que o usuário troque sua senha e recupera-la em caso de perda.

**Cronograma:**

`Inicio:    23/05/2017`
`Previsão:  05/06/2017`
`Conclusão: 06/07/2017 - Atraso: 23 dias úteis`
`Horas Prevista: 549 - Horas Executada (Estimativa): 444 - Horas Perdidas: 150 (25,25%)`


O sprint realizado teve seu cronograma atrasado em 23 dias úteis em função de problemas como:
* A equipe ainda está se adaptando ao modo de trabalho, praticas e tecnologias e isso evidentemente ainda consome um tempo adicional.
* Como testar as funcionalidades desenvolvidas consome tanto tempo quando desenvolvê-las, separamos os testes em tarefas especificas para facilitar a criação, organização e gerenciamento dos testes. Contudo a quantidade de funcionalidades escaladas foram um pouco além da capacidade de execução considerando que tivemos alguns impeditivos não previstos e que levaram mais tempo do que o imaginado para resolvê-los.
* A entrada de um novo integrante à equipe também exigiu uma quantidade de horas adicionais para ambientar e integra-lo às demais tarefas do projeto.
* Inicialmente a troca da senha não estava prevista no projeto, mas por equivoco na leitura ela foi iniciada e então à incluímos ao sprint mesmo após o seu início.
* A forma como erros no sistema eram notificadas precisou ser ajustadas para padronizar erros de front-end e back-end, bem como permitir a notificação de múltiplos erros.
* Foi necessário readequar os arquivos de formulários utilizando abstração de campos comuns a múltiplos formulários evitando assim a reescrita de campos já definidos.
* Uma das tarefas de ambientação do novo integrante ao projeto foi a criação de testes dos formulários que ainda não possuíam qualquer teste implementado. Em função disso caímos em um outro problema também que consumiu um tempo significativo mas que agora permitirá que o formulários sejam testados usando classes abstratas evitando redundância de código desnecessariamente.
* Numa proporção bem menor comparado ao sprint anterior, a equipe nem sempre pode estar alocado integralmente ao projeto mas nesse sprint essa interferência teve menor ocorrência. Adicionalmente a essas questões foi necessário que parte da equipe estivesse ausente em momentos pontuais. Diego participou de um evento do SEBRAE em vitória (Virada Empreendedora - 08/06/2017), César precisou resolver questões do micro empreendedor individual (13/06/2017) e não pode vir em função de paralisação em Guarapari (16/06/2017). Nos dias 19, 20 Diego precisou dividir seu horário de trabalho para desenvolver o projeto da Digitar, e no dia 21/06/2017 precisou estar ausente para um reunião na referida empresa.
Com suas tarefas entregues César aproveitou o tempo em que elas estão sob revisão para desenvolver um problema do Melinux para que o mesmo possa utilizar o compilador Harbor.
* Problemas com o compilador Harbor para o sistema antiga comprometeu o tempo total de César até dia 07/07/2017. No dia 03/07 Diego e Helder estiveram em um cliente na parte da tarde. Diego precisou dividir sua atenção com o projeto do TCC do dia 28/06 ao dia 04/07.
* Validar as entregas consumiu bem mais tempo além do planejado. Tarefas cujo descrição não é extremamente clara abre espaço para implementações fora dos padrões sintáticos, estruturais e de boas práticas. Inúmeros casos de uniformidade foram observados nesse sprint e adequá-los também consumiu um tempo fora do previsto. 
