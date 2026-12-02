# Scalar Galaxy Dart API

Complete reference of every operation, grouped by resource. See [the README](./README.md) for usage and configuration.

## Contents

- [`Planets`](#planets)
  - [Get all planets](#get-all-planets)
  - [Create a planet](#create-a-planet)
  - [Get a planet](#get-a-planet)
  - [Update a planet](#update-a-planet)
  - [Delete a planet](#delete-a-planet)
  - [Upload an image to a planet](#upload-an-image-to-a-planet)
- [`CelestialBodies`](#celestialbodies)
  - [Create a celestial body](#create-a-celestial-body)
- [`Authentication`](#authentication)
  - [Create a user](#create-a-user)
  - [Get a token](#get-a-token)
  - [Get authenticated user](#get-authenticated-user)

## Setup

```dart
import 'package:scalar_galaxy/scalar_galaxy.dart';

final client = GalaxyClient.fromEnvironment();
```

## `Planets`

Everything about planets

### Get all planets

It's easy to say you know them all, but do you really? Retrieve all the planets and check whether you missed one.

| Direction | Type |
| --- | --- |
| Response | [`PlanetListResponse`](./lib/src/models/planets/planet_list_response.dart) |

```dart
final planetListResponse = await client.planets.list();
print(planetListResponse);
```

### Create a planet

Time to play god and create a new planet. What do you think? Ah, don't think too much. What could go wrong anyway?

| Direction | Type |
| --- | --- |
| Response | [`Planet`](./lib/src/models/planets/planet.dart) |

```dart
final planet = await client.planets.create(name: 'Mars');
print(planet);
```

### Get a planet

You'll better learn a little bit more about the planets. It might come in handy once space travel is available for everyone.

| Direction | Type |
| --- | --- |
| Response | [`Planet`](./lib/src/models/planets/planet.dart) |

```dart
final planet = await client.planets.retrieve(1);
print(planet);
```

### Update a planet

Sometimes you make mistakes, that's fine. No worries, you can update all planets.

| Direction | Type |
| --- | --- |
| Response | [`Planet`](./lib/src/models/planets/planet.dart) |

```dart
final planet = await client.planets.update(1, name: 'Mars');
print(planet);
```

### Delete a planet

This endpoint was used to delete planets. Unfortunately, that caused a lot of trouble for planets with life. So, this endpoint is now deprecated and should not be used anymore.

```dart
await client.planets.delete(1);
```

### Upload an image to a planet

Got a crazy good photo of a planet? Share it with the world!

| Direction | Type |
| --- | --- |
| Response | [`PlanetUploadImageResponse`](./lib/src/models/planets/planet_upload_image_response.dart) |

```dart
final planetUploadImageResponse = await client.planets.uploadImage(1);
print(planetUploadImageResponse);
```

## `CelestialBodies`

Celestial bodies are the planets and satellites in the Scalar Galaxy.

### Create a celestial body

Stars, moons, comets, the occasional rogue asteroid — if it glows or drifts through the void, you can add it here.

| Direction | Type |
| --- | --- |
| Response | [`CelestialBody`](./lib/src/models/celestial_bodies/celestial_body.dart) |

```dart
final celestialBody = await client.celestialBodies.create(
  CelestialBodyParam.planet(PlanetParam(name: 'Mars')),
);
print(celestialBody);
```

## `Authentication`

Some endpoints are public, but some require authentication. We provide all the required endpoints to create an account and authorize yourself.

### Create a user

Time to create a user account, eh?

| Direction | Type |
| --- | --- |
| Response | [`User`](./lib/src/models/authentication/user.dart) |

```dart
final user = await client.authentication.createUser(
  email: 'marc@scalar.com',
  password: 'i-love-scalar',
  name: 'Marc',
);
print(user);
```

### Get a token

Yeah, this is the boring security stuff. Just get your super secret token and move on.

| Direction | Type |
| --- | --- |
| Response | [`AuthenticationCreateTokenResponse`](./lib/src/models/authentication/authentication_create_token_response.dart) |

```dart
final authenticationCreateTokenResponse = await client.authentication
    .createToken(email: 'marc@scalar.com', password: 'i-love-scalar');
print(authenticationCreateTokenResponse);
```

### Get authenticated user

Find yourself they say. That's what you can do here.

| Direction | Type |
| --- | --- |
| Response | [`User`](./lib/src/models/authentication/user.dart) |

```dart
final user = await client.authentication.listMe();
print(user);
```
