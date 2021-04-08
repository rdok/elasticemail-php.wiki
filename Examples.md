## How do I send an email?
```php
$elasticEmail = new ElasticEmail($_ENV['ELASTIC_EMAIL_API_KEY']);
$response = $elasticEmail->email()->send([
    'to' => $_ENV['TEST_EMAIL_TO'],
    'from' => $_ENV['TEST_EMAIL_FROM'],
    'subject' => 'Subject Lorem Ipsum',
    'bodyText' => 'Your mind will answer most questions if you learn '
]);

d($response->getBody());
```

Prints:
```
{#29
  +"success": true
  +"data": {#52
    +"transactionid": "2713d12d-759d-01cf-c02d-09fc24036194"
    +"messageid": "bDPj-vyHH7AUeyA_fKvYyg2"
  }
}
```

## How do I get the status an email sent?
Get the `messageid` from the email sent and use it as follows:
```php
$elasticEmail = new ElasticEmail($_ENV['ELASTIC_EMAIL_API_KEY']);
$response = $elasticEmail->email()->status()
    ->request('bDPj-vyHH7AUeyA_fKvYyg2');

d($response->getBody());
```

Prints:
```
{#56
  +"success": true
  +"data": {#43
    +"from": "___email___"
    +"to": "___email___"
    +"date": "2021-04-08T19:43:31"
    +"status": 5
    +"statusname": "Sent"
    +"statuschangedate": "2021-04-08T19:43:31"
    +"datesent": "2021-04-08T19:43:31"
    +"dateopened": null
    +"dateclicked": null
    +"errormessage": ""
    +"transactionid": "2713d12d-759d-01cf-c02d-09fc24036194"
    +"envelopefrom": "___email___"
  }
}
```
