# Guia básico para os desenvolvedores
1. [encontro 1: introdução](#encontro-1-introdução)
   1. Tecnologias envolvidas
   2. [Entidades principais e secundárias e diagrama de relacionamento de entidade](#entidades-principais-e-secundárias-e-diagrama-de-relacionamento-de-entidade)
   3. [Subindo ambiente de desenvolvimento](#subindo-ambiente-de-desenvolvimento)
   4. [Script `shell.sh` e breakpoint com `eval(\psy\sh())`](#script-shellsh-e-breakpoint-com-evalpsysh)
   5. [Ciclo de vida da aplicação](#ciclo-de-vida-da-aplicação)
   6. [Visão geral dos hooks, como habilitar os logs e como utilizar](#visão-geral-dos-hooks-como-habilitar-os-logs-e-como-utilizar)
2. [encontro 2: entidades](#encontro-2-entidades)
   1. trabalhando com entidades (CRUD, os repositórios)
   2. permissões no nível do modelo e diagrama de permissões
   3. metadados, taxonomias e termos, arquivos
   4. traits de entidades
3. [encontro 3: controladores](#encontro-3-controladores)
   1. criando uma rota (GET, POST, PUT, PATCH, DELETE, ALL)
   2. retornando JSON, erro ou renderizando visão
   3. EntityController
   4. traits de controladores
4. [encontro 4: temas](#encontro-4-temas)
   1. localização
   2. em construção...
5. [encontro 5: plugins](#encontro-5-plugins)
   1. adicionando controller angular
   2. em construção...


## Encontro 1: Introdução
O intuito do primeiro encontro é prepara o desenvolvedor para a jornada que se inicia. Considera-se que o desenvolvedor possua conhecimento ao menos intermediário de PHP, orientação a objetos, Git e SQL (PostgresSQL) e tenha o docker e o docker-compose funcionando em seu computador, de preferência em ambiente Linux ou MacOS.

### Tecnologias envolvidas
No backend o Mapas Culturais é desenvolvido em PHP utilizando o [Slim v2](https://www.slimframework.com/docs/v2/) como microframework e o [Doctrine](https://www.doctrine-project.org/index.html) como ORM, entre outras bibliotecas.

No frontend são utilizados o [AngularJS](https://angularjs.org/), [xeditable](https://vitalets.github.io/x-editable/) e [leaflet](https://leafletjs.com/), entre outras bibliotecas.


### Entidades principais e auxiliares e diagrama de relacionamento de entidade
São seis as entidades principais, em torno das quais toda a plataforma é desenvolvida:

- [Agent](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/Agent.php) - Agentes
- [Space](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/Space.php) - Espaços 
- [Event](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/Event.php) - Eventos
- [Project](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/Project.php) - Projetos
- [Opportunity](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/Opportunity.php) - Oportunidades
- [Registration](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/Registration.php) - Inscrições
  
Cada uma das entidades principais conta com uma entidade auxiliar para salvamento de metadados ([AgentMeta](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/AgentMeta.php), [SpaceMeta](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/SpaceMeta.php), [EventMeta](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/EventMeta.php), [ProjectMeta](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/ProjectMeta.php), [OpportunityMeta](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/OpportunityMeta.php), [RegistrationMeta](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/RegistrationMeta.php)) além das entidades secundárias que auxiliam no desenvolvimento das funcionalidades, como por exemplo as mais importantes listadas abaixo:
- [File](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/File.php) - Arquivos
- [Term](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/Term.php) e [TermRelation](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/TermRelation.php) - Termos de taxonomias
- [AgentRelation](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/AgentRelation.php) - Agentes relacionados
- [PermissionCache](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/PermissionCache.php) e [PermissionCachePending](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/PermissionCachePending.php) - Cache de permissão

Diagrama de Relacionamento de Entidade
![Diagrama de Relacionamento de Entidade](https://github.com/mapasculturais/mapasculturais/raw/develop/documentation/ERD.png)

### Subindo ambiente de desenvolvimento
Após clonar o [repositório](https://github.com/mapasculturais/mapasculturais/) do Mapas Culturais, entre pela linha de comando na pasta [dev-scripts](https://github.com/mapasculturais/mapasculturais/tree/develop/dev-scripts) e execute o script [start-dev.sh](https://github.com/mapasculturais/mapasculturais/blob/develop/dev-scripts/start-dev.sh). Este script utiliza o Docker Compose para iniciar o ambiente utilizando o [Dockerfile de desenvolvimento](https://github.com/mapasculturais/mapasculturais/blob/develop/compose/local/Dockerfile), que é baseado no php7.2-cli e se utiliza do built-in web server do php e assim possibilitando a utilização do [PsySH](https://psysh.org/) no desenvolvimento.

```
dev-scripts]$ ./start-dev.sh
Creating dev-scripts_mapas_run ... done

aguardando o banco de dados subir corretamente...
conectado com sucesso ao banco pgsql:host=db;port=5432;dbname=mapas;user=mapas;

.
.
.
.

PHP 7.2.34 Development Server started at Wed Aug 25 00:30:56 2021
Listening on http://0.0.0.0:80
Document root is /var/www/html

```

Após a inicialização, a aplicação estará rodando e *ouvindo* a porta 80 de seu computador. Acesse http://localhost/ em seu navegador.

### Script `shell.sh` e breakpoint com `eval(\psy\sh())`
Também na pasta `dev-scripts` há o script `shell.sh`, que inicializa um console para debug interativo da aplicação, contendo algumas funções auxiliares para facilitar o debug da aplicação, como por exemplo a função `login`. Para executar este script é necessário que a aplicação já esteja rodando com o script `start-dev.sh`.

```
dev-scripts]$ ./shell.sh

================================
VARIÁVEIS DISPONÍVEIS: 
  $app, $em
  
para logar: login(id do usuário);

para criar uma ApiQuery: api($entity, $params); (exemplo: api('agent', ['@select' => 'id,name']))

para adicionar uma role a um usuário: role::add($user_id, 'roleName', $subsite_id = null); (exemplo role::add(1, 'saasSuperAdmin'))
para remover uma role a um usuário: role::remove($user_id, 'roleName', $subsite_id = null); (exemplo role::remove(1, 'saasSuperAdmin'))


Psy Shell v0.10.7 (PHP 7.2.34 — cli) by Justin Hileman
New version is available (current: v0.10.7, latest: v0.10.8)
From protected/tools/psysh.php:169:
    167: ";
    168: 
  > 169: eval(\psy\sh());
>>>
```

Também é possível definir breakpoints em qualquer ponto do código, pausando a execução e abrindo o console de debug na linha de comando. Basta adicionar o código `eval(\psy\sh());` no ponto desejado do código. 

No exemplo abaixo o código foi colocado na linha 32 do Site Controller:

```
=========================================================================
(GET) / - timestamp: 2021-08-25 04:00:46.738476
Psy Shell v0.10.7 (PHP 7.2.34 — cli-server) by Justin Hileman
From protected/application/lib/MapasCulturais/Controllers/Site.php:32:
    30:      */
    31:     function GET_index(){
  > 32:         eval(\psy\sh());
    33:         $this->render('index');
    34:     }
>>> 
```

Para sair do console e continuar a execução do script utilize o comando `exit` ou pressione `Ctrl+d`.

Recomenda-se ler a [documentação do PsySH](https://psysh.org/#docs), especialmente a parte que descreve os [comandos](https://github.com/bobthecow/psysh/wiki/Commands). Abaixo alguns comandos úteis:

- `ls` e `ls -l` lista as variáveis acessíveis no escopo.
- `trace` exibe o stack até o ponto do código
- `doc {target}` exibe a documentação do {target}, onde {target} pode ser uma função, classe ou objeto
- `help` ou `?` exibe a lista dos comandos disponíveis

Você pode inspecionar uma variável digitando o nome dela, por exemplo o `$app->plugins` (array com as instâncias dos plugins ativos no ambiente):

```PHP
>>> $app->plugins
=> [
     "EvaluationMethodTechnical" => EvaluationMethodTechnical\Plugin {#248},
     "EvaluationMethodSimple" => EvaluationMethodSimple\Plugin {#250},
     "EvaluationMethodDocumentary" => EvaluationMethodDocumentary\Plugin {#252},
     "MultipleLocalAuth" => MultipleLocalAuth\Plugin {#257},
     "AldirBlanc" => AldirBlanc\Plugin {#265},
     "AldirBlancDataprev" => AldirBlancDataprev\Plugin {#267},
   ]
```

### Ciclo de vida da aplicação
Todas as requisições se iniciam no arquivo [src/index.php](https://github.com/mapasculturais/mapasculturais/blob/develop/src/index.php) que é responsável por fazer o bootstrap da aplicação (definir uma série de [constantes](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/bootstrap-common.php#L2), inicializar o [autoloader](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/bootstrap.php#L4) de classes, ler o arquivo de [configuração](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/bootstrap.php#L13) e [instanciar e inicializar](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/bootstrap.php#L23) o objeto da aplicação) e [executar aplicação](https://github.com/mapasculturais/mapasculturais/blob/develop/src/index.php#L4)

Durante a inicialização da aplicação são executadas as seguintes operações, nesta ordem:
1. inicialização da sessão
2. inicialização dos caches da aplicação
3. registro do autoloader de classes de plugins e temas
4. inicialização do Doctrine
5. instanciação do tema
6. instanciação do Slim
7. inicialização dos plugins
8. inicialização dos módulos
9. inicialização do logger
10. inicialização do storage driver
11. inclusão dos middlewares
12. inicialização do gerenciador de rotas
13. registro de
    1. metadados e tipos de entidade
    2. controladores
    3. roles
    4. grupos de arquivos
    5. tamanhos de imagens
    6. grupos de metalist
    7. taxonomias
    8. execução dos registros dos módulos e plugins
14. inicialização do autenticador
15. inicialização do tema

Após a inicializaçào, a requisição é encaminhada para o [gerenciador de rotas](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/RoutesManager.php) que decidirá para qual [controller e action a requisiçào seguirá](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/RoutesManager.php#L106).

Uma vez no controlador, este poderá renderizar uma visão utilizando o método `$this->render('template-name');`, retornar um JSON utilizando o método `$this->json(['data' => 'value']);`, retornar um JSON de erro utilizando o método `$this->errorJson(['errorData' => 'value'], 400);`, retornar 404 utilizando `$app->pass()`, permissão negada utilizando `throw new \MapasCulturais\Exceptions\PermissionDenied`, etc

### Visão geral dos hooks, como habilitar os logs e como utilizar
Para habilitar o log dos hooks chamados na requisição, utilize a chave de configuração `app.log.hook` da seguinte maneira:
- `true` para habilitar o log de todos os hooks
- `'agent'` habilita o log de todos os hooks que tenham a palavra `agent`
- `'(agent|space).save'` habilita log para os hooks que contenham `agent.save` ou `space.save`. 
_a configuração aceita expressões regulares e é case sensitive_

@TODO: exemplos de utilização dos hooks

## Encontro 2: Entidades
em construção

## Encontro 3: Controladores
em construção

## Encontro 4: Temas
em construção

## Encontro 5: Plugins
em construção