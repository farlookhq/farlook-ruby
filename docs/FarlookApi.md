# Farlook::FarlookApi

All URIs are relative to *https://farlook.invalid*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**batch_extract**](FarlookApi.md#batch_extract) | **POST** /v1/batch-extract | Extract a list of public pages |
| [**cancel_job**](FarlookApi.md#cancel_job) | **POST** /v1/jobs/{id}/cancel | Cancel a job |
| [**crawl**](FarlookApi.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages |
| [**extract**](FarlookApi.md#extract) | **POST** /v1/extract | Turn a page into readable content |
| [**job**](FarlookApi.md#job) | **GET** /v1/jobs/{id} | Get a job and its result |
| [**jobs**](FarlookApi.md#jobs) | **GET** /v1/jobs | List background jobs |
| [**logs**](FarlookApi.md#logs) | **GET** /v1/logs | List request logs |
| [**map**](FarlookApi.md#map) | **POST** /v1/map | Discover page and sitemap URLs |
| [**register_webhook**](FarlookApi.md#register_webhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook |
| [**research**](FarlookApi.md#research) | **POST** /v1/research | Generate a source-linked report |
| [**search**](FarlookApi.md#search) | **POST** /v1/search | Find pages across the web |
| [**usage**](FarlookApi.md#usage) | **GET** /v1/usage | Read your workspace balance |
| [**webhook_status**](FarlookApi.md#webhook_status) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status |


## batch_extract

> <Map202Response> batch_extract(batch_extract_request, opts)

Extract a list of public pages

Creates a background job for up to 20 unique public URLs. Returns successful pages and individual failures; poll the job for results.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new
batch_extract_request = Farlook::BatchExtractRequest.new({urls: ['urls_example']}) # BatchExtractRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Use a unique key per logical operation and reuse it for retries with identical input.
}

begin
  # Extract a list of public pages
  result = api_instance.batch_extract(batch_extract_request, opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->batch_extract: #{e}"
end
```

#### Using the batch_extract_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Map202Response>, Integer, Hash)> batch_extract_with_http_info(batch_extract_request, opts)

```ruby
begin
  # Extract a list of public pages
  data, status_code, headers = api_instance.batch_extract_with_http_info(batch_extract_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Map202Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->batch_extract_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **batch_extract_request** | [**BatchExtractRequest**](BatchExtractRequest.md) |  |  |
| **idempotency_key** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## cancel_job

> <CancelJob200Response> cancel_job(id)

Cancel a job

Cancels a pending or running job and refunds its reservation when the transition succeeds. An in-flight upstream call may finish, but its result is discarded. Terminal jobs cannot be cancelled.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new
id = 'id_example' # String | Job ID returned by map, crawl, batch extract or research.

begin
  # Cancel a job
  result = api_instance.cancel_job(id)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->cancel_job: #{e}"
end
```

#### Using the cancel_job_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CancelJob200Response>, Integer, Hash)> cancel_job_with_http_info(id)

```ruby
begin
  # Cancel a job
  data, status_code, headers = api_instance.cancel_job_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CancelJob200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->cancel_job_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Job ID returned by map, crawl, batch extract or research. |  |

### Return type

[**CancelJob200Response**](CancelJob200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## crawl

> <Map202Response> crawl(crawl_request, opts)

Read a bounded set of site pages

Follows same-origin links, deduplicates URLs and keeps successful pages when others fail. max_pages limits attempted pages, not guaranteed successes. Stops starting pages after 120 seconds; an in-flight fetch can finish later. Cancellation is checked between pages.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new
crawl_request = Farlook::CrawlRequest.new({url: 'url_example'}) # CrawlRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Use a unique key per logical operation and reuse it for retries with identical input.
}

begin
  # Read a bounded set of site pages
  result = api_instance.crawl(crawl_request, opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->crawl: #{e}"
end
```

#### Using the crawl_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Map202Response>, Integer, Hash)> crawl_with_http_info(crawl_request, opts)

```ruby
begin
  # Read a bounded set of site pages
  data, status_code, headers = api_instance.crawl_with_http_info(crawl_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Map202Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->crawl_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **crawl_request** | [**CrawlRequest**](CrawlRequest.md) |  |  |
| **idempotency_key** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## extract

> <Extract200Response> extract(extract_request, opts)

Turn a page into readable content

Fetches one public HTML page and extracts its main content. Optional schema requests structured JSON from the configured model. No JavaScript rendering, browser interactions, PDF/OCR or external-provider fallback.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new
extract_request = Farlook::ExtractRequest.new({url: 'url_example'}) # ExtractRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Use a unique key per logical operation and reuse it for retries with identical input.
}

begin
  # Turn a page into readable content
  result = api_instance.extract(extract_request, opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->extract: #{e}"
end
```

#### Using the extract_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Extract200Response>, Integer, Hash)> extract_with_http_info(extract_request, opts)

```ruby
begin
  # Turn a page into readable content
  data, status_code, headers = api_instance.extract_with_http_info(extract_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Extract200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->extract_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **extract_request** | [**ExtractRequest**](ExtractRequest.md) |  |  |
| **idempotency_key** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Extract200Response**](Extract200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## job

> <Map202Response> job(id)

Get a job and its result

Poll this endpoint until status is succeeded, failed or cancelled. The result field appears after success.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new
id = 'id_example' # String | Job ID returned by map, crawl, batch extract or research.

begin
  # Get a job and its result
  result = api_instance.job(id)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->job: #{e}"
end
```

#### Using the job_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Map202Response>, Integer, Hash)> job_with_http_info(id)

```ruby
begin
  # Get a job and its result
  data, status_code, headers = api_instance.job_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Map202Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->job_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Job ID returned by map, crawl, batch extract or research. |  |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## jobs

> <Jobs200Response> jobs(opts)

List background jobs

Lists jobs belonging to the API key’s workspace, newest first.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new
opts = {
  limit: 56, # Integer | Page size.
  cursor: 'cursor_example', # String | Use next_cursor from the previous response. Newest records first.
  type: 'map', # String | Filter by operation.
  status: 'pending' # String | Filter by job status.
}

begin
  # List background jobs
  result = api_instance.jobs(opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->jobs: #{e}"
end
```

#### Using the jobs_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Jobs200Response>, Integer, Hash)> jobs_with_http_info(opts)

```ruby
begin
  # List background jobs
  data, status_code, headers = api_instance.jobs_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Jobs200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->jobs_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | Page size. | [optional][default to 50] |
| **cursor** | **String** | Use next_cursor from the previous response. Newest records first. | [optional] |
| **type** | **String** | Filter by operation. | [optional] |
| **status** | **String** | Filter by job status. | [optional] |

### Return type

[**Jobs200Response**](Jobs200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## logs

> <Logs200Response> logs(opts)

List request logs

Returns workspace request records, newest first. Paginate using next_cursor.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new
opts = {
  limit: 56, # Integer | Page size.
  cursor: 'cursor_example', # String | Use next_cursor from the previous response. Newest records first.
  operation: 'search_basic', # String | Filter by billed operation.
  status_code: 56 # Integer | Filter by HTTP status.
}

begin
  # List request logs
  result = api_instance.logs(opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->logs: #{e}"
end
```

#### Using the logs_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Logs200Response>, Integer, Hash)> logs_with_http_info(opts)

```ruby
begin
  # List request logs
  data, status_code, headers = api_instance.logs_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Logs200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->logs_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | Page size. | [optional][default to 50] |
| **cursor** | **String** | Use next_cursor from the previous response. Newest records first. | [optional] |
| **operation** | **String** | Filter by billed operation. | [optional] |
| **status_code** | **Integer** | Filter by HTTP status. | [optional] |

### Return type

[**Logs200Response**](Logs200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## map

> <Map202Response> map(map_request, opts)

Discover page and sitemap URLs

Discovers page links and same-origin sitemap URLs, including robots.txt directives and nested sitemaps. Accepts a page or sitemap URL. Returns at most 500 URLs; processes at most 5 sitemap documents and 8 total fetches within 45 seconds. Page links can include external URLs; sitemap fetches stay on the exact origin. Results are bounded, not a guaranteed complete site inventory.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new
map_request = Farlook::MapRequest.new({url: 'url_example'}) # MapRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Use a unique key per logical operation and reuse it for retries with identical input.
}

begin
  # Discover page and sitemap URLs
  result = api_instance.map(map_request, opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->map: #{e}"
end
```

#### Using the map_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Map202Response>, Integer, Hash)> map_with_http_info(map_request, opts)

```ruby
begin
  # Discover page and sitemap URLs
  data, status_code, headers = api_instance.map_with_http_info(map_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Map202Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->map_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **map_request** | [**MapRequest**](MapRequest.md) |  |  |
| **idempotency_key** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## register_webhook

> <WebhookStatus200Response> register_webhook(id, register_webhook_request, opts)

Register a completion webhook

Register one public HTTPS callback per job. A terminal job is delivered with a signed status notification, with up to five attempts.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new
id = 'id_example' # String | Job ID returned by map, crawl, batch extract or research.
register_webhook_request = Farlook::RegisterWebhookRequest.new({url: 'url_example', secret: 'secret_example'}) # RegisterWebhookRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Use a unique key per logical operation and reuse it for retries with identical input.
}

begin
  # Register a completion webhook
  result = api_instance.register_webhook(id, register_webhook_request, opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->register_webhook: #{e}"
end
```

#### Using the register_webhook_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookStatus200Response>, Integer, Hash)> register_webhook_with_http_info(id, register_webhook_request, opts)

```ruby
begin
  # Register a completion webhook
  data, status_code, headers = api_instance.register_webhook_with_http_info(id, register_webhook_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookStatus200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->register_webhook_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Job ID returned by map, crawl, batch extract or research. |  |
| **register_webhook_request** | [**RegisterWebhookRequest**](RegisterWebhookRequest.md) |  |  |
| **idempotency_key** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**WebhookStatus200Response**](WebhookStatus200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## research

> <Map202Response> research(research_request, opts)

Generate a source-linked report

Searches for up to 10 source URLs for mini or 20 for pro, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new
research_request = Farlook::ResearchRequest.new({query: 'query_example'}) # ResearchRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Use a unique key per logical operation and reuse it for retries with identical input.
}

begin
  # Generate a source-linked report
  result = api_instance.research(research_request, opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->research: #{e}"
end
```

#### Using the research_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Map202Response>, Integer, Hash)> research_with_http_info(research_request, opts)

```ruby
begin
  # Generate a source-linked report
  data, status_code, headers = api_instance.research_with_http_info(research_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Map202Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->research_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **research_request** | [**ResearchRequest**](ResearchRequest.md) |  |  |
| **idempotency_key** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## search

> <Search200Response> search(search_request, opts)

Find pages across the web

Returns ranked search results and formatted search excerpts. Basic and advanced use the same backend. Requested results are billed in blocks of ten.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new
search_request = Farlook::SearchRequest.new({query: 'query_example'}) # SearchRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Use a unique key per logical operation and reuse it for retries with identical input.
}

begin
  # Find pages across the web
  result = api_instance.search(search_request, opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->search: #{e}"
end
```

#### Using the search_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Search200Response>, Integer, Hash)> search_with_http_info(search_request, opts)

```ruby
begin
  # Find pages across the web
  data, status_code, headers = api_instance.search_with_http_info(search_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Search200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->search_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **search_request** | [**SearchRequest**](SearchRequest.md) |  |  |
| **idempotency_key** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Search200Response**](Search200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## usage

> <Usage200Response> usage

Read your workspace balance

Returns the current credit balance, plan and USD balance in integer cents. The workspace is determined by the API key.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new

begin
  # Read your workspace balance
  result = api_instance.usage
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->usage: #{e}"
end
```

#### Using the usage_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Usage200Response>, Integer, Hash)> usage_with_http_info

```ruby
begin
  # Read your workspace balance
  data, status_code, headers = api_instance.usage_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Usage200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->usage_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Usage200Response**](Usage200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## webhook_status

> <WebhookStatus200Response> webhook_status(id)

Read webhook delivery status

Read attempts and delivery status for a job in your workspace.

### Examples

```ruby
require 'time'
require 'farlook-sdk'
# setup authorization
Farlook.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Farlook::FarlookApi.new
id = 'id_example' # String | Job ID returned by map, crawl, batch extract or research.

begin
  # Read webhook delivery status
  result = api_instance.webhook_status(id)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->webhook_status: #{e}"
end
```

#### Using the webhook_status_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookStatus200Response>, Integer, Hash)> webhook_status_with_http_info(id)

```ruby
begin
  # Read webhook delivery status
  data, status_code, headers = api_instance.webhook_status_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookStatus200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->webhook_status_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Job ID returned by map, crawl, batch extract or research. |  |

### Return type

[**WebhookStatus200Response**](WebhookStatus200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

