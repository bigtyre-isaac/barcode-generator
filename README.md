# Barcode Generator

> This project is no longer in active development and is retained as an archived reference.

Barcode Generator is a small PHP web service that renders text as a PNG barcode. It accepts the data and barcode format as query parameters, with optional width and height values. It can return either the PNG directly or a base64-encoded text representation.

## Status

The project is **complete enough to demonstrate the barcode endpoint**, but it is not a maintained or production-ready service. There is no test suite, configuration documentation, or deployment automation.

Two obvious setup issues should be noted for any future use:

- The Docker setup maps host port `8112` to container port `8112`, while the `php:7.4-apache` image serves Apache on its default port `80`. The compose mapping should normally be `8112:80`.
- A clean checkout does not contain `vendor/`, and the Dockerfile does not install Composer dependencies. Composer packages must be installed with `composer install` inside `src/` before the PHP application can run.

## Running locally

The intended runtime is Docker with Docker Compose:

```sh
docker compose up --build
```

Because of the port and dependency issues above, these steps may require the Docker configuration and local dependencies to be corrected first. The application also requires PHP and the GD extension when running outside Docker.

For a manual PHP setup:

1. Install [Composer](https://getcomposer.org/) and run `composer install` in `src/`.
2. Start a server with `src/html` as the document root.
3. Ensure PHP GD support is enabled.

## Usage

```text
/?data=<value>&code=<encoding>&width=<pixels>&height=<pixels>
```

- `data` - required text or number to encode.
- `code` - required encoding name.
- `width` - optional bar width; `1` or omission lets the library calculate it.
- `height` - optional barcode height in pixels; defaults to `40`.
- `base64` - optional presence flag that returns base64 text instead of an image.

Example:

```text
/?data=123456789&code=CODE_128&width=2&height=60
```

Without required parameters, the endpoint returns HTTP `400` and usage text. An unsupported encoding also returns HTTP `400` with a list of accepted values.

Supported encoding names include `CODE_39`, `CODE_128` and its variants, standard/interleaved 2-of-5, EAN, UPC, MSI, POSTNET, PLANET, CODABAR, and several postal and pharmaceutical formats. The complete list is defined in `src/classes/Constants.php`.

## Implementation notes

- PHP entry point: `src/html/index.php`
- Dependency bootstrap: `src/bootstrap.php`
- Supported barcode definitions: `src/classes/Constants.php`
- Barcode library: `picqer/php-barcode-generator`
- Container runtime: PHP 7.4 with Apache and GD

The Dockerfile and Compose files are small, but were last built against older PHP and dependency tooling in 2021. The endpoint has no authentication or rate limiting and should not be exposed publicly without additional controls.
