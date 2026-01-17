# Environment Variables

This project uses a "Sensible Defaults" approach. You'll only need to configure sensitive variables or those specific to your environment.

## Required Variables (Sensitive)
These variables **must** be set in your `.env` file. The application will fail to start without them.

| Variable | Description | Example |
| :--- | :--- | :--- |
| `APP_JWT_SECRET` | Secret key for signing JWT tokens, which is set to be at least 32-character long. This can be omitted for local development purpose. | `6r7OLzkYTaRzgP@...` |
| `JWT_HOOK_KEY` | Private EC key for signing outgoing webhooks. This key authenticates requests sent to Konsulin's webhook service. You may request the key to access Konsulin's staging webhook service *only if* such service is required to test the feature you're implementing locally. | `-----BEGIN EC PRIVATE KEY...` |
| `SUPERADMIN_API_KEY` | Static key for partially bypassing RBAC (System Admin). This key only allows access for specific FHIR resources only. | `some-secure-password` |
| `REDIS_PASSWORD` | Redis Authentication Password, as configured in the `docker-compose.yml`. | `password` |
| `RABBITMQ_USERNAME` | RabbitMQ Username, as configured in the `docker-compose.yml`. | `guest` |
| `RABBITMQ_PASSWORD` | RabbitMQ Password, as configured in the `docker-compose.yml`. | `password` |
| `APP_PAYMENT_GATEWAY_USERNAME` | OY! Indonesia Username. | `harman` |
| `APP_PAYMENT_GATEWAY_API_KEY` | OY! Indonesia API Key. | `777672e2-...` |
| `APP_PAYMENT_GATEWAY_BASE_URL` | OY! API URL (Staging vs Prod). | `https://URL HERE/api/..` |
| `APP_XENDIT_API_KEY` | Xendit API Key. Kindly register to Xendit to acquire this key. | `xnd_...` |
| `APP_KONSULIN_BANK_ACCOUNT_NUMBER`| Corporate bank account for manual transfers. This is only required for production; you may put any digits as a placeholder. | `1234567890` |
| `APP_KONSULIN_FINANCE_EMAIL` | Email address for finance notifications. This is only required for production; you may put any email address as a placeholder. | `finance@somewhere.com` |
| `APP_SUPERTOKEN_KONSULIN_DASHBOARD_ADMIN_EMAIL` | Admin email for the SuperTokens dashboard. This is only required for production; you may put any email address as a placeholder. | `admin@somewhere.com` |
| `SUPERTOKEN_API_KEY` | SuperTokens Core API Key (Min 20 chars; alphanumeric, -, =). | `p1r2i3g4-o5r6-i7a8-n9n0` |

## Optional Variables (Defaults Provided)
These variables have hardcoded defaults in `config.go`. You can override them in `.env` if you need to change ports, limits, or pricing.

### Core Application
| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `APP_ENV` | `local` | Environment name (local, staging, prod). |
| `APP_PORT` | `3200` | HTTP port for the API Gateway. |
| `APP_TIMEZONE` | `Asia/Jakarta` | Timezone for logging and schedules. |
| `APP_VERSION` | `v1` | API version string. |

### Infrastructure Drivers
| Variable | Default | Description |
| :--- | :--- | :--- |
| `REDIS_HOST` | `localhost` | Redis server hostname. |
| `REDIS_PORT` | `6379` | Redis server port. |
| `RABBITMQ_HOST` | `localhost` | RabbitMQ server hostname. |
| `RABBITMQ_PORT` | `5672` | RabbitMQ AMQP port. |
| `APP_FHIR_BASE_URL` | `http://localhost:8080/fhir/` | URL for the Blaze FHIR server. |
| `SUPERTOKEN_CONNECTION_URI` | `http://localhost:3567` | URL for the SuperTokens Core service. |

### Webhooks
| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `HOOK_SYNC_SERVICE_NAMES` | `analyze` | CSV list of services processed synchronously. |

### Business Logic & Pricing
| Variable | Default (IDR) | Service |
| :--- | :--- | :--- |
| `BASE_PRICE_ANALYZE` | `5000` | Price for 'analyze' service. |
| `BASE_PRICE_REPORT` | `20000` | Price for 'report' service. |
| `BASE_PRICE_ACCESS_DATASET`| `100000` | Price for 'access-dataset'. |

### Limits
* **Max Requests:** `20` (Variable: `APP_MAX_REQUESTS`)
* **Body Limit:** `30` MB (Variable: `APP_REQUEST_BODY_LIMIT_IN_MEGABYTE`)
* **Payment Expiry:** `60` min (Variable: `APP_PAYMENT_EXPIRED_TIME_IN_MINUTES`)