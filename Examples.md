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
    +"from": "***email***"
    +"to": "***email***"
    +"date": "2021-04-08T19:42:51"
    +"status": 4
    +"statusname": "Error"
    +"statuschangedate": "2021-04-08T19:42:51"
    +"datesent": "0001-01-01T00:00:00"
    +"dateopened": null
    +"dateclicked": null
    +"errormessage": "Purchase a Private IP to view detailed bounce messages."
    +"transactionid": "2713d123-4d9d-41ef-c023-37f22a0d6ffa"
    +"envelopefrom": "***email***"
  }
}
```
