1. [encontro 1: introdução](#encontro-1-introdução)
   1. [Tecnologias envolvidas](#tecnologias-envolvidas)
   2. [Entidades principais e secundárias e diagrama de relacionamento de entidade](#entidades-principais-e-secundárias-e-diagrama-de-relacionamento-de-entidade)
   3. [Subindo ambiente de desenvolvimento](#subindo-ambiente-de-desenvolvimento)
   4. [Script `shell.sh` e breakpoint com `eval(\psy\sh())`](#script-shellsh-e-breakpoint-com-evalpsysh)
   5. [Ciclo de vida da aplicação](#ciclo-de-vida-da-aplicação)
   6. [Visão geral dos hooks](#visão-geral-dos-hooks)
   7. [MagicGetter e MagicSetter](#magicgetter-e-magicsetter)
2. [encontro 2: entidades](#encontro-2-entidades)
   1. [trabalhando com entidades (CRUD e os repositórios)](#trabalhando-com-entidades-crud-e-os-repositórios)
   2. [permissões no nível do modelo e diagrama de permissões](#permissões-no-nível-do-modelo-e-diagrama-de-permissões)
   3. [metadados, taxonomias e termos, arquivos](#metadados-taxonomias-e-termos-arquivos)
   4. [traits de entidades](#traits-de-entidades)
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


# Encontro 1: Introdução
O intuito do primeiro encontro é prepara o desenvolvedor para a jornada que se inicia. Considera-se que o desenvolvedor possua conhecimento ao menos intermediário de PHP, orientação a objetos, Git e SQL (PostgresSQL) e tenha o docker e o docker-compose funcionando em seu computador, de preferência em ambiente Linux ou MacOS.

## Tecnologias envolvidas
No backend o Mapas Culturais é desenvolvido em PHP utilizando o [Slim v2](https://www.slimframework.com/docs/v2/) como microframework e o [Doctrine](https://www.doctrine-project.org/index.html) como ORM, entre outras bibliotecas como o [Respect\Validation](https://respect-validation.readthedocs.io/)

No frontend são utilizados o [AngularJS](https://angularjs.org/), [xeditable](https://vitalets.github.io/x-editable/) e [leaflet](https://leafletjs.com/), entre outras bibliotecas.


## Entidades principais e auxiliares e diagrama de relacionamento de entidade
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

## Subindo ambiente de desenvolvimento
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

## Visão geral dos hooks
Hooking (enganchar em inglês) é a forma que o Mapas Culturais oferece ao desenvolvedor para que ele possa alterar ou estender o comportamento padrão da aplicação, sem que para isso ele precise modificar seu código. Há hooks espalhados por toda a aplicação e estes estão divididos basicamente em 2 grandes grupos: os hooks de template (template hooks), que como o nome diz são definidos nos arquivos de template dos temas, plugins ou módulos, e os hooks da aplicação, que são definidos no core da aplicação.

### Template Hooks
Os template hooks são definidos chamando o método `applyTemplateHook` do tema, que recebe 2 parâmetros para nomear o hook (`$name` e `$sufix`), além dos argumentos que serão passados para o callback *enganchado*. Os hooks definidos por este método receberão o nome `template(controllerId.actionName.nome-do-hook):sufix`. Costuma-se utilizar 4 sufixos para cada nome de hook: `before`, `begin`, `end`, `after`, como no exemplo abaixo, possibilitando que sejam incluídos código antes, no início, no fim ou depois da div:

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

# Encontro 2: Entidades
O Mapas Culturais utiliza o [Doctrine](https://www.doctrine-project.org/index.html) como ORM, e para o Doctrine as entidades representam um mapeamento entre o modelo orientado a objetos e o modelo relacional do banco de dados. Uma classe de entidade representa uma tabela enquanto uma instância dessa classe representa uma entrada nesta tabela.

O Mapas Culturais implementa na classe [MapasCulturais\Entity](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entity.php) uma abstração em cima das entidades do Doctrine para facilitar a validação da entidade, as operações CRUD e ao mesmo tempo cuidar das permissões, impedindo que um usuário faça operações e/ou visualize informações que ele não tem permissão. Todas as entidades do mapas estendem esta classe.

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
O sistema de permissões do Mapas Culturais é implementado no nível do modelo. Esta abordagem auxilia na prevenção de bugs, uma vez que o controle do que um usuário pode ver, criar, modificar, ou deletar acontece automaticamente, disparando uma exceção [PermissionDenied](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Exceptions/PermissionDenied.php) quando uma operação não permitida for executada.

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

Pode-se verificar a permissão antes de efetuar uma operação utilizando o método `checkPermission`, que dispara uma exceção de `PermissionDenied` quando o método canUser da permissão retornar false. Esta função é muito útil nos controladores, como veremos no próximo encontro.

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
A implementação das taxonomias é feita em torno das entidades [Term](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/Term.php) e [TermRelation](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Entities/TermRelation.php) e do trait [EntityTaxonomies](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityTaxonomies.php).

Uma vez registrada uma taxonomia, vc pode acessar e definir os termos que uma entidade principal utiliza desta taxonomia da seguinte maneira, utilizando como exemplo a taxonomia `tag`:

```PHP
$tags = $agent->terms['tag'];
$tags[] = 'mapas'; 
$agent->terms['tag'] = $tags;

$agent->save();
```
A operação do exemplo acima adicionará uma entrada na tabela `term` para o termo *mapas* da taxonomia `tag` (somente se ainda não houver o termo) e outra entrada na tabela `term_relation` relacionando entre o termo criado ao agente

### Arquivos
@todo
## Traits de entidades
Os seguintes traits estão disponíveis e são utilizados nas diversas entidades:
- [EntityAgentRelation](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityAgentRelation.php)
- [EntityArchive](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityArchive.php)
- [EntityAvatar](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityAvatar.php)
- [EntityDraft](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityDraft.php)
- [EntityFiles](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityFiles.php)
- [EntityGeoLocation](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityGeoLocation.php)
- [EntityMetaLists](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityMetaLists.php)
- [EntityMetadata](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityMetadata.php)
- [EntityNested](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityNested.php)
- [EntityOpportunities](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityOpportunities.php)
- [EntityOriginSubsite](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityOriginSubsite.php)
- [EntityOwnerAgent](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityOwnerAgent.php)
- [EntityPermissionCache](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityPermissionCache.php)
- [EntityRevision](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityRevision.php)
- [EntitySealRelation](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntitySealRelation.php)
- [EntitySoftDelete](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntitySoftDelete.php)
- [EntityTaxonomies](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityTaxonomies.php)
- [EntityTypes](https://github.com/mapasculturais/mapasculturais/blob/develop/src/protected/application/lib/MapasCulturais/Traits/EntityTypes.php)

# Encontro 3: Controladores
em construção

# Encontro 4: Temas
em construção

# Encontro 5: Plugins
em construção