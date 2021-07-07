# OpenAI API PHP Wrapper 

This is a PHP wrapper for OpenAI's [GPT-3 API](https://beta.openai.com/docs/api-reference/). It's built on top of [GuzzleHTTP](https://docs.guzzlephp.org/en/stable/).

## Installation

You can install the package via [composer](https://getcomposer.org/):

```bash
composer require siteorigin/openai-api
```

## Getting Started

Once you have everything installed, you can create a client and start making API calls.

```php
use SiteOrigin\OpenAI\Client;
use SiteOrigin\OpenAI\Engines;
$client = new Client($_ENV['OPENAI_API_KEY']);
$completions = $client->completions(Engines::DAVINCI)->complete("The most important technology for humanity is", [
    'max_tokens' => 32,
    'temperature' => 0.8,
    'n' => 4,
    'stop' => ["\n", '.']
]);
```

Easy. Now we can dive into all the specific API calls.

* [Engines](Engines.md)
* [Completions](Completions.md)
* [Searches](Searches.md)
* [Classifications](Classifications.md)
* [Answers](Answers.md)
* [Files](Files.md)