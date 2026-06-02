# Kafka IPL Demo

Demo and learning project for running Apache Kafka with Node.js. It uses the official Apache Kafka Docker image in KRaft mode and a KafkaJS producer/consumer setup that streams two IPL matches in parallel.

## What This Project Shows

- Apache Kafka using the official `apache/kafka:4.1.0` Docker image
- KRaft mode, so no ZooKeeper is required
- A single Kafka node acting as both broker and controller
- One topic, `match-events`, with 2 partitions
- A Node.js producer that sends ball-by-ball IPL match events
- Three independent consumer groups:
  - Scoreboard
  - Commentary
  - Analytics

## Project Files

| File | Purpose |
| --- | --- |
| `server.properties` | Kafka KRaft broker/controller configuration |
| `admin.js` | Creates the `match-events` topic with 2 partitions |
| `producer.js` | Produces IPL ball events for two matches |
| `scoreboard.js` | Consumes events and tracks score/wickets per match |
| `commentry.js` | Consumes events and prints live commentary |
| `analytics.js` | Consumes events and tracks player run stats |
| `package.json` | Node.js project config and KafkaJS dependency |

> Note: the commentary consumer file in this repo is named `commentry.js`.

## Prerequisites

- Docker Desktop or Docker Engine running
- Node.js 18 or newer
- npm
- Terminal: PowerShell on Windows, bash/zsh on macOS/Linux
- Internet connection to pull the Kafka Docker image

## Quick Start

### 1. Install Node.js Dependencies

```bash
npm install
```

### 2. Create Docker Network and Volume

```bash
docker network create kafka-net
docker volume create kafka-data
```

If they already exist, Docker may print an error. That is fine for a local demo.

### 3. Generate a Kafka Cluster ID

```bash
docker run --rm apache/kafka:4.1.0 /opt/kafka/bin/kafka-storage.sh random-uuid
```

Copy the generated ID. You will use it in the next command.

### 4. Format Kafka Storage

Replace `<CLUSTER_ID>` with the ID generated above.

For Linux/macOS/Git Bash:

```bash
docker run --rm -v kafka-data:/var/lib/kafka/data -v "$PWD/server.properties:/tmp/server.properties" apache/kafka:4.1.0 /opt/kafka/bin/kafka-storage.sh format -t <CLUSTER_ID> -c /tmp/server.properties
```

For Windows PowerShell:

```powershell
docker run --rm -v kafka-data:/var/lib/kafka/data -v "${PWD}/server.properties:/tmp/server.properties" apache/kafka:4.1.0 /opt/kafka/bin/kafka-storage.sh format -t <CLUSTER_ID> -c /tmp/server.properties
```

### 5. Start Kafka

For Linux/macOS/Git Bash:

```bash
docker run -d --name kafka --network kafka-net -p 9092:9092 -v kafka-data:/var/lib/kafka/data -v "$PWD/server.properties:/opt/kafka/config/server.properties" apache/kafka:4.1.0 /opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/server.properties
```

For Windows PowerShell:

```powershell
docker run -d --name kafka --network kafka-net -p 9092:9092 -v kafka-data:/var/lib/kafka/data -v "${PWD}/server.properties:/opt/kafka/config/server.properties" apache/kafka:4.1.0 /opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/server.properties
```

### 6. Verify Kafka Is Running

```bash
docker logs -f kafka
```

In another terminal, list topics:

```bash
docker exec -it kafka bash -lc "/opt/kafka/bin/kafka-topics.sh --list --bootstrap-server localhost:9092"
```

## Run the Demo

### 1. Create the Topic

```bash
node admin.js
```

This creates `match-events` with 2 partitions.

### 2. Start the Consumers

Open three separate terminals and run:

```bash
node scoreboard.js
```

```bash
node commentry.js
```

```bash
node analytics.js
```

Each file uses a different Kafka consumer group, so every service receives the match events independently.

### 3. Start the Producer

Open one more terminal and run:

```bash
node producer.js
```

The producer sends events for:

- Match 1: MI vs CSK
- Match 2: RCB vs KKR

Because the producer uses `matchId` as the Kafka message key, events for the same match are routed consistently to the same partition.

## Expected Output

Producer:

```text
[MI vs CSK] Ball 1: Rohit scores 4
[RCB vs KKR] Ball 1: Virat scores 6
```

Scoreboard consumer:

```text
[SCOREBOARD][P0] MI vs CSK -> Ball 1 | Rohit+4 | Total: 4/0
```

Commentary consumer:

```text
[COMMENTARY][P1] RCB vs KKR -> Ball 1: Virat picks up 6.
```

Analytics consumer:

```text
[ANALYTICS][P0] MI vs CSK -> {"Rohit":4}
```

## Kafka Concepts Practiced

- Topic creation
- Partitions
- Message keys
- Producers
- Consumers
- Consumer groups
- Offsets
- KRaft mode
- Local Kafka development with Docker

## Useful Commands

List topics:

```bash
docker exec -it kafka bash -lc "/opt/kafka/bin/kafka-topics.sh --list --bootstrap-server localhost:9092"
```

Describe the topic:

```bash
docker exec -it kafka bash -lc "/opt/kafka/bin/kafka-topics.sh --describe --topic match-events --bootstrap-server localhost:9092"
```

View Kafka logs:

```bash
docker logs -f kafka
```

Stop Kafka:

```bash
docker stop kafka
```

Start Kafka again:

```bash
docker start kafka
```

Remove Kafka container:

```bash
docker rm kafka
```

Remove demo Kafka data:

```bash
docker volume rm kafka-data
```

## Troubleshooting

### Kafka container name already exists

Remove the old container and start again:

```bash
docker rm kafka
```

If it is still running:

```bash
docker stop kafka
docker rm kafka
```

### Topic already exists

That is okay. `admin.js` is safe to run again for this demo.

### Consumers show old messages

The consumers subscribe with `fromBeginning: true`, so they may read earlier demo events. Use a new consumer group or reset your local Kafka data if you want a fresh run.

Example:

```bash
GROUP=scoreboard-group-2 node scoreboard.js
```

### Cannot connect to Kafka

Check that the Kafka container is running:

```bash
docker ps
```

Then check the logs:

```bash
docker logs kafka
```

## Learning Goal

This project is meant for Kafka demo and learning purposes. It keeps the setup small while showing how real Kafka services can publish and consume the same event stream in different ways.
