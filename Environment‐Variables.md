# Environment Variables

This project uses a "Sensible Defaults" approach. You'll only need to configure sensitive variables or those specific to your environment.

## Required Variables (Sensitive)
These variables **must** be set in your `.env` file.

| Variable | Description | Example |
| :--- | :--- | :--- |
| `APP_JWT_SECRET` | Secret key for signing JWT tokens. | `5r9OLzkYTaRzgP@...` |
| `JWT_HOOK_KEY` | Private EC key for signing outgoing webhooks. | `-----BEGIN EC PRIVATE KEY...` |
| `SUPERADMIN_API_KEY` | Static key for bypassing RBAC (System Admin). | `some-secure-password` |
| `APP_PAYMENT_GATEWAY_USERNAME` | OY! Indonesia Username. | `harman` |
| `APP_PAYMENT_GATEWAY_API_KEY` | OY! Indonesia API Key. | `777672e2-...` |
| `APP_XENDIT_API_KEY` | Xendit API Key. | `xnd_...` |

## Optional Variables (Defaults Provided)
These variables have hardcoded defaults in `config.go`, but we could override them in `.env` only if we absolutely needed to.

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
| `MINIO_HOST` | `localhost` | Minio Object Storage hostname. |
| `APP_FHIR_BASE_URL` | `http://localhost:8080/fhir/` | URL for the Blaze FHIR server. |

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