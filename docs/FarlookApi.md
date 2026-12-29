# Farlook::FarlookApi

All URIs are relative to *https://farlook.invalid*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**auth_status**](FarlookApi.md#auth_status) | **GET** /v1/auth/status | Check your API key |
| [**batch_extract**](FarlookApi.md#batch_extract) | **POST** /v1/batch-extract | Extract a list of public pages |
| [**cancel_job**](FarlookApi.md#cancel_job) | **POST** /v1/jobs/{id}/cancel | Cancel a job |
| [**contents**](FarlookApi.md#contents) | **POST** /v1/contents | Read archived pages |
| [**crawl**](FarlookApi.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages |
| [**create_monitor**](FarlookApi.md#create_monitor) | **POST** /v1/monitors | Schedule page or site checks |
| [**data_call**](FarlookApi.md#data_call) | **POST** /v1/data/{platform}/{method} | Call a Farlook Data method |
| [**data_categories**](FarlookApi.md#data_categories) | **GET** /v1/data/categories | Read Data categories |
| [**data_method**](FarlookApi.md#data_method) | **GET** /v1/data/methods/{platform}/{method} | Read Data method |
| [**data_methods**](FarlookApi.md#data_methods) | **GET** /v1/data/methods | Read Data methods |
| [**data_platform**](FarlookApi.md#data_platform) | **GET** /v1/data/platforms/{platform} | Read Data platform |
| [**data_platforms**](FarlookApi.md#data_platforms) | **GET** /v1/data/platforms | Read Data platforms |
| [**extract**](FarlookApi.md#extract) | **POST** /v1/extract | Turn a page into readable content |
| [**get_monitor**](FarlookApi.md#get_monitor) | **GET** /v1/monitors/{id} | Inspect a monitor and its pages |
| [**job**](FarlookApi.md#job) | **GET** /v1/jobs/{id} | Get a job and its result |
| [**jobs**](FarlookApi.md#jobs) | **GET** /v1/jobs | List background jobs |
| [**logs**](FarlookApi.md#logs) | **GET** /v1/logs | List request logs |
| [**map**](FarlookApi.md#map) | **POST** /v1/map | Discover page and sitemap URLs |
| [**monitor_history**](FarlookApi.md#monitor_history) | **GET** /v1/monitors/{id}/history | Read change history and alert status |
| [**monitors**](FarlookApi.md#monitors) | **GET** /v1/monitors | List workspace monitors |
| [**register_webhook**](FarlookApi.md#register_webhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook |
| [**research**](FarlookApi.md#research) | **POST** /v1/research | Generate a source-linked report |
| [**rewind**](FarlookApi.md#rewind) | **POST** /v1/rewind | Inspect page history |
| [**search**](FarlookApi.md#search) | **POST** /v1/search | Find pages across the web |
| [**stop_monitor**](FarlookApi.md#stop_monitor) | **DELETE** /v1/monitors/{id} | Stop a monitor and delete its history |
| [**usage**](FarlookApi.md#usage) | **GET** /v1/usage | Read your workspace balance |
| [**webhook_status**](FarlookApi.md#webhook_status) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status |


## auth_status

> <AuthStatus200Response> auth_status

Check your API key

Verify an active workspace API key and list its permissions. Credits are null without the usage scope.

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
  # Check your API key
  result = api_instance.auth_status
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->auth_status: #{e}"
end
```

#### Using the auth_status_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AuthStatus200Response>, Integer, Hash)> auth_status_with_http_info

```ruby
begin
  # Check your API key
  data, status_code, headers = api_instance.auth_status_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AuthStatus200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->auth_status_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**AuthStatus200Response**](AuthStatus200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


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


## contents

> <Contents200Response> contents(contents_request, opts)

Read archived pages

Read up to ten known URLs by a UTC cutoff. Normalized duplicates count once. Check statuses for missing pages. Never contacts the live site. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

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
contents_request = Farlook::ContentsRequest.new({ids: ['ids_example'], snapshot_as_of: 'snapshot_as_of_example'}) # ContentsRequest |
opts = {
  idempotency_key: 'idempotency_key_example' # String | Use a unique key per logical operation and reuse it for retries with identical input.
}

begin
  # Read archived pages
  result = api_instance.contents(contents_request, opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->contents: #{e}"
end
```

#### Using the contents_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Contents200Response>, Integer, Hash)> contents_with_http_info(contents_request, opts)

```ruby
begin
  # Read archived pages
  data, status_code, headers = api_instance.contents_with_http_info(contents_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Contents200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->contents_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **contents_request** | [**ContentsRequest**](ContentsRequest.md) |  |  |
| **idempotency_key** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Contents200Response**](Contents200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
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


## create_monitor

> <CreateMonitor201Response> create_monitor(create_monitor_request)

Schedule page or site checks

Create up to 10 schedules per workspace. Identical settings return the existing monitor. Failed checks are free.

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
create_monitor_request = Farlook::CreateMonitorRequest.new({url: 'url_example'}) # CreateMonitorRequest |

begin
  # Schedule page or site checks
  result = api_instance.create_monitor(create_monitor_request)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->create_monitor: #{e}"
end
```

#### Using the create_monitor_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateMonitor201Response>, Integer, Hash)> create_monitor_with_http_info(create_monitor_request)

```ruby
begin
  # Schedule page or site checks
  data, status_code, headers = api_instance.create_monitor_with_http_info(create_monitor_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateMonitor201Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->create_monitor_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_monitor_request** | [**CreateMonitorRequest**](CreateMonitorRequest.md) |  |  |

### Return type

[**CreateMonitor201Response**](CreateMonitor201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## data_call

> Hash&lt;String, Object&gt; data_call(platform, method, request_body, opts)

Call a Farlook Data method

Check the scope and availability in GET /v1/data/methods/{platform}/{method}. Only methods marked Available accept live requests. Start allows 50 successful Social requests per workspace per UTC month, including pages. Reuse cursors with the same input. Replays outside the permitted retention period return 409.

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
platform = 'platform_example' # String | Platform identifier, e.g. twitter.
method = 'method_example' # String | Method identifier, e.g. profile.
request_body = { key: 3.56} # Hash<String, Object> |
opts = {
  idempotency_key: 'idempotency_key_example' # String | Use a unique key per logical operation and reuse it for retries with identical input.
}

begin
  # Call a Farlook Data method
  result = api_instance.data_call(platform, method, request_body, opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->data_call: #{e}"
end
```

#### Using the data_call_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Hash&lt;String, Object&gt;, Integer, Hash)> data_call_with_http_info(platform, method, request_body, opts)

```ruby
begin
  # Call a Farlook Data method
  data, status_code, headers = api_instance.data_call_with_http_info(platform, method, request_body, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Hash&lt;String, Object&gt;
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->data_call_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **platform** | **String** | Platform identifier, e.g. twitter. |  |
| **method** | **String** | Method identifier, e.g. profile. |  |
| **request_body** | [**Hash&lt;String, Object&gt;**](Object.md) |  |  |
| **idempotency_key** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

**Hash&lt;String, Object&gt;**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## data_categories

> Hash&lt;String, Object&gt; data_categories(opts)

Read Data categories

List the categories visible to this key. Filter by category, platform or search text.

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
  category: 'category_example', # String | Catalog category.
  platform: 'platform_example', # String | Catalog platform.
  q: 'q_example', # String | Catalog q.
  limit: 56, # Integer | Catalog limit.
  cursor: 'cursor_example' # String | Catalog cursor.
}

begin
  # Read Data categories
  result = api_instance.data_categories(opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->data_categories: #{e}"
end
```

#### Using the data_categories_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Hash&lt;String, Object&gt;, Integer, Hash)> data_categories_with_http_info(opts)

```ruby
begin
  # Read Data categories
  data, status_code, headers = api_instance.data_categories_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Hash&lt;String, Object&gt;
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->data_categories_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **category** | **String** | Catalog category. | [optional] |
| **platform** | **String** | Catalog platform. | [optional] |
| **q** | **String** | Catalog q. | [optional] |
| **limit** | **Integer** | Catalog limit. | [optional] |
| **cursor** | **String** | Catalog cursor. | [optional] |

### Return type

**Hash&lt;String, Object&gt;**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## data_method

> Hash&lt;String, Object&gt; data_method(platform, method)

Read Data method

Inspect the input and output schemas, page price, limits and examples for one method.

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
platform = 'platform_example' # String | Platform identifier.
method = 'method_example' # String | Method identifier.

begin
  # Read Data method
  result = api_instance.data_method(platform, method)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->data_method: #{e}"
end
```

#### Using the data_method_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Hash&lt;String, Object&gt;, Integer, Hash)> data_method_with_http_info(platform, method)

```ruby
begin
  # Read Data method
  data, status_code, headers = api_instance.data_method_with_http_info(platform, method)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Hash&lt;String, Object&gt;
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->data_method_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **platform** | **String** | Platform identifier. |  |
| **method** | **String** | Method identifier. |  |

### Return type

**Hash&lt;String, Object&gt;**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## data_methods

> Hash&lt;String, Object&gt; data_methods(opts)

Read Data methods

Browse method IDs, prices and delivery status. Planned Social schemas may change before release and have no published price. Only verified entries are available.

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
  category: 'category_example', # String | Catalog category.
  platform: 'platform_example', # String | Catalog platform.
  q: 'q_example', # String | Catalog q.
  limit: 56, # Integer | Catalog limit.
  cursor: 'cursor_example' # String | Catalog cursor.
}

begin
  # Read Data methods
  result = api_instance.data_methods(opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->data_methods: #{e}"
end
```

#### Using the data_methods_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Hash&lt;String, Object&gt;, Integer, Hash)> data_methods_with_http_info(opts)

```ruby
begin
  # Read Data methods
  data, status_code, headers = api_instance.data_methods_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Hash&lt;String, Object&gt;
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->data_methods_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **category** | **String** | Catalog category. | [optional] |
| **platform** | **String** | Catalog platform. | [optional] |
| **q** | **String** | Catalog q. | [optional] |
| **limit** | **Integer** | Catalog limit. | [optional] |
| **cursor** | **String** | Catalog cursor. | [optional] |

### Return type

**Hash&lt;String, Object&gt;**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## data_platform

> Hash&lt;String, Object&gt; data_platform(platform)

Read Data platform

Look up a platform and its category identifiers. Use the platform filter to list its methods.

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
platform = 'platform_example' # String | Platform identifier.

begin
  # Read Data platform
  result = api_instance.data_platform(platform)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->data_platform: #{e}"
end
```

#### Using the data_platform_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Hash&lt;String, Object&gt;, Integer, Hash)> data_platform_with_http_info(platform)

```ruby
begin
  # Read Data platform
  data, status_code, headers = api_instance.data_platform_with_http_info(platform)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Hash&lt;String, Object&gt;
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->data_platform_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **platform** | **String** | Platform identifier. |  |

### Return type

**Hash&lt;String, Object&gt;**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## data_platforms

> Hash&lt;String, Object&gt; data_platforms(opts)

Read Data platforms

Find platforms by name or identifier.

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
  category: 'category_example', # String | Catalog category.
  platform: 'platform_example', # String | Catalog platform.
  q: 'q_example', # String | Catalog q.
  limit: 56, # Integer | Catalog limit.
  cursor: 'cursor_example' # String | Catalog cursor.
}

begin
  # Read Data platforms
  result = api_instance.data_platforms(opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->data_platforms: #{e}"
end
```

#### Using the data_platforms_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(Hash&lt;String, Object&gt;, Integer, Hash)> data_platforms_with_http_info(opts)

```ruby
begin
  # Read Data platforms
  data, status_code, headers = api_instance.data_platforms_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => Hash&lt;String, Object&gt;
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->data_platforms_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **category** | **String** | Catalog category. | [optional] |
| **platform** | **String** | Catalog platform. | [optional] |
| **q** | **String** | Catalog q. | [optional] |
| **limit** | **Integer** | Catalog limit. | [optional] |
| **cursor** | **String** | Catalog cursor. | [optional] |

### Return type

**Hash&lt;String, Object&gt;**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## extract

> <Extract200Response> extract(extract_request, opts)

Turn a page into readable content

Extracts a public page or supported document, including PDFs with a text layer. A configured renderer can retry dynamic pages. Optional schema requests structured JSON after extraction. Browser actions and OCR are unavailable. Set snapshotAsOf for archive-only extraction with optional summary and highlights. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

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


## get_monitor

> <GetMonitor200Response> get_monitor(id)

Inspect a monitor and its pages

Read the latest status, alert channels and discovered page schedules for a workspace monitor.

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
id = 'id_example' # String | Monitor ID returned by creation or listing.

begin
  # Inspect a monitor and its pages
  result = api_instance.get_monitor(id)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->get_monitor: #{e}"
end
```

#### Using the get_monitor_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetMonitor200Response>, Integer, Hash)> get_monitor_with_http_info(id)

```ruby
begin
  # Inspect a monitor and its pages
  data, status_code, headers = api_instance.get_monitor_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetMonitor200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->get_monitor_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Monitor ID returned by creation or listing. |  |

### Return type

[**GetMonitor200Response**](GetMonitor200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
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


## monitor_history

> <MonitorHistory200Response> monitor_history(id, opts)

Read change history and alert status

Read up to 50 changes per page from the last 365 days, newest first. Use next_before for older changes.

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
id = 'id_example' # String | Monitor ID returned by creation or listing.
opts = {
  before: 56 # Integer | Exclusive cursor from next_before.
}

begin
  # Read change history and alert status
  result = api_instance.monitor_history(id, opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->monitor_history: #{e}"
end
```

#### Using the monitor_history_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MonitorHistory200Response>, Integer, Hash)> monitor_history_with_http_info(id, opts)

```ruby
begin
  # Read change history and alert status
  data, status_code, headers = api_instance.monitor_history_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MonitorHistory200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->monitor_history_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Monitor ID returned by creation or listing. |  |
| **before** | **Integer** | Exclusive cursor from next_before. | [optional] |

### Return type

[**MonitorHistory200Response**](MonitorHistory200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## monitors

> <Monitors200Response> monitors

List workspace monitors

Read schedules and their latest check status, ordered by URL.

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
  # List workspace monitors
  result = api_instance.monitors
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->monitors: #{e}"
end
```

#### Using the monitors_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Monitors200Response>, Integer, Hash)> monitors_with_http_info

```ruby
begin
  # List workspace monitors
  data, status_code, headers = api_instance.monitors_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Monitors200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->monitors_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Monitors200Response**](Monitors200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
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

Searches for up to 10 source URLs in either mode, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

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


## rewind

> <Rewind200Response> rewind(rewind_request, opts)

Inspect page history

Read one archived URL with snapshotAsOf. For diff add compareAsOf and formats [\"diff\"]. For recent capture dates use formats [\"timeline\"] alone. Coverage is limited to the three latest eligible collections per cutoff. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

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
rewind_request = Farlook::RewindRequest.new({url: 'url_example'}) # RewindRequest |
opts = {
  idempotency_key: 'idempotency_key_example' # String | Use a unique key per logical operation and reuse it for retries with identical input.
}

begin
  # Inspect page history
  result = api_instance.rewind(rewind_request, opts)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->rewind: #{e}"
end
```

#### Using the rewind_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Rewind200Response>, Integer, Hash)> rewind_with_http_info(rewind_request, opts)

```ruby
begin
  # Inspect page history
  data, status_code, headers = api_instance.rewind_with_http_info(rewind_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Rewind200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->rewind_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **rewind_request** | [**RewindRequest**](RewindRequest.md) |  |  |
| **idempotency_key** | **String** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Rewind200Response**](Rewind200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## search

> <Search200Response> search(search_request, opts)

Find pages across the web

Returns up to 10 ranked search results and formatted excerpts. Basic and advanced use the same backend and price.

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


## stop_monitor

> <StopMonitor200Response> stop_monitor(id)

Stop a monitor and delete its history

Permanently delete the schedule, snapshots, history and pending notifications.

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
id = 'id_example' # String | Monitor ID returned by creation or listing.

begin
  # Stop a monitor and delete its history
  result = api_instance.stop_monitor(id)
  p result
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->stop_monitor: #{e}"
end
```

#### Using the stop_monitor_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<StopMonitor200Response>, Integer, Hash)> stop_monitor_with_http_info(id)

```ruby
begin
  # Stop a monitor and delete its history
  data, status_code, headers = api_instance.stop_monitor_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <StopMonitor200Response>
rescue Farlook::ApiError => e
  puts "Error when calling FarlookApi->stop_monitor_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Monitor ID returned by creation or listing. |  |

### Return type

[**StopMonitor200Response**](StopMonitor200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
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
