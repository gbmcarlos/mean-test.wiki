# MEAN Test

## Estimate and planning
### Step 1: 2 + 2 hours

#### Investigate the API: 0.5 hours

* Define each parameter and its options and constraints
* Define change in the url path

#### Model design: 0.5 hours
* Features and taxonomies

#### Basic design of the views and the API wrapper: 0.5 hours
* Define views and behavior
* Define elements of the view and its functionality

#### Project basic structure design: 0.5 hours
* Establish bundles, controllers, services, repositories, and configurations

Extra: 2 hours

### Step 2: 21 + 3 hours

#### Built environment: 2 hours
* Built environment, repositories and documentation

#### Implement API wrapper: 3 hours
* Controllers and parameters

#### Implement views: 2 hours
* Layout and basic design

#### Basic view functionality: 4 hours
* Angular and basic connection with the backend

#### Basic functional search: 2 hours
* Url composition and connection with the API wrapper

#### Filtering y sorting: 4 hours
* Collection management with Angular and search update

#### Improvement: 4 hours

Extra: 3 hours

### Step 3: 8 + 2 horas

#### Database design: 2 hours

#### Environment and connection with the database: 2 hours

#### Statistics integration: 4 hours

Extra: 2 hours

## Documentation:

### Api investigation:

HTTP GET http://www.souqalmal.com/api/product

```
"apiCountry": default "ae", mandatory
"apiLanguage": default "en", mandatory
"categoryId": default "543857a388de100000ae90bb", (credit cards), mandatory
"filter": url-encoded json:
{
  "quickFilter": [
    "islamic_finance",
    "monthly_fee",
    "cnl_product"
  ],
  "sort": "interestRate",
  "order": "ASC",
  "providers": [
    "543857e688de100000b05978",
    "543857e688de100000b059dd"
   ],
  "features": "balance-transfer",
  "category": "credit-cards",
  "userSalary": "10000",
  "email_address": "gbmcarlos2@gmail.com"
}
"limit": int,
"pageNum": number page -1
"order": true o false
"sort": ‘interestRate’
```
Need to establish all to options for some parameters, such as providers and sort

### Model design:
```
{
   "_id": "",
   "timestamp": "",
   "category": "",
   "sort": {
       "filter": "",
       "direction": ""
   },
   "pageNum": "",
   "filters": [],
   "results_number": "",
   "results": [],
   "email_address": “”
}
```
### Frontend design:

Single page. An upper panel for the “sort”, “features”, “userSalary” and “email_address” parameters. Two more panels at the left, one for the "quick_filters" and one below for the "providers" Product presentation design similar to the original one.

### API wrapper design

A single endpoint wich redirects the request the original API and returns de result. The required data will be fetch in the frontend.

### Project design

Vertical distribution.

Back: Two bundles, one for the wrapper and another for the statistics persistence. The wrapper will be a service itself and a service will persist the statistics acting as a repository.

Front: A single Angular module, controllers for the parameters panels and another for the results and navigation