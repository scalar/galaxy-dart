# Scalar Galaxy

This library provides convenient access to the Scalar Galaxy REST API from Dart.

The full API of this library can be found in [api.md](./api.md).

<br />

## Contents

- [Installation](#installation)
- [Usage](#usage)
- [API Reference](./api.md)
- [Authentication](#authentication)
- [Errors](#errors)
- [Client Options](#client-options)
- [Request Options](#request-options)
- [Retries and Timeouts](#retries-and-timeouts)
- [Helpers](#helpers)
- [Logging](#logging)
- [Requirements](#requirements)
- [Sending null](#sending-null)
- [Unions](#unions)

<br />

## Installation

```sh
dart pub add scalar_galaxy
flutter pub add scalar_galaxy
```

<br />

## Usage

```dart
import 'package:scalar_galaxy/scalar_galaxy.dart';

Future<void> main() async {
  final client = GalaxyClient.fromEnvironment();

  final planetListResponse = await client.planets.list();
  print(planetListResponse);

  client.close();
}
```

The examples in the following sections assume a `client` configured as shown above.

See the [API reference](./api.md) for every available operation.

<br />

## Authentication

Pass credentials to the `GalaxyClient` constructor, or let `GalaxyClient.fromEnvironment()` read them from the environment variables below:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `bearerAuth` | `String?` | - | JWT Bearer token authentication. `fromEnvironment()` reads `BEARER_AUTH`. |
| `basicAuthUsername` | `String?` | - | The username for HTTP Basic authentication. `fromEnvironment()` reads `BASIC_AUTH_USERNAME`. |
| `basicAuthPassword` | `String?` | - | The password for HTTP Basic authentication. `fromEnvironment()` reads `BASIC_AUTH_PASSWORD`. |
| `apiKeyHeader` | `String?` | - | API key request header. `fromEnvironment()` reads `API_KEY_HEADER`. |
| `apiKeyQuery` | `String?` | - | API key query parameter. `fromEnvironment()` reads `API_KEY_QUERY`. |
| `apiKeyCookie` | `String?` | - | API key browser cookie. `fromEnvironment()` reads `API_KEY_COOKIE`. |
| `oAuth2` | `String?` | - | OAuth 2.0 authentication. `fromEnvironment()` reads `SCALAR_O_AUTH2`. |
| `openIdConnect` | `String?` | - | OpenID Connect Authentication. `fromEnvironment()` reads `SCALAR_OPEN_ID_CONNECT`. |

Declared schemes:

- `bearerAuth` bearer token
- `basicAuth` basic authentication
- `apiKeyHeader` API key in header `X-API-Key`
- `apiKeyQuery` API key in query `api_key`
- `apiKeyCookie` API key in cookie `api_key`
- `oAuth2` OAuth2/OpenID Connect
- `openIdConnect` OAuth2/OpenID Connect

<br />

## Errors

Every exception the SDK throws extends `GalaxyException`. A response outside the 2xx range throws an `ApiException` subclass for its status — `BadRequestException` (400), `AuthenticationException` (401), `PermissionDeniedException` (403), `NotFoundException` (404), `ConflictException` (409), `UnprocessableEntityException` (422), `RateLimitException` (429), `InternalServerException` (5xx) or `UnexpectedStatusException` — carrying the status code, the headers, the body and the request ID. A request that got no response throws `ApiConnectionException`, or `ApiTimeoutException` when an attempt timed out, once its retries are spent. A response body that does not match the documented shape throws `ApiResponseValidationException`, carrying the body and, when a response body does not decode, the response's status code, headers and request ID. A response that omits a required field still decodes: reading that field's getter throws `ApiResponseValidationException`, carrying the model's JSON as its body. A request the configured credentials do not cover throws `MissingCredentialsException` before anything is sent. A later release may add an exception, so a `switch` over `GalaxyException` or `ApiException` needs a default case. `GalaxyClient.fromEnvironment()` throws a `StateError` when a required value is neither passed nor set in the environment: a configuration error, not a failed request.

```dart
try {
  final planetListResponse = await client.planets.list();
  print(planetListResponse);
} on NotFoundException {
  print('Not found');
} on ApiException catch (error) {
  print('${error.statusCode} (request ${error.requestId}): ${error.body}');
} on ApiConnectionException catch (error) {
  print('No response: ${error.message}');
}
```

Documented error statuses: `400`, `401`, `403`, `404`, `409`, `422`, `429`.

<br />

## Client Options

Configure the generated client by setting any of these options when you create it.

```dart
final client = GalaxyClient.fromEnvironment(
  timeout: const Duration(seconds: 20),
  maxRetries: 4,
);
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `webhookSecret` | `String?` | - | The secret webhook deliveries are signed with, which webhook helpers verify against. `fromEnvironment()` reads `SCALAR_WEBHOOK_SECRET`. |
| `baseUrl` | `String` | `'https://galaxy.scalar.com'` | Where requests are sent. `fromEnvironment()` reads `SCALAR_BASE_URL`. |
| `timeout` | `Duration` | `Duration(minutes: 1)` | How long each attempt may take before it is abandoned and, if retries remain, retried. |
| `maxRetries` | `int` | `2` | Retries after a failed attempt: a lost connection, a timeout, or a 408, 409, 429 or 5xx status. |
| `defaultHeaders` | `Map<String, String?>` | - | Headers sent with every request. A `null` value removes that header from the SDK's own and configured headers and keeps a configured credential out of it; a header the operation or the call sets still goes. A `null` for `Cookie` also keeps a cookie credential off the request, but does not count as opting out of one: an operation that needs a cookie credential the client has not configured still throws `MissingCredentialsException`. `fromEnvironment()` adds the `Name: value` lines of `SCALAR_CUSTOM_HEADERS` beneath them. |
| `defaultQuery` | `Map<String, String>` | - | Query parameters sent with every request. |
| `logLevel` | `LogLevel` | `LogLevel.off` | How much the client logs through `dart:developer`. `fromEnvironment()` reads `SCALAR_LOG`, which takes `off`, `error`, `warn`, `info` or `debug`; any other value logs nothing. |
| `connection` | `ConnectionOptions?` | - | The proxy (`findProxy`) and TLS certificates (PEM `trustedCertificates`, a client `certificateChain` and `privateKey`) the client connects with on the Dart VM and in Flutter. The client builds its own `dart:io` `http.Client` from them when you pass no `httpClient`, in place of one installed with `runWithClient` (such as `cupertino_http` or `cronet_http`), so pass such a client as `httpClient` to keep it for the API's calls. Requests to a host the client was never configured for, such as a pre-signed upload, always use them, never `httpClient` and with none of the client's credentials or headers. `findProxy` sees only the URL's scheme, host and port, and runs synchronously while each connection opens, so it must return quickly: the client's `timeout` cannot interrupt it. Ignored on the web. |
| `httpClient` | `http.Client?` | - | The `package:http` client requests go through, such as a platform client or a `MockClient` in tests. |

### Environment variables

The `GalaxyClient` constructor reads nothing from the environment. `GalaxyClient.fromEnvironment()` reads each variable named above for any argument you leave out; an argument you pass always wins. Web apps have no process environment, so there only the arguments apply.

<br />

## Request Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `headers` | `Map<String, String?>` | - | Headers sent with this request, winning over every other source; a `null` value removes a header. |
| `query` | `Map<String, Object?>` | - | Query parameters sent with this request, winning over the operation’s own of the same name. |
| `extraBody` | `Map<String, Object?>` | - | Properties merged into a JSON object body, or added as form or multipart fields. |
| `timeout` | `Duration?` | - | Replaces the client’s timeout for each attempt. |
| `maxRetries` | `int?` | - | Replaces the client’s retry limit. |
| `idempotencyKey` | `String?` | - | The idempotency key sent, unchanged on every retry, when the API takes one. |

<br />

## Retries and Timeouts

Generated clients support request timeouts and retry temporary failures such as network errors, 408, 409, 429, and 5xx responses. Retry delays honor `Retry-After` headers when present. Tune the retry and timeout client options shown above, or override them per request.

<br />

## Helpers

- Every resource that sends requests has a `withRawResponse` view whose methods return an `ApiResponse` carrying the `statusCode`, the `headers`, the `requestId` and the decoded `data`.
- Upload a file with `UploadFile.fromBytes`, `UploadFile.fromStream` or, on the VM and in Flutter, `await UploadFile.fromPath(path)`.
- Pass a `MockClient` from `package:http/testing.dart` as `httpClient` to test code that uses `GalaxyClient` without a network.
- Models are immutable, with value equality, `copyWith`, and `toJson`; fields the API adds later are kept in `additionalProperties`, and enum values it adds later still decode, with `isKnown` false.

<br />

## Logging

- Pass `logLevel: LogLevel.info` (or set `SCALAR_LOG=info`) to log each request and response line through `dart:developer`; `LogLevel.debug` adds headers and bodies with credentials redacted, `LogLevel.warn` logs retried attempts and failed requests, and `LogLevel.error` logs failed requests only.

<br />

## Requirements

- Dart 3.8 or later, or Flutter 3.32 or later.
- Runs on the Dart VM, in Flutter apps (Android, iOS, macOS, Windows, Linux) and on the web. On the web, integers above 2^53 lose precision, and `fromEnvironment()` reads no environment.
- If a model name clashes with a Flutter, `dart:io` or other package's type, import this package with a prefix (`import 'package:scalar_galaxy/scalar_galaxy.dart' as scalar_galaxy;`) or `hide` the other name.

<br />

## Sending null

An optional argument is nullable, and passing `null` — or leaving the argument out — leaves the field out of the request, even where the API accepts `null` for it. To send an explicit JSON `null`, such as to clear a field, name the field by its JSON name in `RequestOptions.extraBody`, which is merged into the request body last:

```dart
final planet = await client.planets.update(
  1,
  name: 'Mars',
  requestOptions: const RequestOptions(extraBody: {'description': null}),
);
print(planet);
```

<br />

## Unions

A union is a `sealed class`, so a `switch` over its variants is exhaustive and needs no default case. Every union has an `…Unknown` variant, which a value of a shape this version of the SDK does not recognize decodes as, so a new kind of value does not fail a call. A union with a single variant is typed as that variant instead, so it has no `…Unknown` fallback. A release that adds a variant or a webhook event is a breaking change for an exhaustive `switch` over that union, which is a compile error until it handles the new case.

Powered by Scalar.
