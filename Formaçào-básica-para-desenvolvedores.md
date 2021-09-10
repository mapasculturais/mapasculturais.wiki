1. [Introdução](#introdução)
   1. [Tecnologias envolvidas](#tecnologias-envolvidas)
   2. [Entidades principais e secundárias e diagrama de relacionamento de entidade](#entidades-principais-e-secundárias-e-diagrama-de-relacionamento-de-entidade)
   3. [Subindo ambiente de desenvolvimento](#subindo-ambiente-de-desenvolvimento)
   4. [Script `shell.sh` e breakpoint com `eval(\psy\sh())`](#script-shellsh-e-breakpoint-com-evalpsysh)
   5. [Ciclo de vida da aplicação](#ciclo-de-vida-da-aplicação)
   6. [Visão geral dos hooks](#visão-geral-dos-hooks)
   7. [MagicGetter e MagicSetter](#magicgetter-e-magicsetter)
2. [Entidades](#entidades)
   1. [Trabalhando com entidades (CRUD e os repositórios)](#trabalhando-com-entidades-crud-e-os-repositórios)
   2. [Permissões no nível do modelo e diagrama de permissões](#permissões-no-nível-do-modelo-e-diagrama-de-permissões)
   3. [Metadados, taxonomias e termos, arquivos](#metadados-taxonomias-e-termos-arquivos)
   4. [Traits de entidades](#traits-de-entidades)
3. [Controladores](#controladores)
   1. [Registrando um controlador](#registrando-um-controlador)
   2. [Criando uma rota (GET, POST, PUT, PATCH, DELETE, ALL)](#criando-uma-rota-get-post-put-patch-delete-all)
   3. [Retornando JSON, erro ou renderizando visão](#retornando-json-erro-ou-renderizando-visão)
   4. [EntityController](#entitycontroller)
   5. [Requerendo autenticação e checagem de permissão](#requerendo-autenticação-e-checagem-de-permissão)
   6. [Traits de controladores](#traits-de-controladores)
4. [Backend dos temas](#backend-dos-temas)
   1. [Layouts, Visões e Template parts](#layouts-visões-e-template-parts)
   2. [Funções de template](#funções-de-template)
   3. [Resolução de nome de arquivo](#resolução-de-nome-de-arquivo)
   4. [Assets](#assets)
   5. [jsObject](#jsobject)
   6. [localização](#localização)
5. [Frontend dos temas](#frontend-dos-temas)
   1. [Sass](#sass)
   2. [Javascript](#javascript)
   3. [X-editable](#x-editable)
   4. [AngularJs](#angularjs)
   
6. [Plugins](#plugins)
   1. [Base do plugin e como habilitar ele na aplicação](#base-do-plugin-e-como-habilitar-ele-na-aplicação)
   2. [Configurações de um plugin](#configurações-de-um-plugin)
   3. [Utilizando hooks](#utilizando-hooks)
   4. [Registrando metadados](#registrando-metadados)
   5. [Criando um controlador](#criando-um-controlador)
   6. [Criando uma entidade](#criando-uma-entidade)
   7. [Criando EntityController para a entidade criada](#criando-entitycontroller-para-a-entidade-criada)
   8. [Criando módulo AngularJs](#criando-módulo-angularjs)


# Introdução
[assista ao vídeo](https://www.youtube.com/watch?v=l_178OxSuoM)

O intuito deste primeiro primeiro capítulo é prepara o desenvolvedor para a jornada que se inicia. Considera-se que o desenvolvedor possua conhecimento ao menos intermediário de PHP, orientação a objetos, Git e SQL (PostgresSQL) e tenha o docker e o docker-compose funcionando em seu computador, de preferência em ambiente Linux ou MacOS.

## Tecnologias envolvidas
No backend o Mapas Culturais é desenvolvido em PHP utilizando o [Slim v2](https://www.slimframework.com/docs/v2/) como microframework e o [Doctrine](https://www.doctrine-project.org/index.html) como ORM, entre outras bibliotecas como o [Respect\Validation](https://respect-validation.readthedocs.io/)

No frontend são utilizados o [AngularJS](https://angularjs.org/), [xeditable](https://vitalets.github.io/x-editable/) e [leaflet](https://leafletjs.com/), entre outras bibliotecas.


## Entidades principais e auxiliares e diagrama de relacionamento de entidade
São seis as entidades principais, em torno das quais toda a plataforma é desenvolvida:

- [Agent](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/Agent.php) - Agentes
- [Space](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/Space.php) - Espaços 
- [Event](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/Event.php) - Eventos
- [Project](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/Project.php) - Projetos
- [Opportunity](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/Opportunity.php) - Oportunidades
- [Registration](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/Registration.php) - Inscrições
  
Cada uma das entidades principais conta com uma entidade auxiliar para salvamento de metadados ([AgentMeta](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/AgentMeta.php), [SpaceMeta](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/SpaceMeta.php), [EventMeta](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/EventMeta.php), [ProjectMeta](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/ProjectMeta.php), [OpportunityMeta](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/OpportunityMeta.php), [RegistrationMeta](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/RegistrationMeta.php)) além das entidades secundárias que auxiliam no desenvolvimento das funcionalidades, como por exemplo as mais importantes listadas abaixo:
- [File](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/File.php) - Arquivos
- [Term](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/Term.php) e [TermRelation](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/TermRelation.php) - Termos de taxonomias
- [AgentRelation](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/AgentRelation.php) - Agentes relacionados
- [PermissionCache](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/PermissionCache.php) e [PermissionCachePending](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/PermissionCachePending.php) - Cache de permissão

Diagrama de Relacionamento de Entidade
![Diagrama de Relacionamento de Entidade](https://github.com/mapasculturais/mapasculturais/raw/develop/documentation/ERD.png)

## Subindo ambiente de desenvolvimento
Após clonar o [repositório](https://github.com/mapasculturais/mapasculturais/) do Mapas Culturais, entre pela linha de comando na pasta [dev-scripts](https://github.com/mapasculturais/mapasculturais/tree/develop/dev-scripts) e execute o script [start-dev.sh](https://github.com/mapasculturais/mapasculturais/blob/master/dev-scripts/start-dev.sh). Este script utiliza o Docker Compose para iniciar o ambiente utilizando o [Dockerfile de desenvolvimento](https://github.com/mapasculturais/mapasculturais/blob/master/compose/local/Dockerfile), que é baseado no php7.2-cli e se utiliza do built-in web server do php e assim possibilitando a utilização do [PsySH](https://psysh.org/) no desenvolvimento.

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

## Script `shell.sh` e breakpoint com `eval(\psy\sh())`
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

## Ciclo de vida da aplicação
Todas as requisições se iniciam no arquivo [src/index.php](https://github.com/mapasculturais/mapasculturais/blob/master/src/index.php) que é responsável por fazer o bootstrap da aplicação (definir uma série de [constantes](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/bootstrap-common.php#L2), inicializar o [autoloader](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/bootstrap.php#L4) de classes, ler o arquivo de [configuração](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/bootstrap.php#L13) e [instanciar e inicializar](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/bootstrap.php#L23) o objeto da aplicação) e [executar aplicação](https://github.com/mapasculturais/mapasculturais/blob/master/src/index.php#L4)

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

Após a inicializaçào, a requisição é encaminhada para o [gerenciador de rotas](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/RoutesManager.php) que decidirá para qual [controller e action a requisiçào seguirá](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/RoutesManager.php#L106).

Uma vez no controlador, este poderá renderizar uma visão utilizando o método `$this->render('template-name');`, retornar um JSON utilizando o método `$this->json(['data' => 'value']);`, retornar um JSON de erro utilizando o método `$this->errorJson(['errorData' => 'value'], 400);`, retornar 404 utilizando `$app->pass()`, permissão negada utilizando `throw new \MapasCulturais\Exceptions\PermissionDenied`, etc

## Visão geral dos hooks
Hooking (enganchar em inglês) é a forma que o Mapas Culturais oferece ao desenvolvedor para que ele possa alterar ou estender o comportamento padrão da aplicação, sem que para isso ele precise modificar seu código. Há hooks espalhados por toda a aplicação e estes estão divididos basicamente em 2 grandes grupos: os hooks de template (template hooks), que como o nome diz são definidos nos arquivos de template dos temas, plugins ou módulos, e os hooks da aplicação, que são definidos no core da aplicação.

### Template Hooks
Os template hooks são definidos chamando o método `applyTemplateHook` do tema, que recebe 2 parâmetros para nomear o hook (`$name` e `$sufix`), além dos argumentos que serão passados para o callback *enganchado*. Os hooks definidos por este método receberão o nome `template(controllerId.actionName.nome-do-hook):sufix`. Costuma-se utilizar 4 sufixos para cada nome de hook: `before`, `begin`, `end`, `after`, como no exemplo abaixo, possibilitando que sejam incluidos código antes, no início, no fim ou depois da div:

```PHP
<?php $this->applyTemplateHook('minha-div', 'before') ?>
<div id='minha-div'>
   <?php $this->applyTemplateHook('minha-div', 'begin') ?>
   <!-- aqui vai o conteúdo da div -->
   <?php $this->applyTemplateHook('minha-div', 'end') ?>
</div>
<?php $this->applyTemplateHook('minha-div', 'after') ?>
```
### Hooks da aplicação
Os hooks da aplicação são os que estão espalhados nas classes do core do Mapas Culturais. Estes são definidos utilizando os métodos `applyHook` ou `applyHookBoundTo` da aplicação (classe `MapasCulturais\App`);
### Habilitando logs de hook
Para habilitar o log dos hooks chamados na requisição, utilize a chave de configuração `app.log.hook` da seguinte maneira:
- `true` para habilitar o log de todos os hooks
- `'agent'` habilita o log de todos os hooks que tenham a palavra `agent`
- `'(agent|space).save'` habilita log para os hooks que contenham `agent.save` ou `space.save`. 
_a configuração aceita expressões regulares e é case sensitive_

### Utilizando os hooks
Costuma-se utilizar os hooks no método `_init` do tema, módulo ou plugin, como no exemplo abaixo para adicionar um texto no início da `div#minha-div` na home da aplicação (controller `Site`, action `GET_index`):

```PHP
$app->hook('template(site.index.minha-div):begin', function () {
   echo '<p> Texto inserido no início da div </p>';
});
```

## MagicGetter e MagicSetter
O Mapas Culturais implementa em dois [traits](https://www.php.net/manual/pt_BR/language.oop5.traits.php) os métodos mágicos [__get](https://www.php.net/manual/pt_BR/language.oop5.overloading.php#object.get) e [__set](https://www.php.net/manual/pt_BR/language.oop5.overloading.php#object.set) da maneira exemplificada abaixo:

```PHP
class MinhaClasse {
   use MagicGetter, MagicSetter;

   protected $_nome;

   function getNome() {
      return $this->_nome;
   }

   function setNome($val) {
      $this->_nome = strtoupper($val);
   }
}

$obj = new MinhaClasse;
$obj->nome = 'teste';

echo $obj->nome; // imprimirá 'TESTE';
```

# Entidades
[assista ao vídeo](https://www.youtube.com/watch?v=YiahGRWbkQE)

O Mapas Culturais utiliza o [Doctrine](https://www.doctrine-project.org/index.html) como ORM, e para o Doctrine as entidades representam um mapeamento entre o modelo orientado a objetos e o modelo relacional do banco de dados. Uma classe de entidade representa uma tabela enquanto uma instância dessa classe representa uma entrada nesta tabela.

O Mapas Culturais implementa na classe [MapasCulturais\Entity](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entity.php) uma abstração em cima das entidades do Doctrine para facilitar a validação da entidade, as operações CRUD e ao mesmo tempo cuidar das permissões, impedindo que um usuário faça operações e/ou visualize informações que ele não tem permissão. Todas as entidades do mapas estendem esta classe.

Para se aprofundar nas entidades vale a leitura da documentação [Working With Objects](https://www.doctrine-project.org/projects/doctrine-orm/en/2.9/reference/working-with-objects.html#working-with-objects) do Doctrine, lembrando que o Mapas faz uma abstração em cima do Doctrine.

## Trabalhando com entidades (CRUD e os repositórios)

### Operação de inserção
Para inserir uma nova entrada em uma tabela, ou em outras palavras criar um novo objeto de uma determinada entidade, deve-se instanciar um novo objeto da classe desejada, definir ao menos os atributos obrigatórios e chamar o método `save` do objeto. Você pode também, antes de salvar, verificar se há erros de validação no objeto.
```PHP
$agent = new \MapasCulturais\Entities\Agent;
$agent->name = 'Fulano';
$agent->type = 1; // agente do tipo individual
$agent->shortDescription = 'Descrição do fulano';

if (!($errors = $agent->getValidationErrors())) {
   $agent->save(true); // passar true para o método save faz o flush do objeto no banco de dados
}
```
### Operação de leitura (recuperando entidade do banco de dados)
Para recuperar um objeto do banco de dados você deve utilizar o repositório da entidade, que pode ser acessada pelo método `repo` da aplicação.

```PHP
$app = MapasCulturais\App::i();

// pega o agente de id 1
$agent = $app->repo('Agent')->find(1);

// pega um agente de nome 'Fulano'
$agent = $app->repo('Agent')->findOneBy(['name' => 'Fulano']);

// pega todos os agentes de nome 'Fulano'
$agents = $app->repo('Agent')->findBy(['name' => 'Fulano']);
```
### Operação de atualização 
Para modificar um objeto, após recuperá-lo do banco de dados vc deve modificar suas propriedades e utilizar o método `save`.

```PHP
$app = MapasCulturais\App::i();

// pega o agente de id 1
$agent = $app->repo('Agent')->find(1);
$agent->name = 'Ciclano';
$agent->save(true);
```
### Operação de deleção
Para deletar um objeto vc deve utilizar o método `delete` do mesmo

```PHP
$app = MapasCulturais\App::i();

// pega o agente de id 1
$agent = $app->repo('Agent')->find(1);
$agent->delete(true); 
```
## Permissões no nível do modelo e diagrama de permissões
O sistema de permissões do Mapas Culturais é implementado no nível do modelo. Esta abordagem auxilia na prevenção de bugs, uma vez que o controle do que um usuário pode ver, criar, modificar, ou deletar acontece automaticamente, disparando uma exceção [PermissionDenied](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Exceptions/PermissionDenied.php) quando uma operação não permitida for executada.

Considerando que usuário não está autenticado, o exemplo abaixo disparará a exceção no momento da execução do `save(true)`:
```PHP
$app = MapasCulturais\App::i();

// pega o agente de id 1
$agent = $app->repo('Agent')->find(1);

if ($app->user->is('guest')) {
   $agent->name = 'Ciclano';
   $agent->save(true); 
}
```

ou do delete:

```PHP
$agent = $app->repo('Agent')->find(1);
if ($app->user->is('guest')) {
   $agent->delete(true);
}
```

O mesmo acontece quando um usuário tenta modificar ou apagar um objeto que não lhe pertence e ao qual ele nào tem *controle*.


As permissõe são implementadas em funções com o prefixo `canUser` (por exemplo `canUserModify`) e podem ser verificadas através do método `canUser` da entidade.

```PHP
// se o usuário autenticado pode modificar o objeto $agent, imprime um botão editar
if ($agent->canUser('modify')) {
   echo "<button>editar</button>";
}
```

Os métodos canUser recebem o usuário ao qual a permissão está sendo testada e devem ser implementados como protegidos:

```PHP
class Agent {
   protected function canUserDoSomething($user) {
      if($user->is('admin')) {
         return true;
      } else {
         return false;
      }
   }
}

$agent->canUser('doSomething'); // retorna true se o usuário logado for admin, false de outra forma
```

Pode-se verificar a permissão antes de efetuar uma operação utilizando o método `checkPermission`, que dispara uma exceção de `PermissionDenied` quando o método canUser da permissão retornar false. Esta função é muito útil nos controladores, como veremos no próximo capítulo.

```PHP
$agent->checkPermission('doSomething'); // dispara a exceção se o usuário logado não for um admin
```

### Agente Relacionado com Controle (permissão @control)
@todo
### Diagrama de permissões.
![](https://raw.githubusercontent.com/mapasculturais/mapasculturais/develop/documentation/permiss%C3%B5es.png)


## Metadados, taxonomias e termos, arquivos
### Metadados
Como falado anteriormente, cada entidade principal (agentes, espaços, eventos, projetos, oportunidades e inscrições) conta com uma entidade secundária auxiliar para salvamento de metadados. Diferentemente das outras entidades auxiliares que veremos em seguida, para cada entidade principal temos uma tabela própria para a entidade secundária, por exemplo temos uma tabela `agent_meta` para salvar os metadados dos agentes. A estrutura dessas entidades é a seguinte:

- `id`: int
- `key`: string
- `value`: string
- `owner`: tipo da entidade principal, ou seja Agent, Space, Event, Project, Opportunity ou Registration (mapeado para a coluna `object_id`)

Os metadados das entidades precisam ser registrados antes de serem utilizados. No método `register` de plugins ou temas podemos registrar metadados da seguinte maneira:

```PHP
function register() {
   $this->registerAgentMetadata('numeroDeFilhos', [
      'label' => 'Metadado para salvar a informação de quantos filhos o agente tem',
      'type' => 'number',
      // campo privado, somente quem puder ver dados privados ($agent->canUser('viewPrivateData')) poderá ver esta informação
      'private' => true,
      'default' => 0,
      'validations' => [
            'required' => 'O número de filhos é obrigatório',
            // sintaxe do Respect/Validation
            'v::intVal()->positive()' => 'O número de filhos deve ser um número inteiro positivo'
      ],
      'serialize' => function ($val) { 
         return (string) (int) $val;
      },
      'unserialize' => function ($val) {
         return (int) $val;
      }
   ])
}
```

Os seguintes métodos estão disponíveis para utilização em Plugins, Módulos e Temas:

- `registerAgentMetadata`
- `registerEventMetadata`
- `registerOpportunityMetadata`
- `registerProjectMetadata`
- `registerRegistrationMetadata`
- `registerSealMetadata`
- `registerSpaceMetadata`
- `registerUserMetadata`

Opós registrar o metadado, vc pode utilizá-lo como se fosse um atributo do objeto, usando a chave registrada diretamente:

```PHP
$agent->numeroDeFilhos = 4;
$agent->save();

echo $agent->numeroDeFilhos;
```

É importante utilizar os metadados dessa maneira pois é nesta implementação que é feita a verificação das permissões para visualização dos metadados privados, ou seja, NÃO é uma boa prática acessar os metadados através do getter `getMetadata`.

### Taxonomias e Termos
A implementação das taxonomias é feita em torno das entidades [Term](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/Term.php) e [TermRelation](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/TermRelation.php) e do trait [EntityTaxonomies](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityTaxonomies.php).

Uma vez registrada uma taxonomia, vc pode acessar e definir os termos que uma entidade principal utiliza desta taxonomia da seguinte maneira, utilizando como exemplo a taxonomia `tag`:

```PHP
$tags = $agent->terms['tag'];
$tags[] = 'mapas'; 
$agent->terms['tag'] = $tags;

$agent->save();
```
A operação do exemplo acima adicionará uma entrada na tabela `term` para o termo *mapas* da taxonomia `tag` (somente se ainda não houver o termo) e outra entrada na tabela `term_relation` relacionando entre o termo criado ao agente

### Arquivos
A funcionalidade de anexar arquivos às entidades é implementada pela entidade secundária [File](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Entities/File.php) e pelos traits [EntityFiles](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityFiles.php), que implementa a parte do modelo, e [ControllerUploads](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerUploads.php) que automatiza os uploads dos arquivos.

Cada entidade que utiliza o trait EntityFiles tem uma entidade auxiliar, por exemplo a entidade `Agent` tem a entidade auxiliar `AgentFile` que tem a propriedade `owner` do tipo `Agent`. Além disso a entidade principal recebe do trait alguns métodos gets que auxiliam a obtenção dos arquivos anexos. O principal deles é o `getFiles`, acessível pelo magic getter por `->files`.

```PHP
>>> $agent->files
   [
      "avatar" => MapasCulturais\Entities\AgentFile {#9645
         +__isInitialized__: true,
         …2
      },
      "downloads" => [
         MapasCulturais\Entities\AgentFile {#9654},
         MapasCulturais\Entities\AgentFile {#9656},
      ]
   ]

```
## Traits de entidades
Os seguintes traits estão disponíveis e são utilizados nas diversas entidades:
- [EntityAgentRelation](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityAgentRelation.php) - Implementa a funcionalidade relacionar agentes à entidade. É utilizado por todas as entidades onde é preciso definir administradores para conceder permissão de controle sobre a entidade.
- [EntityArchive](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityArchive.php) - Implementa a funcionalidade de arquivar e desarquivar uma entidade (`Entity::STATUS_ARCHIVE = -2`). É utilizado nas entidades principais.
- [EntityAvatar](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityAvatar.php) - Implementa um getter para o grupo de arquivos `avatar`. É utilizado pelas entidades que têm a funcionalidade de avatar.
- [EntityDraft](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityDraft.php) - Implementa a funcionalidade de entidades em rascunho. É utilizado pelas entidades principais.
- [EntityFiles](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityFiles.php) - Implementa a funcionalidade de arquivos anexos às entidades.
- [EntityGeoLocation](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityGeoLocation.php) - Iplementa a funcionalidade de geolocalização. É utilizado nas entidades `Agent` e `Space`.
- [EntityMetaLists](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityMetaLists.php) - Implementa a funcionalidade de listas (links e vídeos).
- [EntityMetadata](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityMetadata.php) - Implementa os metadados para os agentes. É utilizado pelas entidades que possuem a entidade segundária auxiliar para salvamento de metadados.
- [EntityNested](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityNested.php) - Implementa a funcionalidade de entidades hierárquicas. É utilizado pelas entidades com a propriedade `parent`, ou seja, `Agent`, `Space`, `Project` e `Opportunity`).
- [EntityOpportunities](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityOpportunities.php) - Implementa um getter para retornar as oportunidades vinculadas à entidade. Utilizado nas entidades `Agent`, `Space`, `Project` e `Event`. 
- [EntityOriginSubsite](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityOriginSubsite.php) - Implementa nas entidades métodos relacionados ao SaaS. É utilizado nas entidades que têm a propriedade `subsite`, mapeamento para a coluna `subsite_id`.
- [EntityOwnerAgent](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityOwnerAgent.php) - Implementa a funcionalidade de agente proprietário da entidade. É utilizado pelas entidades que têm um agente `owner` (Assinado por, no rodapé da página).
- [EntityPermissionCache](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityPermissionCache.php) - Implementa a funcionalidade de cache de permissão para a entidade. Como esse cache só é utilizado pela API de busca do Mapas Culturais, este trait é utilizado pelas entidades que disponibilizam a API ou que são utilizadas nas queries da api: `Agent`, `EvaluationMethodConfiguration`, `Event`, `Notification`, `Opportunity`, `Project`, `Registration`, `Request`, `Seal` e `Space`.
- [EntityRevision](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityRevision.php) - Implementa a funcionalidade de revisões para as entidades. É utilizada nas entidades `Agent`, `Space`, `Registration` e `RegistrationEvaluation`.
- [EntitySealRelation](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntitySealRelation.php) - Implementa a funcionalidade da aplicação de selos às entidades. Utilizado em `Agent`, `Event`, `Opportunity`, `Project` e `Space`.
- [EntitySoftDelete](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntitySoftDelete.php) - Implementa o soft delete (lixeira) para as entidades. Utilizado em `Agent`, `Event`, `Opportunity`, `Project`, `Seal`, `Space`, `Subsite` e `UserApp`.
- [EntityTaxonomies](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityTaxonomies.php) - Implementa a funcionalidade de aplicar termos de taxonomias (tags, linguagem, área de atuação) nas entidades. Utilizado nas entidades `Agent`, `Event`, `Opportunity`, `Project` e `Space`.
- [EntityTypes](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/EntityTypes.php) - Implementa o campo `type` nas entidades. Utilizado em `Agent`, `EvaluationMethodConfiguration`, `Event`, `Opportunity`, `Project` e `Space`. 

# Controladores
[assista ao vídeo](https://www.youtube.com/watch?v=1w4GleTB6_c)

Os controladores são instâncias de classes que estendem a classe abstrata [MapasCulturais\Controler](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Controller.php) e precisam ser registrados na aplicação.

```PHP
class Teste extends \MapasCulturais\Controller {
   function GET_index() {
      echo 'teste';
   }
}
```
## Registrando um controlador
Para registrar um controlador deve-se utilizar o método `App::registerController`, dando um id e a classe do controlador. Este registro deve ser feito no método `register` dos temas, plugins ou módulos.

Abaixo exemplo de registro do controller de classe `Teste` com o id `teste`:
```PHP
   function register() {
      $app = App::i();

      $app->registerController('teste', Controllers\Teste::class);
   }
```

Tendo registrado o controller, é possível acessar a rota padrão (GET_index) pelo id registrado: `http://localhost/teste/`

## Criando uma rota (GET, POST, PUT, PATCH, DELETE, ALL)
Para criar uma rota basta criar um método utilizando o tipo de requisição (`GET_`, `POST_`, `PUT_`, `PATCH_`, `DELETE_`) como prefixo. Para aceitar qualquer tipo de requisição deve-se utilizar o prefixo `ALL_`.

```PHP
class Teste extends \MapasCulturais\Controller {
   // POST http://localhost/teste/
   function POST_index() { }

   // GET http://localhost/teste/meuTeste/
   function GET_meuTeste() { }

   // PUT http://localhost/teste/meuTeste/
   function PUT_meuTest() { }

   // GET|POST|PUT|PATCH|DELETE http://localhost/teste/outroTeste/
   function ALL_outroTeste() { }

```
## Retornando JSON, erro ou renderizando visão
### Retornando JSON
A classe abstrata [MapasCulturais\Controler](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Controller.php) contém o seguinte método utilizado para retornar JSONs, e este pode ser utilizado em qualquer dos controllers.

```PHP
    public function json($data, $status = 200){
        $app = App::i();
        $app->contentType('application/json');
        $app->halt($status, json_encode($data));
    }
```
então para retornar um json basta invocar este método passando como primeiro parâmetro os dados a serem codificados como json e no segundo parâmetro opcional o código http de retorno da requisição.

```PHP

   /* GET http://localhost/teste/objeto/ 
    * retorna status 200
    * {
         "id": 13,
         "name": "Nome"
      }
    */
    function GET_objeto() {
      $objeto = (object) [
         'id' => 13,
         'name' => 'Nome'
      ];
      $this->json($objeto);
    }
```

### Retornando erro
- **404** - Para retornar um erro 404 deve-se utilizar o métdodo `App::pass`.

```PHP
   function GET_objetoInexistente() {
      $app = App::i();
      $app->pass();
   }
```
- **json de erro** - Para retornar um erro em formato json, utiliza-se o método `errorJson` do controller, informando os dados a serem codificados e o código http de retorno da requisição, como no exemplo a seguir:

```PHP

   /* GET http://localhost/teste/erroDeValidacao/ 
    * retorna status 400
    * {
        "error": true,
        "data": {
          "name": ["o campo "nome" é obrigatório"],
          "shortDescription":["o campo "descrição curta" é obrigatório"]
        }
      }
    */
   function GET_erroDeValidacao () {
      $errors = [
         'name' => ['o campo "nome" é obrigatório'],
         'shortDescription' => ['o campo "descrição curta" é obrigatório']
      ];

      $this->errorJson($errors, 400);
   }
```

- **erro customizado** - Para retornar um erro customizado utiliza-se o método `halt` da aplicação:
```PHP
   function GET_permissaoNegada() {
      $app = App::i();
      $app->halt(403, "Permissão Negada!");
   }
```
  
### Renderizando uma visão
As visões são arquivos de template que ficam dentro da pasta `views/{$controller_slug}` do tema, módulo ou plugin, onde $controller_slug, por padrão é o id do controller. 

Para renderizar uma visão utiliza-se o método `render` do controlador, que deve receber como primeiro parâmetro obrigatório o nome do arquivo de template e como segundo parâmetro opcional um array com as variáveis a serem enviadas à visão, como no exemplo a seguir:

```PHP
function GET_lista () {
   $items = [
      'Primeiro item da lista',
      'Segundo item da lista',
      'Terceiro item da lista'
   ];
   $this->render('lista',['items' = $items]);
}
```
arquivo de visão `views/lista.php`
```PHP
<?php foreach($items as $item): ?>
   <?= $item ?>
<?php endforeach; ?>
```
## EntityController

### Endpoints
O [EntityController](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/EntityController.php) é uma classe abstrata que implementa uma série de métodos e endpoints para manipular as entidades:
- `POST_index` - endpoint para criação de entidades
- `PUT_single` - endpoint para *substituição* da entidade (na prática acontece um update na entidade)
- `PATCH_single` - endpoint para atualização da entidade
- `DELETE_single` - deleta a entidade
- `POST_validateProperties` - valida os campos enviados, sem considerar os campos não enviados
- `POST_validateEntity` - valida a entidade completa, considerando inclusive os campos não enviados
- `GET_propertiesMetadata` - retorna json com os metadados (descrição) dos campos da entidade
- `GET_single` - renderiza a *single* (página de visualização) da entidade
- `GET_edit` - renderiza a página de edição das entidades

### Requested Entity
Se a url contiver após o nome da rota um parâmetro id, como nos exemplos abaixo, é possível pedir para o controlador a entidade requisitada:

- http://localhost/agent/dumpEntity/33
- http://localhost/agent/dumpEntity/id:33
```PHP
class Agent extends EntityController {
   function GET_dumpEntity() {
      $entity = $this->requestedEntity; // ou $this->getRequestedEntity()

      if (!$entity) { // se não encontrou a entidade, 404
         App::i()->pass();
      }

      echo $entity->id; // imprime o id 33
   }
}
```
## Requerendo autenticação e checagem de permissão
A grande maioria das rotas da aplicação requerem que o usuário esteja autenticado e em muitas há uma checagem de permissão do usuário. As exceções costumam ser as páginas onde há somente a leitura de informações públicas.

### Requerendo autenticação.
Para requerer autenticação basta chamar o método `requireAuthentication` do controlador, normalmente na primeira linha do método, como no exemplo a seguir:

```PHP
   function GET_dumpEntity() {
      $this->requireAuthentication();
   }
```
Este método fará um redirect do usuário não autenticado para a página de login, retornando após a autenticação para a rota original. Caso o usuário já esteja autenticado o método não fará ação alguma.

### Checando a permissão em uma entidade
É comum que mesmo o usuário estando autenticado, ete não tenha permissão para realizar uma operação em uma entidade, por exemplo um usuário não pode deletar um agente de outro usuário. Como o sistema de permissões é implementado no nível do modelo, basta chamar o método `checkPermission` da entidade, informando a permissão a ser verificada. 

Abaixo a implementação completa do endpoint `dumpEntity` com requerimento de autenticação e com checagem de permissão:

```PHP
class Agent extends EntityController {
   function GET_dumpEntity() {
      $this->requireAutentication();

      $entity = $this->requestedEntity; // ou $this->getRequestedEntity()

      if (!$entity) { // se não encontrou a entidade, 404
         App::i()->pass();
      }

      $entity->checkPermission('viewPrivateData');

      echo $entity->id; // imprime o id 33
   }
}
```

Neste exemplo, se o usuário não tiver permissão para ver os dados privado da entidade (método `canUserViewPrivateData` definido no trait EntityMetadata) será retornado um erro 403 para o usuário.
## Traits de controladores
- [ControllerAPI](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerAPI.php) - implementa os endpoints da API de busca do MapasCulturais (endpoints `/api/{entity}/find`, `/api/{entity}/findOne` e `/api/{entity}/describe`).
- [ControllerAPINested](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerAPINested.php) - Implementa o endpoint `/api/{entity}/getChildrenIds`. Utilizado pelos controladores de entidades que utilizam o trait `EntityNested`.
- [ControllerAgentRelation](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerAgentRelation.php) - Implementa os endpoints para manipulação dos agentes relacionados. Utilizado pelos controladores de entidades que utilizam o trait `EntityAgentRelation`.
- [ControllerArchive](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerArchive.php) - Implementa os endpoints para arquivar e desarquivar entidades. Utilizado pelos controladores de entidades que utilizam o trait `EntityArchive`.
- [ControllerChangeOwner](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerChangeOwner.php) - Implementa os endpoints para mudança de propriedade (ownerAgent) das entidades. Utilizado pelos controladores de entidades que utilizam o trait `EntityOwnerAgent`.
- [ControllerDraft](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerDraft.php) - Implementa os endpoints para a funcionalidade entidades em rascunho. Utilizado pelos controladores de entidades que utilizam o trait `EntityDraft`.
- [ControllerMetaLists](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerMetaLists.php) - Implementa os endpoints para manipulação dos MetaLists. Utilizado pelos controladores de entidades que utilizam o trait `EntityMetalist`.
- [ControllerOpportunities](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerOpportunities.php) - Implementa o endpoint para criação de oportunidade. Utilizado pelos controladores de entidades que utilizam o trait `EntityOpportunities`.
- [ControllerSealRelation](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerSealRelation.php) - Implementa os endpoints para manipulação dos selos relacionados às entidades. Utilizado pelos controladores de entidades que utilizam o trait `EntitySeals`.
- [ControllerSoftDelete](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerSoftDelete.php) - Implementa os endpoints para a funcionalidade de lixeira das entidades. Utilizado pelos controladores de entidades que utilizam o trait `EntitySoftDelete`.
- [ControllerTypes](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerTypes.php) - Implementa os endpoints `/api/{entity}/getTypes` e `/api/{entity}/getTypeGroups`. Utilizado pelos controladores de entidades que utilizam o trait `EntityTypes`.
- [ControllerUploads](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Traits/ControllerUploads.php) - Implementa o upload de arquivos. Utilizado pelos controladores de entidades que utilizam o trait `EntityFiles`.
### ControllerUploads
Para utilizar o trait `ControllerUploads` é necessário registrar os grupos de arquivos utilizando o método `App::registerFileGroup`. O Mapas Culturais registra, por padrão, quatro grupos para as entidades principais: `downloads`, `header`, `avatar` e `gallery`.

```PHP
$this->registerFileGroup('agent', new Definitions\FileGroup(
      'foto-do-documento', // nome do grupo
      ['^image/(jpeg|png)$'], // validação do mime type
      'O arquivo enviado não é uma imagem válida.', // mensagem de erro quando a validação não passa
      true // se é um grupo de um único arquivo
   )
);
```

Tendo registrado o grupo, pode-se fazer upload do arquivo utilizando um campo file com o nome registrado:
```HTML
<input type="file" name="foto-do-documento" >
```
# Backend dos temas 
[assista ao vídeo](https://www.youtube.com/watch?v=awh2ThRgv20)

O objetivo deste capítulo é fazer um overview da estrutura dos temas do Mapas Culturais no nível do PHP.
## Layouts, Visões e Template parts
Quando o controlador chama a renderização de uma visão, o HTML resultante é enviado para o arquivo de layout.
### Layouts
Os layouts são arquivos de template PHP e implementam a *moldura* das páginas. São os arquivos `.php` que ficam diretamente na pasta `layouts`. Normalmente implementam (ou incluem) pelo menos um *header* e um *footer* e recebem numa variável `$TEMPLATE_CONTENT` o html da visão já renderizado.

- `layouts/default.php` - é o layout padrão utilizado pelo tema quando não é informado outro no controller ou template. A implementação do *BaseV1* é a seguinte:
```PHP
<?php
$this->part('header', $render_data);
echo $TEMPLATE_CONTENT;
$this->part('footer', $render_data);
```

- `layouts/panel.php` - é o layout utilizado pelas páginas do painel. A implementação do *BaseV1* é a seguinte:
```PHP
<?php
$this->part('header', $render_data);
$this->part('panel-nav', $render_data);
echo $TEMPLATE_CONTENT;
$this->part('panel-settings-nav', $render_data);

$this->part('footer', $render_data);
```

### Visões
As visões são arquivos de template PHP relacionados aos controladores e ficam na pasta `views/{controller_slug}`. Cada controlador tem seu conjunto de arquivos de visão. São renderizados pelo controlador quando invocado o método `Controller::render` e podem receber variáveis vindas do controlador.

O exemplo abaixo renderiza o arquivo `views/controlador/visao.php`, que recebe uma variável `$variavel` com valor `"valor"`:
```PHP
class Controlador extends \MapasCulturais\Controler {
   function GET_acao() {
      $this->render('exemplo', ['variavel' => 'valor']);
   }
}
```

### Template parts
Os template parts, como o nome diz, são partes de template que podem ser incluídas pelos arquivos de *layout*, de *visão* ou mesmo por outros *template parts*. Ficam na pasta `layouts/parts` e são compartilhados por todas as visões e controladores. São renderizados pela visão quando invocado o método `Theme::part` e podem receber variáveis.

No exemplo abaixo uma visão inclui o template `layouts/parts/parte.php`, que recebe a variável `$titulo`.
```PHP
$this->part('parte', ['titulo' => 'Título']);
```

## Funções de template
Há algumas funções auxiliares para a utilização nos arquivos de layout, visão e template parts.
- [printDocumentMeta](#printDocumentMeta)
- [getTitle](#getTitle)
- [bodyProperties](#bodyProperties)
- [head](#head)
- [bodyBegin](#bodyBegin)
- [bodyEnd](#bodyEnd)
- [isEditable](#isEditable)
- [printScripts](#printScripts)
- [printStyles](#printStyles)
### `printDocumentMeta`
imprime as tags `<meta >` configuradas na propriedade `$documentMeta` do tema, como no exemplo a seguir:
```PHP
   // $this é a instância do tema ativo
   $this->documentMeta[] = [
      'name' => 'viewport', 
      'content' => 'width=device-width, initial-scale=1, maximum-scale=1.0'
   ];
   $this->documentMeta[] = [
      "property" => 'og:title', 
      'content' => 'Mapa da Cultura'
   ];
   $this->documentMeta[] = [
      "property" => 'og:description', 
      'content' => 'Plataforma livre, gratuita e colaborativa de mapeamento'
   ];

   $this->printDocumentMeta();
```
a trecho acima resultará no HTML abaixo:
```HTML
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1.0">
<meta property="og:title" content="Mapa da Cultura">
<meta property="og:description" content="Plataforma livre, gratuita e colaborativa de mapeamento">
```
### `getTitle`
Gera um título para a rota atual, de acordo com a seguinte regra:

1. Se for uma rota de entidade (single ou edição de agentes, espaços, projeto etc), o título retornado será **"{$entity->name} - {siteName}"**, por exemplo **"Fulano de Tal - Mapa da Cultura"**;
2. Se a rota for a home do mapas (controller `site`, action `index`), o título retornado será **"{siteName}"**, por exemplo **"Mapa da Cultura"**;
3. Se a rota dor a home do painel, o título retornado será **"Painel"**;
4. Nome configurado na aplicação em [$app->config['routes']['readbleNames']](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/conf/conf-base.d/routes.php)
### `bodyProperties`
Imprime as propriedades da tag `<body >`, baseado no que foi configurado nas propriedades `$bodyProperties` e `$bodyClasses`, como no exemplo a seguir:

```PHP
   // $this é a instância do tema ativo
   $this->bodyProperties['ng-app'] = "entity.app";
   $this->bodyProperties['ng-controller'] = "EntityController";

   $this->bodyClasses[] = 'agent';
   $this->bodyClasses[] = 'single';
   ?>
   <body <?php $this->bodyProperties() ?> >
```
a trecho acima resultará no HTML abaixo:
```HTML
<body ng-app="entity.app" ng-controller="EntityController" class="agent single">
```
### `head`
Aplica o hook `mapasculturais.head` e invoca o método [printDocumentMeta](#printdocumentmeta). Deve ser utilizado no final da tag `<head>`.
```PHP
   <?php $this->head() ?>
</head>
```
### `bodyBegin`
esta função deve ser invocada logo após a abertura da tag `<body>` e a única coisa que faz é aplicar o hook `mapasculturais.body:before`.
```PHP
<body <?php $this->bodyProperties() ?> >
    <?php $this->bodyBegin() ?>
```

### `bodyEnd`
esta função deve ser invocada antes do fechamento da tag `<body>` e a única coisa que faz é aplicar o hook `mapasculturais.body:after`.
```PHP
    <?php $this->bodyAfter() ?>
</body>
```

### `isEditable`
Indica se a aplicação está numa página onde os campos devem ser editáveis (create ou edit).

```PHP
<?php if ($this->isEditable()): ?>
   <button>save</button>
<?php endif; >
```

### `printScripts`
Imprime a(s) tag(s) `<script >` dos scripts enfileirados do grupo informado.
```PHP
$this->enqueueScript('meu-grupo', 'meu-script', 'js/meu-script.js');

$this->printScritps('meu-grupo');
``` 
o trecho acima resultará no HTML abaixo:
```HTML
<script type="text/javascript" src="http://localhost/assets/js/meu-script-1629894851.js"></script>
```
### `printStyles`
Imprime a(s) tag(s) `<link rel="stylesheet" >` dos scripts enfileirados do grupo informado.
```PHP
$this->enqueueStyle('meu-grupo', 'meu-estilo', "css/meu-estilo.css");

$this->printStyles('meu-grupo');
``` 
o trecho acima resultará no HTML abaixo:
```HTML
<link href="http://localhost/assets/css/meu-estilo-1629894851.css" media="all" rel="stylesheet" type="text/css">
```
### Modais de criação de entidade (BaseV1)
As modais de criação de entidade implementadas na versão v5.0.0 do Mapas Culturais são renderizados utilizando a função `BaseV1\Theme::renderModalFor`, que renderiza o botão que abre a modal.

```PHP
<div class="btn btn-default add"> 
   <?php $this->renderModalFor('agent', false, 'Novo agente'); ?> 
</div>
```
## Resolução de nome de arquivo
Os arquivos de layout, visão, template parts e assets podem estar nas pastas do tema pai (BaseV1), do tema filho implementado, de um módulo ou de um plugin. Os temas, plugins e módulos incluem/registram seu caminho no tema ativo chamadno a função `addPath` que cria um pilha de caminhos, dessa maneira quando um tema precisa utilizar um arquivo ele chama a função `resolveFilename` que passa pela pilha de caminhos procurando o arquivo. É importante observar que é uma pilha e não uma fila, ou seja o último caminho que foi incluido será o primeiro a ser pesquisado.

- `addPath` - adiciona um caminho à pilha de caminhos de resolução de nome de arquivos.
- `resolveFilename` - busca o arquivo na pilha de caminhos

Por exemlo, vamos supor que o tema precise incluir o arquivo `layouts/parts/teste.php`. Este será procurado primeiro nos plugins ativos, depois nos módulos, depois no tema filho e por último no tema pai. 

## Assets
### Enfileiramento de scripts e estilos
Para incluir os estilos e scripts necessários para a visão deve-se utilizar os métodos `Theme::enqueueScript` e `Theme::enqueueStyle`. Deve-se informar as dependências do script/estilo, assim o asset manager saberá ordenar os mesmos. Também deve-se informar o grupo ao qual pertence o script/estilo, sendo que o BaseV1 utliza o grupo `app` para os scripts e estilos desenvolvidos para a aplicação, e o grupo `vendor` para as blibliotecas incluídas. 

### AssetManager
O [AssetManager](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/AssetManager.php) gerencia a publicação de assets dos temas, plugins ou módulos, se encarregando de minificar os JS e CSS quando assim configurado ou quando configurado para modo de desenvolvimento ele faz uma cópia do arquivo para a pasta `/assets`, sem processá-lo. Quando configurado para fazer merge dos scripts/estilos, será criado um arquivo para cada grupo de enfileiramento, contendo o código de todos os estilos/scripts enfileirados.

### funções includeAssets (BaseV1)
As funções ***includeAssets*** são funções que enfileram e/ou publicam conjuntos de assets de determinadas funcionalidades ou contextos. Costumam ser chamadas via hook ou pelos arquivos de visão e partes de template.
- `includeVendorAssets` - inclui os assets das bibliotecas utilizadas pelo frontend;
- `includeCommonAssets` - inclui os assets utilizados por todas as páginas;
- `includeIbgeJS` - enfilera javascript utilizado nos selects de estados/cidades brasileiras;
- `includeChatAssets` - inclui os assets dos chat threads;
- `includeEditableEntityAssets` - inclui os assets das páginas de edição das entidades;
- `includeSearchAssets` - inclui os assets da página de busca;
- `includeMapAssets` - inclui os assets necessários para;
- `includeAngularEntityAssets` - inclui os assets necessários para os coponentes/módulos angular
## jsObject 
A propriedade `$jsObject`, do tipo [ArrayObject](https://www.php.net/manual/pt_BR/class.arrayobject.php) é a maneira que o tema do Mapas Culturais oferece para o desenvolvedor enviar dados do PHP para o Javascript. O que quer que seja colocado dentro deste objeto será codificado como JSON dentro do objeto MapasCulturais no Javascript.

o código abaixo, executado em método do tema ou arquivos de visão, template ou layout:
```PHP
$this->jsObject['meuArray'] = [1,2,3,4];
$this->jsObject['meuObjeto'] = [
   'id' => 13,
   'name' => 'Fulano de Tal'
];
```
no Javascript chegará:
```Javascript
MapasCulturais.meuArray = [1,2,3,4];
MapasCulturais.meuObjeto = {"id": 13, "name": "Fulano de Tal"};
```

### funções addToJs (BaseV1)
As funções ***addToJs*** adicionam ao `jsObject` dados que os scripts precisam para funcionar.
- `addEntityToJs` - cria a chave `entity` com a seguinte estrutura para a entidade passada como parâmetro:
   ```Javascript
   {
      "id: 11, //id da entidade
      "ownerId": 11, // id do owner da entidade
      "ownerUserId": 5, // id do usuário proprietário pela entidade
      "definition": {}, // definição da entidade
      "userHasControl": true, // se o usuário autenticado tem controle sobre a entidade
      "canUserChangeOwner": false, // se o usuário autenticado pode mudar o proprietário da entidade
      "canUserCreateRelatedAgentsWithControl": true, // se o usuário autenticado pode definir administradores da entidade
      "status": 0, // status da entidade
      "object": {} // json_serialize da entidade
   }
   ```
- `addEntityTypesToJs` - cria a chave `entityTypes` com a lista de tipos da entidade passada comom parâmetro;
- `addOccurrenceFrequenciesToJs` - cria a chave `frequencies` com as opções de frequência para as ocorrências de evento;
- `addTaxonoyTermsToJs` - adiciona uma lista com os termos da taxonomia informada dentro da chave `taxonomyTerms`;
- `addRelatedAgentsToJs` - adiciona a lista de agentes relacionados à chave `agentRelations` dentro da chave `entity`;
- `addRelatedAdminAgentsToJs` - adiciona a lista dos agentes relacionados com controle sobre a entidade à chave `agentAdminRelations` dentro da chave `entity`;
- `addSubsiteAdminsToJs` - adiciona os administradores e super administradores às chaves `admins` e `superAdmins` dentro da chave `entity`.
  
## Localização
Para localizar os textos dos templates utiliza-se as funções da classe [MapasCulturais\i](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/i.php):
```PHP
<?php use MapasCulturais\i; >
<p><?php i::_e("Um texto que pode ser traduzido")?></p>
<p><?php echo i::__("Outro texto que pode ser traduzido")?></p>
```
 Já para localizar strings utilizadas por componentes javascript lutiliza-se o método `localizeScript`, da maneira demonstrada abaixo:
 ```PHP
//$this é instância do tema ativo
$this->localizeScript('minhaFuncionalidade', [
                'correctErrors' => i::__('Corrija os erros indicados abaixo.'),
                'unexpectedError' => \MapasCulturais\i::__('Erro inesperado.'),
                'Erro'=> \MapasCulturais\i::__('Erro')
]);
 ```
O trecho acima criará a seguinte estrutura no javascript e dessa maneira os scripts javascript podem utilizar os textos traduzidos:
```Javascript
MapasCulturais.gettext.minhaFuncionalidade = {
   "correctErrors": "Corrija os erros indicados abaixo.",
   "unexpectedError": "Erro inesperado.",
   'Erro': "Erro"
}
```
## Herança - estendendo um tema
@todo
# Frontend dos temas 
[assista ao vídeo](https://www.youtube.com/watch?v=MJ8s0s_jOzE)

## Sass
O Mapas Culturais utiliza o [Sass](https://sass-lang.com/) (versão 3.4 em Ruby) como linguagem para escrita dos estilos.

### Compilando o Saas
Há dois scripts que auxiliam no desenvolvimento, um para compilar o css e outro para observar os arquivos por modificações e compilar o css sempre que algum arquivo seja alterado. Ambos os scripts ficam na pasta [scripts](https://github.com/mapasculturais/mapasculturais/tree/develop/scripts) do repositório. (Dentro do container docker esta pasta encontra-se em `/var/www/scripts`) 
- [scripts/compile-sass.sh](https://github.com/mapasculturais/mapasculturais/blob/develop/scripts/compile-sass.sh)
- [scripts/watch-active-theme-sass.sh](https://github.com/mapasculturais/mapasculturais/blob/develop/scripts/watch-active-theme-sass.sh)

Quando para o desenvolvimento estiver sendo utilizado o `dev-scripts/start-dev.sh`, pode-se utilizar os scripts abaixo para chamar os scripts mencionados acima:
- [dev-scripts/compile-sass.sh](https://github.com/mapasculturais/mapasculturais/blob/develop/dev-scripts/compile-sass.sh) - executa o `scripts/compile-sass.sh` dentro do container.
- [dev-scripts/watch-sass.sh](https://github.com/mapasculturais/mapasculturais/blob/develop/dev-scripts/watch-sass.sh) - executa o `scripts/watch-active-theme-sass.sh` dentro do container.

### Pastas e arquivos (BaseV1)
Os arquivos do Sass ficam na pasta [assets/css/sass](https://github.com/mapasculturais/mapasculturais/tree/develop/src/protected/application/themes/BaseV1/assets/css/sass) do tema ***BaseV1*** e dentro desta pasta há a seguinte estrutura:
- [application](https://github.com/mapasculturais/mapasculturais/tree/develop/src/protected/application/themes/BaseV1/assets/css/sass/application) - Estilos para componentes que são utilizados somente em componentes específicos da aplicação;
- [components](https://github.com/mapasculturais/mapasculturais/tree/develop/src/protected/application/themes/BaseV1/assets/css/sass/components) - Estilos para componentes que podem ser reutilizados em toda a aplicação;
- [modules](https://github.com/mapasculturais/mapasculturais/tree/develop/src/protected/application/themes/BaseV1/assets/css/sass/modules) - Estilos básicos aplicados nos seletores dos elementos html e classes auxiliares;
- [vendor](https://github.com/mapasculturais/mapasculturais/tree/develop/src/protected/application/themes/BaseV1/assets/css/sass/vendor) - Estilos que sobrescrevem os estilos dos componentes de terceiros;
- [globals](https://github.com/mapasculturais/mapasculturais/tree/develop/src/protected/application/themes/BaseV1/assets/css/sass/globals) - Códigos Sass que são utilizados por todos os arquivos sass, como funções e variáveis;
- [main.scss](https://github.com/mapasculturais/mapasculturais/tree/develop/src/protected/application/themes/BaseV1/assets/css/sass/main.scss) - este é o arquivo principal que é compilado e o papel dele é só incluir os arquivos das pastas acima na ordem correta.

### Customizando os estilos no tema filho
Os arquivos Sass dos temas filhos do BaseV1 devem ficar na pasta `assets/css/sass` e comumente são utilizados apenas 3 arquivos `.scss` para a customização, como no exemplo do tema [Sobral](https://github.com/mapasculturais/mapasculturais/tree/develop/src/protected/application/themes/Sobral/assets/css/sass):
- [_variables.scss](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/themes/Sobral/assets/css/sass/_variables.scss) - utilizado para sobrescrever os valores das variáveis do tema BaseV1 e deve ser incluido antes da inclusão do scss do BaseV1;
- [_overrides.scss](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/themes/Sobral/assets/css/sass/_overrides.scss) - utilizado para sobrescrever os estilos definidos pelo BaseV1, ou dos vendor, e deve ser incluido depois da inclusão do scss do BaseV1;
- [main.scss](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/themes/Sobral/assets/css/sass/main.scss) - arquivo principa que é compilado e tem como papel incluir os 2 arquivos acima além do scss do tema BaseV1, como no exemplo abaixo:
   ```CSS
   @import "variables";
   /* caminho até o main.scss do BaseV1 */
   @import "../../../../BaseV1/assets/css/sass/main";
   @import "overrides";
   ```

## Javascript
### `MapasCulturais.auth.require`
Requer autenticação antes de executar uma função enviada por parâmetro, abrindo tela de login se o usuário nào estiver autenticado:
  ```Javascript
  MapasCulturais.auth.require(function () {
     alert('alerta somente para usuários logados');
  });
  ```

### `MapasCulturais.createUrl`
Cria a url para uma rota dado `controller_id`, `action_name` e parâmetros para url, como nos exemplos abaixo;
```Javascript
MapasCulturais.createUrl('panel', 'index') // http://localhost/painel/
MapasCulturais.createUrl('agent', 'single', [1]) // http://localhost/agente/1
MapasCulturais.createUrl('agent', 'edita', [1]) // http://localhost/agentes/edita/1
MapasCulturais.createUrl('site', 'teste', {'chave': 'valor', 'outra-chave': 'outro-valor'}) // http://localhost/site/teste/chave:valor/outra-chave:outro-valor/
```

### `MapasCulturais.Messages`
Exibe mensagens para o usuário (somente nas páginas das entidades).
```Javascript
MapasCulturais.Messages.alert('Mensagem de alerta');
MapasCulturais.Messages.error('Mensagem de erro');
MapasCulturais.Messages.success('Mensagem de sucesso');
MapasCulturais.Messages.help('Mensagem de ajuda');
```

### `MapasCulturais.Modal`
Componente JS que implementa e inicializa as modais.
```HTML
@todo: exemplo de html de uma modal
```

### `MapasCulturais.EditBox` 
Componente JS que implementa e inicializa as caixinhas de edição.
```HTML
@todo: exemplo de html de uma editbox
```

### `MapasCulturais.Remove` 
Componente JS que implementa link para deleção de item (file, metalist, eventOccurrence); Após deleção, remove o item da lista.
```PHP
<?php foreach($files as $file): ?>
   <li id="file-<?=$file->id ?>">
      <a href="<?=$file->url;?>"> <?=$file->name;?> </a>
      <a class="js-remove-item delete"
         data-href="<?php echo $download->deleteUrl?>" 
         data-target="#file-<?=$file->id ?>" 
         data-configm-message="Remover este arquivo?"> deletar </a>
   </li>
<?php endforeach; ?>
```
### `MapasCulturais.AjaxUploader`
Implementa modal para upload de arquivos via ajax.

### `MapasCulturais.Video`
Implementa componente de vídeos das páginas das entidades.

### `MapasCulturais.Search` 
Implementa campo de busca de entidade, utilizado por exemplo na seleção do owner agent, do projeto dos eventos, do projeto e espaço pai, etc.

### `MapasCulturais.cookies` 
Implementa um getter e um setter para manipular cookies pelo js.

### `MapasCulturais.Editables`
Componente JS que inicializa os xeditables e implementa o salvamento das págians de ediçào das entidades.

### `MapasCulturais.MetalistManager` 
Componente JS que implementa e inicializa os componentes de metalist (download e vídeos) das páginas de editção das entidades.
## X-editable
O [X-editable](https://vitalets.github.io/x-editable/) é uma biblioteca para `edit in-place` ou seja, para criar elementos httml editáveis. É o biblioteca utilizada nas páginas de edição das entidades e no Mapas Culturais é implementada uma abstração em cima da biblioteca para facilitar sua utilização.

### Campo de texto simples `<input>`
```HTML
<span class="js-editable required" 
   data-edit="nomeCompleto" 
   data-original-title="Nome Completo" 
   data-emptytext="Informe seu nome completo">
      [Valor atual do campo ou metadado, ou vazio se não estiver preenchido]
</span>
```

### Campo de texto `<textarea>`
```HTML
<!-- campo COM limite de caracteres e exibição dos botões -->
<span 
   class="js-editable required" 
   data-edit="shortDescription" 
   data-original-title="Descrição Curta" 
   data-emptytext="Insira uma descrição curta" 
   data-showButtons="bottom" 
   data-tpl='<textarea maxlength="400"></textarea>'>
   [Texto atual ou vazio]
</span>

<!-- campo SEM limite de caracteres e SEM exibição dos botões -->
<span class="js-editable" 
   data-edit="longDescription" 
   data-original-title="Descrição Longa" 
   data-emptytext="Insira uma descrição longa">
   [Texto atual ou vazio]
</span>
```
### Campo de seleção `<select>`
As opções do select são obtidas do registro do metadado.
```HTML
<span class="js-editable" 
   data-edit="genero" 
   data-original-title="Gênero" 
   data-emptytext="Selecione o gênero">
      [Valor atual ou vazio]
</span>
```
### Campo de data `datepicker`
```HTML
<span class="js-editable" 
   data-type="date" 
   data-value="2021-09-08" 
   data-edit="dataDeNascimento" 
   data-viewformat="dd/mm/yyyy" 
   data-showbuttons="false" 
   data-original-title="Data de Nascimento" 
   data-emptytext="Insira a data de nascimento">
   <!-- 
      O valor aqui é somente para apresentação quando a página não está em modo de edição e 
      é sobrescrito pelo valor do `data-value` formatato como configurado em `data-viewformat`
    -->
   08/09/2021 
</span>
```
## AngularJs
### Diretiva EditBox `<edit-box>`
```HTML
<a ng-click="editbox.open('id-da-caixa', $event)" title="Abrir EditBox">abrir</a>

<edit-box 
   id="id-da-caixa" 
   position="right" 
   title="Título da caixa" 
   spinner-condition="data.processando"
   cancel-label="Fechar" 
   submit-label="Enviar"
   on-open="" 
   on-cancel="" 
   on-submit="" 
   close-on-cancel='true'>
   <h1>Conteúdo</h1>
</edit-box>
```
### Diretiva mcSelect `<mc-select>`
```HTML
@todo
```
### Diretiva multiselect `<multiselect>`
```
@todo
```
### Diretiva editableMultiselect `<editable-multiselect>`
```HTML
<editable-multiselect 
   entity-property="acessibilidade_fisica" 
   empty-label="Selecione" 
   allow-other="true" 
   box-title="Acessibilidade física:">
</editable-multiselect>
```
# Plugins
## Base do plugin e como habilitar ele na aplicação
Um plugin do Mapas Culturais é uma classe PHP que estende a classe abstrata [MapasCulturais\Plugin](https://github.com/mapasculturais/mapasculturais/blob/master/src/protected/application/lib/MapasCulturais/Plugin.php) e precisa implementar ao menos dois métodos: `_init` e `register`. O método `_init` é onde devem ser utilizados os hooks enquanto o `register` é onde deve ser registrado os metadados, controllers etc. 
A classe Plugin deve residir dentro de uma pasta com o mesmo nome de seu namespace e, para que possa ser executado pela aplicação, deve estar na pasta [protected/application/plugins](https://github.com/mapasculturais/mapasculturais/tree/master/src/protected/application/plugins). 

Abaixo o exemplo mínimo de um plugin.

```PHP
// arquivo protected/application/plugins/MeuPlugin/Plugin.php
<?php
namespace MeuPlugin;

class Plugin extends \MapasCulturais\Plugin {
   function _init () {}

   function register () {}
}

```
Para habilitar o plugin na aplicação é necessário colocá-lo no array de plugins habilitados, na configuração da aplicação:
```PHP
    'plugins' => [
        'EvaluationMethodTechnical' => ['namespace' => 'EvaluationMethodTechnical']],
        'EvaluationMethodSimple' => ['namespace' => 'EvaluationMethodSimple'],
        'EvaluationMethodDocumentary' => ['namespace' => 'EvaluationMethodDocumentary'],

        'MeuPlugin' => ['namespace' => 'MeuPlugin']
    ]
```

### Estrutura de arquivos e pastas
Os plugins podem conter as pastas `view`, `templates`, `pages`, `layouts` e `assets` que são utilizadas quando se deseja sobrescrever algum arquivo do tema ou quando se está implementando uma nova funcionalidade que contenha alguma visão, parte de template ou asset etc. Além destas três pastas, o tema pode conter as pastas `Cotrollers`, `Entities` e `Repositories` para abrigar seus controladores, entidades e repositórios, respectivamente. Além das pastas o plugin pode conter um arquivo `db-updates.php` onde serão escritas as migrações do banco de dados, como criação de tabelas, colunas ou visões.

## Configurações de um plugin
Os plugins podem precisar de configurações e estas devem ser definidas no `__construct` da classe do plugin como no exemplo abaixo onde são definidas as configurações `min_items` e `max_items` com os valores padrão `3` e `10`:

```PHP
class Plugin extends \MapasCulturais\Plugin {

   function __construct($config = []) {
      $config += [
         'min_items' => 3,
         'max_items' => 10,
      ];

      parent::__construct($config);
   }
```
Para modificar o valor de uma configuração deve-se informar na habilitação do plugin, da seguinte maneira:

```PHP
    'plugins' => [
         .
         .
         .
         'MeuPlugin' => [
            'namespace' => 'MeuPlugin',
            'config' => ['min_items' => 1, 'max_items' => 5]
         ]
    ]
```

## Utilizando hooks
Como foi falado na [introdução](#visão-geral-dos-hooks), através dos hooks podemos modificar o comportamento padrão da aplicação e é uma das ferramentas mais utilizadas no desenvolvimento de plugins. Utilizando-se dos hooks, podemos manipular as permissões de um usuário sobre uma entidade, substituir um arquivo de template, criar um getter nas entidades, manipular o retorno do magic getter (em algumas entidades), criar uma rota, executar ação antes ou depois de eventos das entidades (save, insert, update, delete), entre muitas outras coisas.

Alguns exemplos:
```PHP
class Plugin extends \MapasCulturais\Plugin {
    function _init() {
        $app = App::i();

        // criando um getter: $agent->items
        $app->hook('entity(Agent).get(items)', function (&$value) {
            $value = is_array($value) ? $value : [1, 2, 3, 4];
        });

        // modificando o retorno de $agent->name
        $app->hook('entity(Agent).get(name)', function (&$value) {
            $value = strtoupper($value);
        });

        // criando uma rota GET /agent/meu-plugin
        $app->hook('GET(agent.meu-plugin)', function () use($app) {
            $this->requireAuthentication();
            $this->json([
                'agent' => $app->user->profile->simplify('id,name'),
                'items' => $app->user->profile->items
             ]);
        });


        $config = $this->config;

        // cria permissão que retorna true se o valor de 
        $app->hook('can(Agent.addItem)', function ($user, &$can) use($config) {
            $can = count($this->items) < $config['max_items'];
        });

        // cria permissão que retorna true se o valor de 
        $app->hook('can(Agent.deleteItem)', function ($user, &$can) use($config) {
            $can = count($this->items) > $config['min_items'];
        });
    }
```
## Registrando metadados
A classe do plugin herda os seguintes métodos para auxiliar no registro de metadados e que devem ser utilizados dentro do método `register`:
- `registerAgentMetadata`
- `registerEventMetadata`
- `registerOpportunityMetadata`
- `registerProjectMetadata`
- `registerRegistrationMetadata`
- `registerSealMetadata`
- `registerSpaceMetadata`
- `registerUserMetadata`

Exemplo de registro de metadado:
```PHP
class Plugin extends \MapasCulturais\Plugin {
    function register() {
        $max = $this->config['max_items'];
        $min = $this->config['min_items'];

        $this->registerAgentMetadata('metaDeItems', [
            'label' => 'meta de itens',
            'type' => 'number',
            'validations' => [
                "v::positive()" => "a meta de itens deve ser um número positivo"
            ]
        ]);

        $this->registerAgentMetadata('items', [
            'label' => 'items',
            'type' => 'array',
            // private => true,
            'serialize' => function ($value) {
                return json_encode($value);
            },
            'unserialize' => function ($value) {
                return json_decode($value);
            },
            'validations' => [
               // "required" => "items é requerido",
                "v::arrayVal()->length({$min}, {$max})" => "items deve ser um array com no mínimo {$min} e no máximo {$max} itens"
            ]
        ]);
    }
```
### Adicionando um campo em uma entidade
Para adicionar o campo de um metadado registrato na página de cadastro de uma entidade, primeiro crie um template part para o campo:

```PHP
// arquivo layouts/parts/meu-plugin/meta-de-items.php
<label> Meta de itens: 
   <span class="js-editable" 
      data-edit="metaDeItems"
      data-type="number"
      data-original-title="Meta de Itens" 
      data-emptytext="Informe a meta de itens">
      <?=$entity->metaDeItems?>
   </span>
</label>
```
e em seguida inclua via hook a parte na página da entidade:
```PHP
class Plugin extends \MapasCulturais\Plugin {
    function _init() {
        $app = App::i();
        .
        .
        .
        $app->hook('template(agent.<<edit|single>>.tab-about):begin', function () {
            $entity = $this->controller->requestedEntity;
            $this->part('meu-plugin/meta-de-items.php', ['entity' => $entity]);
        });
```
## Criando um controlador
Para criar um controlador primeiro crie a classe na pasta `Controllers` do plugin:
```PHP
// arquivo Controllers/MeuPlugin.php
namespace MeuPlugin\Controllers;

class MeuPlugin extends \MapasCulturais\Controller {
   function GET_index () {
      $this->json('GET /');
   }
}
``` 
e em seguida registre o controlador na aplicação:

```PHP
class Plugin extends \MapasCulturais\Plugin {
   function register() {
      $app = App::i();
      $app->registerController('meu-plugin', Controllers\MeuPlugin::class);
   }
```
## Criando uma entidade
Para criar uma entidade deve-se criar a classe na pasta `Entities` do plugin, definindo todos os atributos e mapeamentos:
```PHP
// arquivo Entities\Item.php
namespace MeuPlugin\Entities;

use Doctrine\ORM\Mapping as ORM;

/**
 * Item 
 * 
 * @ORM\Table(name="item")
 * @ORM\Entity
 * @ORM\entity(repositoryClass="MapasCulturais\Repository")
 */
class Item extends \MapasCulturais\Entity {
   /**
     * @var integer
     *
     * @ORM\Column(name="id", type="integer", nullable=false)
     * @ORM\Id
     * @ORM\GeneratedValue(strategy="SEQUENCE")
     * @ORM\SequenceGenerator(sequenceName="item_id_seq", allocationSize=1, initialValue=1)
     */
    protected $id;

    /**
     * @var string|object
     *
     * @ORM\Column(name="title", type="string", nullable=false)
     */
    protected $title;
}
```
### Criando uma tabela
Para criar a tabela para a entidade definida acima, entre no container na pasta `/var/www/html/protected/tools` e execute o comando `./doctrine orm:schema-tool:update --dump-sql | grep {table}` para gerar o SQL de atualização do banco, onde *`{table}`* é o nome da tabela definida na classe:
```SH
# na pasta /var/www/html/protected/tools
./doctrine orm:schema-tool:update --dump-sql | grep item

     CREATE SEQUENCE item_id_seq INCREMENT BY 1 MINVALUE 1 START 1;
     CREATE TABLE item (id INT NOT NULL, title VARCHAR(255) NOT NULL, PRIMARY KEY(id));
```
após obter o SQL deve-se criar um arquivo `db-updates.php`:

```PHP
// arquivo db-updates.php
use function MapasCulturais\__exec;

return [
    'create table item' => function() {
        __exec("CREATE SEQUENCE item_id_seq INCREMENT BY 1 MINVALUE 1 START 1;");
        __exec("CREATE TABLE item (id INT NOT NULL, title VARCHAR(255) NOT NULL, PRIMARY KEY(id));");
    }
];
```

execute o script `db-update.sh` ou reinicie o container:
```SH
# na pasta /var/www/scripts
./db-update.sh

Applying db update "UPDATING ENUM TYPES":
-------------------------------------------------------------------------------------------------------

-------------------------------------------------------------------------------------------------------
.
.
.

Applying db update "create table item":
-------------------------------------------------------------------------------------------------------

-------------------------------------------------------------------------------------------------------

```

## Criando EntityController para a entidade criada
O EntityController deve ter o mesmo nome que a entidade criada, então crie o arquivo `Item.php` na pasta `Controllers` do plugin:

```PHP
// arquivo Controllers/Item.php
namespace MeuPlugin\Controllers;
use MapasCulturais\Traits\ControllerAPI;

class Item extends \MapasCulturais\Controllers\EntityController {
   use ControllerAPI;
}
```

registre o controlador na aplicação:
```PHP
class Plugin extends \MapasCulturais\Plugin {
   function register() {
      $app = App::i();
      $app->registerController('meu-plugin', Controllers\MeuPlugin::class);
      $app->registerController('item', Controllers\Item::class);
   }
```
## Criando módulo AngularJs
