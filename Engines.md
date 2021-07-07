# Engines API

> Engines describe and provide access to the various models available in the API. You can refer to the [Engines](https://beta.openai.com/docs/engines) documentation to understand what engines are available and the differences between them.
> 
> https://beta.openai.com/docs/api-reference/engines

```php
use SiteOrigin\OpenAI\Client;
$client = new Client($_ENV['OPENAI_API_KEY']);
$engines = $client->engines()->list();
```

The shortened output of `$engines` in JSON format:

```php
(object) array(
   'object' => 'list',
   'data' => 
  array (
    0 => 
    (object) array(
       'id' => 'ada',
       'object' => 'engine',
       'created' => NULL,
       'max_replicas' => NULL,
       'owner' => 'openai',
       'permissions' => NULL,
       'ready' => true,
       'ready_replicas' => NULL,
       'replicas' => NULL,
    ),
    1 => 
    (object) array(
       'id' => 'babbage',
       'object' => 'engine',
       'created' => NULL,
       'max_replicas' => NULL,
       'owner' => 'openai',
       'permissions' => NULL,
       'ready' => true,
       'ready_replicas' => NULL,
       'replicas' => NULL,
    ),
    2 => 
    (object) array(
       'id' => 'content-filter-alpha',
       'object' => 'engine',
       'created' => NULL,
       'max_replicas' => NULL,
       'owner' => 'openai',
       'permissions' => NULL,
       'ready' => true,
       'ready_replicas' => NULL,
       'replicas' => NULL,
    ),
    3 => (object) array( /* ... */ ),
    4 => (object) array( /* ... */ ),
    5 => (object) array( /* ... */ ),
    6 => (object) array( /* ... */ ),
    7 => (object) array( /* ... */ ),
    
  ),
)
```