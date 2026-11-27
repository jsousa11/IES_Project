# Easy Farming

Web app where people register their plants and crops and get notifications to help look after them. Group project at the University of Aveiro.

![Dashboard](docs/dashboard.jpg)
![Home page](docs/home.png)

## What it does

- Each user keeps a list of their plants and gets notifications about them.
- Upload a photo of a plant to see its description, characteristics and whether it is safe for pets.
- A forum with questions and answers about plant care.
- A small generator service sends weather data from IPMA (the Portuguese weather service) and forum activity through RabbitMQ, so the app always has fresh data to show.

## Built with

| Part | Built with |
|---|---|
| `easyfarming` (web app and REST API) | Java, Spring Boot, Spring Data JPA, Thymeleaf |
| `generator` | Python, RabbitMQ (pika) |
| Database | MySQL |
| Everything together | Docker Compose |

## Run it locally

You need Docker, Java 17 and Maven.

```bash
# 1. build the Spring Boot app
cd easyfarming
mvn clean package -DskipTests
cd ..

# 2. start MySQL, RabbitMQ, the app and the generator
docker compose up --build
```

Open http://localhost:8090. To try it, log in as `pedro@email.com` / `the_farmer123` or `ana@email.com` / `aninha123`. The `images` folder has plant photos you can use to test the upload.

To start again with an empty database: `docker compose down -v`.

## Team

| Name | Role |
|---|---|
| João Sousa | DevOps |
| Catarina Marques | Architect |
| Vânia Morais | Team Manager |

Everyone was also a developer and product owner.
