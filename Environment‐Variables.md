# Environment Variables

This project uses a "Sensible Defaults" approach. You'll only need to configure sensitive variables or those specific to your environment.

## Required Variables (Sensitive)
These variables **must** be set in your `.env` file. The application will fail to start without them.

| Variable | Description | Example |
| :--- | :--- | :--- |
| `APP_JWT_SECRET` | Secret key for signing JWT tokens. | `6r7OLzkYTaRzgP@...` |
| `JWT_HOOK_KEY` | Private EC key for signing outgoing webhooks. | `-----BEGIN EC PRIVATE KEY...` |
| `SUPERADMIN_API_KEY` | Static key for bypassing RBAC (System Admin). | `some-secure-password` |
| `APP_PAYMENT_GATEWAY_USERNAME` | OY! Indonesia Username. | `harman` |
| `APP_PAYMENT_GATEWAY_API_KEY` | OY! Indonesia API Key. | `777672e2-...` |
| `APP_XENDIT_API_KEY` | Xendit API Key. | `xnd_...` |
| `MINIO_USERNAME` | MinIO Access Key / Username. | `minioUserHarman` |
| `MINIO_PASSWORD` | MinIO Secret Key / Password. | `QqSZEmT9...` |
| `RABBITMQ_USERNAME` | RabbitMQ Username. | `guest` |
| `RABBITMQ_PASSWORD` | RabbitMQ Password. | `password` |
| `REDIS_PASSWORD` | Redis Authentication Password. | `password` |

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
| `REDIS_PASSWORD` | `redispass` | Redis auth password. |
| `RABBITMQ_HOST` | `localhost` | RabbitMQ server hostname. |
| `RABBITMQ_PORT` | `5672` | RabbitMQ AMQP port. |
| `MINIO_HOST` | `localhost` | Minio Object Storage hostname. |
| `MINIO_PORT` | `9000` | Minio API port. |
| `APP_FHIR_BASE_URL` | `http://localhost:8080/fhir/` | URL for the Blaze FHIR server. |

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