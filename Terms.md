So you wanna interact with terms? We got you covered.

This SDK implements all 5 current terms operations, see usage below:

## Table of Contents
- [Basic service client initialization](#basic-service-client-initialization)
- [Listing terms](#listing-terms)
- [Retrieving a single term](#retrieving-a-single-term)
- [Term Creation](#term-creation)
- [Updating a term](#updating-a-term)
- [Deleting Terms](#deleting-terms)

## Basic service client initialization

This code shows how you can get a term client interface.

```php
<?php
require_once 'vendor/autoload.php';

$key = 'your-key';
$secret = 'your-secret';
$url = 'your-blackboard-url';
$clientCredentials = new \BlackboardLearn\Model\ClientCredentials($key, $secret);
$service = \BlackboardLearn\Service\ServicesManager::initWithClientCredentials($clientCredentials, $url);
$termService = $service->getTermService();
```

## Listing terms

The code below shows how you can list terms using the term client.

```php
<?php
// prior steps
$termService = $service->getTermService();

// Query parameters, so you can paginate.
$limit = new \BlackboardLearn\Utils\LimitParameter(200); // At this time 200 is the maximum amount allowed
$offset = new \BlackboardLearn\Utils\OffsetParameter(0); // 0 to start from 1st page.

// Getting your terms.
$terms = $termService->getTerms([$limit, $offset]); // It expect no parameters or an array of parameters.
```

## Retrieving a single term

The code below shows how you can retrieve a single term using the client.

```php
<?php
// prior steps
$termService = $service->getTermService();

$term = new Term();
$term->setId('_762_1'); // The term ID is the only required property needed to be set when querying terms
$foundTerm = $termService->getTerm($term);
```
## Term Creation

Sometimes you may wanna create some terms on your own, the code below teaches how to do it using this client.

```php
<?php
// prior steps
$termService = $service->getTermService();

// All terms need an availability!
$availability = new Availability(Availability::AVAILABILITY_AVAILABLE, Duration::createContinuousDuration());

$term = new Term();
$term->setExternalId('api_testing_2')
    ->setName('API Testing 2')
    ->setDescription('<p><strong>A test using the rest api!</strong></p>')
    ->setAvailability($availability);

$newTerm = $termService->createTerm($term);
```

## Updating a term

As humans we can and will make mistakes, also stuff changes, for this and other situations our client implements the update method.

```php
<?php
// prior steps
$termService = $service->getTermService();

$availability = new Availability(Availability::AVAILABILITY_AVAILABLE, Duration::createContinuousDuration());

$term = new Term();
$term->setId('_762_1')
    ->setExternalId('api_testing_2')
    ->setDataSourceId('_2_1')
    ->setName('API Testing #2')
    ->setDescription('<p><strong>A test using the rest api!</strong></p>')
    ->setAvailability($availability);

$updatedTerm = $termService->updateTerm($term);
```

## Deleting Terms

I sincerely don't know why you would wanna take a definitive action of this nature, but hey, just be careful ok?

```php
<?php
// prior steps
$termService = $service->getTermService();


$term = new Term();
$term->setId('_762_1'); // The term ID is the only required property needed to be set when deleting terms
$deleted = $termService->deleteTerm($term); // Will return true or throw an exception.
```