# RabbitMQ & Messaging Infrastructure

## Purpose
In the Konsulin API architecture, RabbitMQ serves as the asynchronous message broker. It decouples the main API service from time-consuming or vulnerable operations, ensuring high availability and faster response times for client requests.

**Primary Use Cases:**
* **Email Notifications:** Queuing emails for patient registrations, appointment reminders, and password resets.
* **WhatsApp Messages:** Handling OTPs and notifications via the WhatsApp integration.
* **Background Workers:** Processing heavy tasks without blocking the HTTP request cycle.

## Local Development Setup
RabbitMQ is included in the standard Docker stack. No manual installation is required on your host machine.

To start the service:
```bash
docker-compose up -d rabbitmq-core-konsulin

```

### Connection Details
The configuration depends on where your code is running. Use the **Host Machine** details if you are running the app locally (via `go run`), and use the **Docker Container** details if the app is running inside a container.

| Parameter | Host Machine (Local Dev) | Docker Container (Production/Dev) |
| :--- | :--- | :--- |
| **Hostname** | `localhost` | `rabbitmq-core-konsulin` |
| **AMQP Port** | `5672` | `5672` |
| **UI Port** | `15672` | `15672` |
| **Username** | `guest` | `guest` |
| **Password** | `password` | `password` |

### Environment Configuration
For local development, your `.env` file should have the configurations as such (these match the defaults in `.env.example`):

```properties
RABBITMQ_HOST=localhost
RABBITMQ_PORT=5672
RABBITMQ_USERNAME=guest
RABBITMQ_PASSWORD=password
```

## Management Console
The local development stack uses the `rabbitmq:management` image, which provides a web-based dashboard for monitoring queues, exchanges, and consumers.

**Access Instructions:**
1.  Ensure the container is running: `docker-compose ps`
2.  Open your browser to: [http://localhost:15672](http://localhost:15672)
3.  **Login Credentials:**
    * **User:** `guest`
    * **Password:** `password`

Use this dashboard to manually purge queues or inspect message payloads during debugging.

## Troubleshooting & Networking

### "Connection Refused" inside Docker?
If you are adding a new microservice or worker that runs **inside** Docker, you cannot connect to `localhost`. You must use the internal service name.

* **Wrong:** `amqp://guest:password@localhost:5672/`
* **Correct:** `amqp://guest:password@rabbitmq-core-konsulin:5672/`
