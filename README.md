# RabbitMQ Tutorial #5 - Topics (Python)

This tutorial extends routing with a **topic exchange**, allowing messages to be routed based on **patterns** in the routing key.

---

## Overview
- **Producer (`emit_log_topic.py`):** Publishes messages with a routing key like `kern.critical` or `app.info`.
- **Exchange (`topic_logs`):** Uses routing patterns with wildcards:
  - `*` (star) matches exactly one word.
  - `#` (hash) matches zero or more words.
- **Consumers (`receive_logs_topic.py`):** Bind to patterns (e.g., `kern.*`, `*.critical`, `app.#`) and receive matching messages.

---

## Running the Example
1. Start RabbitMQ server.
2. Run a consumer with a binding pattern:
   ```bash
   python receive_logs_topic.py "kern.*"
   python receive_logs_topic.py "*.critical"
   python receive_logs_topic.py "app.#"
    ```
- Publish messages with routing keys:
    ```bash
    python emit_log_topic.py "kern.critical" "Kernel panic!"
    python emit_log_topic.py "app.info" "App started"
    ```

- Consumers will only receive the messages that match their binding patterns.

## Reference
- Tutorial #4: https://github.com/Vardhu2706/py-rabbitmq-queue-routing
- Official tutorial: [RabbitMQ - Tutorial Five (Python)](https://www.rabbitmq.com/tutorials/tutorial-five-python)
