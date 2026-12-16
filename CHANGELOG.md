# Changelog

## 2026-12-16

### 🔧 Changed

- Updated the README to announce the upcoming consolidation of the Apps SDK and Connect API starter kits.

## 2026-12-09

### 🔧 Changed

- Updated the OpenAPI spec and generated TypeScript client to match the latest REST API - minor updates to generated docblocks.
- Updated the TypeScript configuration of the demos to ES2021, in line with the browsers Canva supports and Node.js 22 and later.

## 2026-12-02

### 🔧 Changed

- Updated the OpenAPI spec and generated TypeScript client to match the latest REST API, adding the preview design review APIs, image editing to image generation, and service app support to image transformations.

## 2026-11-25

### 🔧 Changed

- Updated the OpenAPI spec and generated TypeScript client to match the latest REST API, adding image transformation idempotency keys and image generation model expiry notices.

### 📦 Dependencies

- Upgraded `nodemon` from `3.0.1` to `3.1.14`.
- Upgraded `react` from `^19.2.7` to `^19.3.0`.
- Upgraded `react-dom` from `^19.2.7` to `^19.3.0`.

## 2026-11-18

### 🔧 Changed

- Updated `@hey-api/openapi-ts` to `v0.99.0` and regenerated the TypeScript client.
- Updated the OpenAPI spec and generated TypeScript client to match the latest REST API.

## 2026-11-11

### 🔧 Changed

- Updated the OpenAPI spec and generated TypeScript client to match the latest REST API, adding support for service apps, which act on behalf of the app itself rather than a Canva user. For more information, see [Authentication](https://www.canva.dev/docs/apps/rest-apis/authentication/).

## 2026-11-09

### 🔧 Changed

- Upgraded the ecommerce_shop, realty, print and playground demos to MUI v7 and migrated their `Grid` layouts to the v7 `size` API:

```text
@mui/x-charts                             8.28.2   ->   8.29.3
@mui/material                             5.18.0   ->   7.3.11
@mui/icons-material                       5.18.0   ->   7.3.11
```

- Updated the OpenAPI spec and generated TypeScript client to match the latest REST API - added more landscape and portrait aspect ratio options for image generation and the `402` credit quota error.
- Dependencies audit bringing modules up to date:

```text
@swc/core                                1.16.20   ->   1.16.21
@typescript-eslint/eslint-plugin          8.72.0   ->   8.72.1
@typescript-eslint/parser                 8.72.0   ->   8.72.1
typescript-eslint                         8.72.0   ->   8.72.1
react-router-dom                          7.18.4   ->   7.18.5
postcss                                   8.5.31   ->   8.5.32
axios                                     1.20.0   ->   1.21.0
```

### 🐞 Fixed

- Corrected an instance of @types/jest being a dependency instead of a devDependency

## 2026-10-28

### 🔧 Changed

- Updated the OpenAPI spec and generated TypeScript client to match the latest REST API, including the `craft_v1_2k` image generation model and the `image_generation` capability.
- Dependencies audit bringing modules up to date:

```text
@eslint/js                                9.34.0   ->   9.39.5
@fontsource/fraunces                       5.2.9   ->   5.3.0
@fontsource/inter                          5.2.8   ->   5.3.0
@fontsource/open-sans                      5.2.7   ->   5.3.0
@fontsource/roboto                         5.2.6   ->   5.3.0
@mui/x-charts                             8.14.0   ->   8.28.2
@swc/core                                 1.15.1   ->   1.16.20
@types/cookie-parser                       1.4.9   ->   1.4.10
@types/multer                              2.0.0   ->   2.3.0
@types/node                             22.19.17   ->   22.20.5
@types/react                              19.2.2   ->   19.3.0
@types/react-dom                          19.2.1   ->   19.3.0
@types/yargs                             17.0.33   ->   17.0.35
@typescript-eslint/eslint-plugin          8.41.0   ->   8.72.0
@typescript-eslint/parser                 8.41.0   ->   8.72.0
body-parser                               1.20.8   ->   1.20.9
canvas-confetti                            1.9.3   ->   1.9.4
cors                                       2.8.5   ->   2.8.6
css-loader                                 7.1.4   ->   7.1.5
cssnano                                    7.1.1   ->   7.1.9
dotenv                                    16.6.0   ->   16.6.1
eslint                                    9.34.0   ->   9.39.5
html-webpack-plugin                        5.6.7   ->   5.6.8
jest                                      30.2.0   ->   30.5.2
multer                                     2.4.0   ->   2.5.0
postcss                                   8.5.26   ->   8.5.31
postcss-loader                             8.1.1   ->   8.2.1
prettier                                   3.6.2   ->   3.9.10
pug                                        3.0.3   ->   3.0.4
react-router-dom                          7.18.2   ->   7.18.4
terser-webpack-plugin                      5.4.0   ->   5.6.1
ts-loader                                  9.5.4   ->   9.6.2
tsx                                       4.22.4   ->   4.23.15
typescript                                 5.9.2   ->   5.9.3
typescript-eslint                         8.57.1   ->   8.72.0
webpack                                  5.105.2   ->   5.112.2
webpack-dev-server                         5.2.6   ->   5.2.7
```

## 2026-10-21

### 🔧 Changed

- Updated the OpenAPI spec and generated TypeScript client to match the latest REST API.

### 🛡️ Security

- Dependencies audit bringing modules up to date:

```text
axios                                     1.18.0   ->   1.20.0
body-parser                               1.20.6   ->   1.20.8
express                                   4.22.2   ->   4.22.3
multer                                     2.3.0   ->   2.4.0
```

## 2026-10-14

### 🔧 Changed

- Updated the OpenAPI spec and generated TypeScript client to match the latest REST API.

## 2026-09-30

### 🔧 Changed

- Updated setup instructions for the three Connect API demos to create an app and enable the REST APIs, following the unification of Integrations under Apps in the Developer Portal.

## 2026-09-23

### 🔧 Changed

- Updated the Nourish demo developer notes to say brand templates and the Autofill API are available on Canva Pro, Canva Teams, and Canva Enterprise, instead of Enterprise only.

### 🛡️ Security

- Dependencies audit bringing modules up to date:

```text
multer                                     2.2.0   ->   2.3.0
```

## 2026-09-02

### 🛡️ Security

- Dependencies audit bringing modules up to date:

```text
body-parser                               1.20.5   ->   1.20.6
postcss                                   8.5.23   ->   8.5.26
```

## 2026-08-26

### 🐞 Fixed

- Fixed `npm run build` failing in a demo's frontend when run in isolation.

## 2026-08-19

### 🔧 Changed

- Replaced ts-node with tsx for demo scripts, and esbuild-register for webpack/nodemon.
- Replaced ts-jest with @swc/jest as the Jest transformer.
- Upgraded `css-loader` to `7.1.4`.

### 🛡️ Security

- Dependencies audit bringing modules up to date:

```text
react-router-dom                          7.18.1   ->   7.18.2
```

## 2026-07-30

### 🧰 Added

- Added `npm run openapi:download` to download the latest public Connect API OpenAPI description.

### 🔧 Changed

- Improved the visual design of the ecommerce_shop demo.
- Improved the visual design of the realty demo.
- Renamed `npm run generate` to `npm run openapi:generate`.
- Updated the ecommerce_shop and realty demos to set the `type` field when creating a design autofill job.

### 🛡️ Security

- Dependencies audit bringing modules up to date:

```text
multer                                     2.1.1   ->   2.2.0
postcss                                   8.5.16   ->   8.5.23
webpack-dev-server                         5.2.5   ->   5.2.6
react-router-dom                          7.17.0   ->   7.18.1
@hey-api/openapi-ts                       0.97.0   ->   0.97.3
```

## 2026-07-16

### 🔧 Changed

- Upgraded `react` & `react-dom` to `19.2.7`.

### 🐞 Fixed

- Fixed the `*.svg` type declaration to match the webpack configuration, and added a `*.svg?react` module declaration for importing SVGs as React components.

## 2026-06-18

### 🔧 Changed

- Enabled `isolatedModules` in TypeScript configs across all demo projects.

## 2026-05-07

### 🔧 Changed

- Upgraded GitHub Actions workflows to use `actions/checkout` and `actions/setup-node` v6.
- Upgraded `axios` to `1.15.2` and `@hey-api/openapi-ts` to `0.97.0`.
- Refreshed `openapi/spec.yml` to be based on the latest Connect API and regenerated the TypeScript client.

## 2026-04-23

### 🗑️ Removed

- Dropped support for Node.js 20. The minimum supported version is now Node.js 22.

## 2026-03-26

### 🔧 Changed

- Updated the `.nvmrc` to recommend Node.js lts/krypton (v24) and all `@types/node` dependencies to `24.12.0`.

### 🐞 Fixed

- Fixed OAuth token exchange in the demos failing with `bad_request_body`. The `bodySerializer` override passed to `OauthService.exchangeAccessToken` and `OauthService.revokeTokens` was calling `.toString()` on a plain object, producing `"[object Object]"` as the request body. The SDK already applies the correct `urlSearchParamsBodySerializer` to these endpoints, so the manual overrides have been removed.

## 2026-03-19

### 🔧 Changed

- Upgraded `@hey-api/openapi-ts` to `0.85.2` and regenerated the Connect SDK. The demos now import from `@canva/connect-api-ts/client` instead of `@hey-api/client-fetch`.
- Dependencies audit bringing modules up to date:

```text
@types/jest                              29.5.14   ->   30.0.0
axios                                     1.12.2   ->   1.13.6
jest                                      29.7.0   ->   30.2.0
jest-environment-jsdom                    29.7.0   ->   30.2.0
multer                                     2.0.2   ->   2.1.1
terser-webpack-plugin                     5.3.14   ->   5.4.0
```

## 2026-02-27

### 🔧 Changed

- Refreshed the OpenAPI yml spec `openapi/spec.yml` to be based on the latest Connect API

## 2026-01-15

### 🔧 Changed

- Dependencies audit bringing modules up to date:

```text
react-router-dom                               7.8.2   ->   7.12.0
```

## 2026-01-08

### 🔧 Changed

- Upgraded `react` and `react-dom` to `19.2.3`.

## 2025-12-11

### 🔧 Changed

- Updated `react` and `react-dom` to `19.2.1`.

## 2025-12-08

### 🔧 Changed

- Updated `express`, `js-yaml` and `node-forge` dev/transitive dependencies

### 🗑️ Removed

- Removed the `eslint-plugin-unicorn` dev dependency as it was unused

## 2025-11-20

### 🐞 Fixed

- Removed incorrect `node_modules/@types/` include from tsconfig.json.

## 2025-11-13

### 🔧 Changed

- Update brand template ID migration warning message

## 2025-10-16

### 🔧 Changed

- Updated react and react-dom to v19
- Updated React to 19.2.0.

### 🐞 Fixed

- Updated `react` dependencies to use ^ (compatible with) to reduce the impact of `@canva package` updates with react peer dependencies.

## 2025-09-04

### 🔧 Changed

- Updated TypeScript to version 5.9.2
- Updated dependencies across all demos
- Refreshed the OpenAPI yml spec `openapi/spec.yml` to be based on the latest Connect API

### 🐞 Fixed

- Fixed bug in `demos/realty`: Updated field mapping validation logic to only check for fields that are present in the template being created.
- Fixed compatibility issues with TypeScript 5.9.2 in crypto.ts files

## 2025-07-23

### 🔧 Changed

- Updated the logo to match our Brix&Hart mock brand in `demos/realty`.
- Updated dependencies across all demos

## 2025-07-07

### 🧰 Added

- Added a new real estate integration demo in `demos/realty`.

### 🐞 Fixed

- Several typos in the documentation.

### 🔧 Changed

- Upgraded `webpack-dev-server` to version `5.2.2` from `5.2.0`.
- Updated Brand Template selector components to display Brand Templates download link more prominently.

### 🗑️ Removed

- Removed the `--ngrok` flag which is not required, but could potentially cause issues if certain environment variables are set.

## 2025-05-15

### 🐞 Fixed

- Updated stale getting started docs link.
- Removed duplicate config files with API base URLs, making the environment variables in `.env` the source of truth.

### 🔧 Changed

- Refreshed the OpenAPI yml spec `openapi/spec.yml` to be based on the latest Connect API design.
- Patch and minor version changes to package dependencies in the `ecommerce_shop` and `playground` demos.
- Moved `webpack.config.cjs` to `webpack.config.ts` for type checking.
- Updated file name casing to be consistent, and added an eslint rule to enforce this
- Updated `eslint`, `eslint-plugin-unicorn`, and `typescript-eslint`.

## 2024-12-19

### 🔧 Changed

- Both demo projects now take advantage of the CORS support for the Connect API and make most requests directly from the frontend code
- Updated HeyAPI to version 0.5, and TypeScript to version 5.5
- Dependencies are now pinned to exact versions to reduce accidental incompatibilities
- Refreshed the OpenAPI yml spec `openapi/spec.yml` to be based on the latest Connect API design

## 2024-09-23

### 🔧 Changed

- Refreshed the OpenAPI yml spec `openapi/spec.yml` to be based on the latest Connect API design.

## 2024-09-11

### 🔧 Changed

- Refreshed the OpenAPI yml spec `openapi/spec.yml` to be based on the latest Connect API design.
- `ecommerce_demo`:
  - Added commands to easily reset products in the database to help with testing

## 2024-08-19

### 🧰 Added

- Added a `playground` demo to demonstrate a simple auth-configured starting point to experiment with the Connect APIs.
- Added the `return-navigation` flow to the `ecommerce_shop` demo. For more information around the Return Navigation flow refer to the [Canva Developers Guide](https://www.canva.dev/docs/connect/return-navigation-guide/).

### 🔧 Changed

- Refreshed the OpenAPI yml spec `openapi/spec.yml` to be based on the latest Connect API design.
- Changed the ecommerce_shop demo `.env` template format to now include `BASE_CANVA_CONNECT_AUTH_URL`. Older clones of this repo may encounter issues if the below line is not added to their `demos/ecommerce_shop/.env` file:

  ```text
  BASE_CANVA_CONNECT_AUTH_URL=https://www.canva.com/api
  ```

## 2024-06-17

Initial public release
