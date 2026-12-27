
# Python for SRE — Complete Engineering Course with Real Labs

A practical Python course focused on infrastructure automation,
system administration, observability, cloud operations,
incident response, and production reliability.

---

## 1. Introduction to Python

Python is a high-level, general-purpose programming language
widely used for automation, APIs, and infrastructure engineering.

Key characteristics:

- Interpreted.
- Dynamically typed.
- Object-oriented.
- Cross-platform.
- Extensive standard library.
- Large third-party package ecosystem.

Common SRE use cases:

- Infrastructure automation.
- System monitoring.
- Incident diagnostics.
- API integration.
- Log processing.
- Cloud administration.
- Kubernetes automation.
- Backup and recovery.
- Automated remediation.
- CLI development.
- Observability integrations.
- AI-powered operational tools.

---

## 2. Python vs. Bash

| Bash | Python |
|---|---|
| Shell commands and pipelines | Complex automation |
| Simple system administration | API integrations |
| Quick operational scripts | Structured data processing |
| Small command sequences | Large maintainable tools |
| Linux-focused automation | Cross-platform automation |
| Limited native testing capabilities | Extensive testing ecosystem |

Use Bash for simple command orchestration.

Use Python when automation requires complex logic,
error handling, APIs, testing, or maintainability.

---

## 3. Python Installation

Ubuntu / Debian:

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv -y
```

macOS:

```bash
brew install python
```

Verify:

```bash
python3 --version
python3 -m pip --version
```

Run a script:

```bash
python3 script.py
```

Interactive Python shell:

```bash
python3
```

---

## 4. Virtual Environments

A virtual environment isolates Python dependencies
from other projects and system packages.

Create:

```bash
python3 -m venv .venv
```

Activate:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install requests psutil pyyaml
```

List packages:

```bash
python -m pip list
```

Export installed dependencies:

```bash
python -m pip freeze > requirements.txt
```

Install dependencies from a file:

```bash
python -m pip install -r requirements.txt
```

Deactivate:

```bash
deactivate
```

Avoid installing application dependencies globally
into the operating system's Python environment.

---

## 5. Variables and Data Types

A variable references a Python object.

```python
hostname = "worker-01"
cpu_usage = 85
memory_usage = 72.5
healthy = True
```

| Type | Description | Example |
|---|---|---|
| str | Text | "nginx" |
| int | Integer | 80 |
| float | Decimal number | 80.5 |
| bool | Boolean | True |
| list | Mutable ordered collection | [1, 2, 3] |
| tuple | Immutable ordered collection | (1, 2) |
| dict | Key-value mapping | {"cpu": 80} |
| set | Collection of unique elements | {1, 2, 3} |
| NoneType | Absence of a value | None |

Check a type:

```python
print(type(cpu_usage))
```

Convert values:

```python
port = int("8080")
threshold = float("85.5")
message = str(200)
```

---

## 6. Mutable vs. Immutable Objects

Mutable objects can be modified after creation.

Examples:

- Lists.
- Dictionaries.
- Sets.

Immutable objects cannot be modified after creation.

Examples:

- Strings.
- Integers.
- Floats.
- Tuples.

Example:

```python
services = ["nginx", "postgresql"]
services.append("redis")

print(services)
```

Avoid unintended modifications to shared mutable objects.

---

## 7. Python Operators

| Operator | Purpose |
|---|---|
| + | Addition |
| - | Subtraction |
| * | Multiplication |
| / | Division |
| // | Floor division |
| % | Modulo |
| ** | Exponentiation |
| == | Equality |
| != | Inequality |
| > | Greater than |
| < | Less than |
| >= | Greater than or equal |
| <= | Less than or equal |
| and | Logical AND |
| or | Logical OR |
| not | Logical NOT |
| in | Membership |
| is | Object identity |

Use == to compare values.

Use is None to check for None.

---

## 8. Strings and Formatting

```python
hostname = "worker-01"
cpu = 85.456

print(f"Host: {hostname}")
print(f"CPU: {cpu:.2f}%")
```

Common operations:

```python
message = " ERROR: Service unavailable "

print(message.strip())
print(message.lower())
print(message.upper())
print(message.replace("ERROR", "WARNING"))
print(message.split())
print("ERROR" in message)
```

F-strings provide readable string formatting.

---

## 9. Lists

Lists store ordered collections.

```python
services = ["nginx", "postgresql", "redis"]

services.append("prometheus")
services.remove("redis")

print(services[0])
print(len(services))
```

Iterate:

```python
for service in services:
    print(service)
```

---

## 10. Dictionaries

Dictionaries store key-value mappings.

```python
server = {
    "hostname": "worker-01",
    "cpu": 85,
    "memory": 70,
    "healthy": True
}

print(server["hostname"])
print(server.get("disk", 0))
```

Iterate:

```python
for key, value in server.items():
    print(f"{key}: {value}")
```

Dictionaries are commonly used for JSON,
API responses, configuration, and metrics.

---

## 11. Tuples and Sets

Tuple:

```python
endpoint = ("localhost", 8080)

host, port = endpoint
```

Set:

```python
hosts = {"node01", "node02", "node01"}

print(hosts)
```

Remove duplicates:

```python
unique_hosts = set(["node01", "node02", "node01"])
```

Set operations:

```python
expected = {"node01", "node02", "node03"}
actual = {"node01", "node03"}

missing = expected - actual

print(missing)
```

Useful for comparing infrastructure inventories.

---

## 12. Conditionals

```python
cpu_usage = 85

if cpu_usage >= 90:
    print("CRITICAL")
elif cpu_usage >= 80:
    print("WARNING")
else:
    print("OK")
```

Multiple conditions:

```python
cpu = 85
memory = 92

if cpu > 80 and memory > 90:
    print("Resource pressure detected")
```

---

## 13. Loops

For loop:

```python
services = ["nginx", "postgresql", "redis"]

for service in services:
    print(f"Checking {service}")
```

While loop:

```python
attempt = 1

while attempt <= 3:
    print(f"Attempt {attempt}")
    attempt += 1
```

Range:

```python
for i in range(5):
    print(i)
```

Enumerate:

```python
for index, service in enumerate(services, start=1):
    print(index, service)
```

Loop control:

- break: Exits the loop.
- continue: Skips the current iteration.
- pass: Performs no operation.

---

## 14. Comprehensions

List comprehension:

```python
cpu_values = [40, 85, 92, 30]

high_cpu = [
    value for value in cpu_values
    if value > 80
]

print(high_cpu)
```

Dictionary comprehension:

```python
services = ["nginx", "redis", "postgresql"]

status = {
    service: "unknown"
    for service in services
}
```

Comprehensions provide concise collection creation.

Avoid complex comprehensions that reduce readability.

---

## 15. Functions

A function is a reusable block of code.

```python
def check_cpu(cpu, threshold=80):
    return cpu >= threshold


if check_cpu(85):
    print("High CPU detected")
```

Functions improve:

- Reusability.
- Readability.
- Testability.
- Maintainability.

Prefer returning results instead of printing
everything inside reusable functions.

---

## 16. Function Arguments

```python
def check_service(name, timeout=5):
    print(f"Checking {name}, timeout={timeout}")


check_service("nginx")
check_service("redis", timeout=10)
```

Variable positional arguments:

```python
def show_services(*services):
    for service in services:
        print(service)
```

Variable keyword arguments:

```python
def show_config(**config):
    for key, value in config.items():
        print(key, value)
```

Avoid mutable default arguments.

Incorrect:

```python
def add_host(host, hosts=[]):
    hosts.append(host)
    return hosts
```

Correct:

```python
def add_host(host, hosts=None):
    if hosts is None:
        hosts = []

    hosts.append(host)
    return hosts
```

---

## 17. Type Hints

Type hints document expected data types.

```python
def check_cpu(
    usage: float,
    threshold: float = 80.0
) -> bool:
    return usage >= threshold
```

Collections:

```python
def get_services() -> list[str]:
    return ["nginx", "redis"]
```

Type hints improve maintainability and static analysis.

Python does not enforce type hints automatically
at runtime.

Common type-checking tool:

```bash
python -m pip install mypy

mypy script.py
```

---

## 18. Modules and Packages

A module is a Python file containing reusable code.

A package organizes related Python modules.

Example:

```text
project/
├── main.py
└── monitoring/
    ├── __init__.py
    ├── cpu.py
    └── disk.py
```

monitoring/cpu.py:

```python
def check_cpu(usage):
    return usage >= 80
```

main.py:

```python
from monitoring.cpu import check_cpu

print(check_cpu(90))
```

Organize larger automation tools into modules
instead of maintaining one enormous script.

---

## 19. Python Entry Point

```python
def main():
    print("Starting SRE automation")


if __name__ == "__main__":
    main()
```

This executes main() when the file runs directly,
but not when another module imports it.

Useful for reusable and testable scripts.

---

## 20. Object-Oriented Programming

A class defines the structure and behavior of objects.

An object is an instance of a class.

```python
class Service:

    def __init__(self, name, url):
        self.name = name
        self.url = url

    def describe(self):
        return f"{self.name}: {self.url}"


service = Service(
    "frontend",
    "http://localhost:8080"
)

print(service.describe())
```

Main OOP concepts:

| Concept | Definition |
|---|---|
| Encapsulation | Groups data and behavior behind an interface. |
| Inheritance | Extends behavior from another class. |
| Polymorphism | Allows different objects to share an interface. |
| Abstraction | Hides unnecessary implementation details. |
| Composition | Builds functionality using other objects. |

Prefer simple functions when classes are unnecessary.

---

## 21. Dataclasses

Dataclasses simplify classes primarily used
to represent structured data.

```python
from dataclasses import dataclass


@dataclass
class HealthResult:
    service: str
    healthy: bool
    latency_ms: float


result = HealthResult(
    service="frontend",
    healthy=True,
    latency_ms=25.4
)

print(result)
```

Useful for health checks, configuration,
API responses, and operational reports.

---

## 22. Iterators and Generators

An iterator returns values one at a time.

A generator produces values lazily using yield.

```python
def read_errors(path):
    with open(path, encoding="utf-8") as file:
        for line in file:
            if "ERROR" in line:
                yield line.strip()
```

Usage:

```python
for error in read_errors("app.log"):
    print(error)
```

Generators are useful for processing large logs
without loading the entire file into memory.

---

## 23. Decorators

A decorator wraps or modifies function behavior.

```python
import time
from functools import wraps


def measure_time(func):

    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.monotonic()

        try:
            return func(*args, **kwargs)
        finally:
            duration = time.monotonic() - start
            print(f"Duration: {duration:.3f}s")

    return wrapper


@measure_time
def health_check():
    time.sleep(1)


health_check()
```

Common SRE uses:

- Execution timing.
- Logging.
- Retry logic.
- Authentication.
- Instrumentation.

---

## 24. Context Managers

A context manager manages resource acquisition
and cleanup automatically.

```python
with open("app.log", encoding="utf-8") as file:
    print(file.readline())
```

Common uses:

- Files.
- Database connections.
- Network sessions.
- Locks.
- Temporary directories.

The with statement ensures appropriate cleanup
even when exceptions occur.

---

## 25. Working with Files

Read:

```python
with open("app.log", encoding="utf-8") as file:
    for line in file:
        print(line.strip())
```

Write:

```python
with open("report.txt", "w", encoding="utf-8") as file:
    file.write("System healthy\n")
```

Append:

```python
with open("report.txt", "a", encoding="utf-8") as file:
    file.write("Additional check completed\n")
```

File modes:

| Mode | Purpose |
|---|---|
| r | Read |
| w | Write and truncate |
| a | Append |
| x | Create exclusively |
| b | Binary mode |
| + | Reading and writing |

---

## 26. Pathlib and Directory Operations

pathlib provides object-oriented filesystem operations.

```python
from pathlib import Path

path = Path("/var/log")

print(path.exists())
print(path.is_dir())
```

List files:

```python
for file in path.glob("*.log"):
    print(file)
```

Create directory:

```python
Path("reports").mkdir(
    parents=True,
    exist_ok=True
)
```

File metadata:

```python
file = Path("app.log")

print(file.stat().st_size)
print(file.stat().st_mtime)
```

Prefer pathlib for readable path management.

---

## 27. JSON

JSON is a structured data format commonly
used by REST APIs and infrastructure tools.

```python
import json

metrics = {
    "hostname": "worker-01",
    "cpu": 85,
    "memory": 70
}

print(json.dumps(metrics, indent=2))
```

Write JSON:

```python
with open("metrics.json", "w") as file:
    json.dump(metrics, file, indent=2)
```

Read JSON:

```python
with open("metrics.json") as file:
    data = json.load(file)

print(data["cpu"])
```

---

## 28. YAML

YAML is commonly used for configuration,
Kubernetes manifests, and automation.

Install:

```bash
python -m pip install pyyaml
```

config.yaml:

```yaml
monitoring:
  cpu_threshold: 80
  memory_threshold: 85
  interval: 30

services:
  - name: frontend
    url: http://localhost:8080/health
```

Read configuration:

```python
import yaml

with open("config.yaml") as file:
    config = yaml.safe_load(file)

print(config["monitoring"]["cpu_threshold"])
```

Use safe_load for untrusted YAML.

Validate configuration before using it.

---

## 29. Environment Variables

Environment variables provide runtime configuration.

```python
import os

environment = os.getenv("ENVIRONMENT", "development")
threshold = float(os.getenv("CPU_THRESHOLD", "80"))

print(environment)
print(threshold)
```

Linux:

```bash
export ENVIRONMENT=production
export CPU_THRESHOLD=85

python script.py
```

Required configuration:

```python
api_token = os.environ["API_TOKEN"]
```

Do not print credentials or commit them to Git.

Use secret managers for production credentials.

---

## 30. Exception Handling

Exceptions represent runtime errors.

```python
try:
    value = int("invalid")

except ValueError as error:
    print(f"Invalid value: {error}")

finally:
    print("Operation completed")
```

Common exceptions:

| Exception | Meaning |
|---|---|
| FileNotFoundError | File does not exist. |
| PermissionError | Insufficient permissions. |
| ValueError | Invalid value. |
| TypeError | Incorrect object type. |
| KeyError | Dictionary key is missing. |
| TimeoutError | Operation exceeded its timeout. |
| OSError | Operating system operation failed. |
| ImportError | Import operation failed. |

Catch specific exceptions whenever possible.

Do not silently ignore operational failures.

---

## 31. Raising Exceptions

```python
def validate_threshold(threshold: float):
    if not 0 <= threshold <= 100:
        raise ValueError(
            "Threshold must be between 0 and 100"
        )
```

Custom exception:

```python
class HealthCheckError(Exception):
    pass
```

Custom exceptions can represent
application-specific failure conditions.

---

## 32. Exit Codes

Exit codes communicate script results
to shells, CI/CD pipelines, and schedulers.

```python
import sys

healthy = False

if healthy:
    sys.exit(0)

sys.exit(1)
```

Common convention:

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | General failure |
| 2 | Invalid command-line usage |

Monitoring plugins may use different conventions.

Check exit status in Bash:

```bash
python script.py
echo $?
```

---

## 33. Subprocess

subprocess executes external programs.

```python
import subprocess

result = subprocess.run(
    ["uptime"],
    capture_output=True,
    text=True,
    timeout=10,
    check=True
)

print(result.stdout)
```

Important parameters:

| Parameter | Purpose |
|---|---|
| capture_output | Captures stdout and stderr. |
| text | Returns output as text. |
| timeout | Limits execution time. |
| check | Raises an exception on nonzero exit. |
| cwd | Sets the working directory. |
| env | Provides environment variables. |

Handle failures:

```python
import subprocess

try:
    subprocess.run(
        ["systemctl", "is-active", "nginx"],
        check=True,
        capture_output=True,
        text=True,
        timeout=10
    )

except subprocess.CalledProcessError as error:
    print(f"Command failed: {error.returncode}")

except subprocess.TimeoutExpired:
    print("Command timed out")
```

Avoid shell=True with untrusted input.

---

## 34. Date and Time

Use timezone-aware timestamps for operational logs.

```python
from datetime import datetime, timezone

now = datetime.now(timezone.utc)

print(now.isoformat())
```

Measure elapsed time:

```python
import time

start = time.monotonic()

time.sleep(1)

print(time.monotonic() - start)
```

Use monotonic clocks for durations and deadlines.

Use UTC timestamps for incident correlation.

---

## 35. Regular Expressions

Regular expressions identify text patterns.

```python
import re

line = "HTTP status=503 service=frontend"

match = re.search(r"status=(\d{3})", line)

if match:
    print(match.group(1))
```

Common patterns:

| Pattern | Meaning |
|---|---|
| \d | Digit |
| \w | Word character |
| \s | Whitespace |
| . | Any character except newline by default |
| + | One or more |
| * | Zero or more |
| ? | Zero or one |
| ^ | Start of string |
| $ | End of string |
| [] | Character class |

Use structured JSON parsing instead of regex
when logs are already structured.

---

## 36. Collections Module

Counter counts occurrences efficiently.

```python
from collections import Counter

statuses = [200, 200, 503, 404, 503, 200]

counts = Counter(statuses)

print(counts)
print(counts.most_common(2))
```

Useful for:

- HTTP status aggregation.
- Error frequency.
- Top client IPs.
- Incident statistics.

---

## 37. Logging

Logging provides structured operational visibility.

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s"
)

logger = logging.getLogger(__name__)

logger.info("Automation started")
logger.warning("High resource utilization")
logger.error("Service unavailable")
```

Log levels:

| Level | Purpose |
|---|---|
| DEBUG | Detailed diagnostic information. |
| INFO | Normal operational events. |
| WARNING | Unexpected but manageable conditions. |
| ERROR | Failed operations. |
| CRITICAL | Severe failures. |

Avoid logging passwords, tokens,
personal data, and sensitive API responses.

---

## 38. Structured Logging

Structured logs simplify automated processing.

```python
import json
from datetime import datetime, timezone

event = {
    "timestamp": datetime.now(timezone.utc).isoformat(),
    "level": "WARNING",
    "service": "frontend",
    "event": "high_latency",
    "latency_ms": 850
}

print(json.dumps(event))
```

Useful for:

- Elasticsearch.
- Loki.
- Splunk.
- Cloud logging.
- Incident correlation.

Containerized applications commonly log
to stdout and stderr.

---

## 39. HTTP Requests and REST APIs

Install:

```bash
python -m pip install requests
```

Example:

```python
import requests

response = requests.get(
    "http://localhost:8080/health",
    timeout=(3, 5)
)

response.raise_for_status()

print(response.json())
```

HTTP methods:

| Method | Purpose |
|---|---|
| GET | Retrieves a resource. |
| POST | Submits data or initiates processing. |
| PUT | Replaces a resource. |
| PATCH | Partially modifies a resource. |
| DELETE | Removes a resource. |

Always configure network timeouts.

Requests timeouts are not necessarily
total end-to-end operation deadlines.

---

## 40. HTTP Error Handling

```python
import requests

try:
    response = requests.get(
        "http://localhost:8080/health",
        timeout=5
    )

    response.raise_for_status()

except requests.exceptions.Timeout:
    print("Request timed out")

except requests.exceptions.ConnectionError:
    print("Connection failed")

except requests.exceptions.HTTPError as error:
    print(f"HTTP error: {error}")

except requests.exceptions.RequestException as error:
    print(f"Request failed: {error}")
```

Common HTTP status codes:

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Resource created |
| 400 | Bad request |
| 401 | Authentication required or failed |
| 403 | Forbidden |
| 404 | Resource not found |
| 429 | Too many requests |
| 500 | Internal server error |
| 502 | Bad gateway |
| 503 | Service unavailable |
| 504 | Gateway timeout |

---

## 41. API Authentication

Bearer token example:

```python
import os
import requests

token = os.environ["API_TOKEN"]

headers = {
    "Authorization": f"Bearer {token}"
}

response = requests.get(
    "https://api.example.com/status",
    headers=headers,
    timeout=5
)

response.raise_for_status()
```

Common authentication mechanisms:

- API keys.
- Bearer tokens.
- OAuth 2.0.
- Basic authentication over TLS.
- Mutual TLS.
- Cloud workload identity.

Never disable TLS certificate verification
as a permanent solution.

---

## 42. Sessions and Connection Reuse

A requests Session reuses HTTP connections.

```python
import requests

with requests.Session() as session:
    for path in ["/health", "/ready"]:
        response = session.get(
            f"http://localhost:8080{path}",
            timeout=5
        )

        print(response.status_code)
```

Benefits:

- Connection reuse.
- Reduced connection overhead.
- Shared headers.
- Shared authentication configuration.

---

## 43. Retries and Exponential Backoff

Retries handle temporary failures.

Exponential backoff increases the delay
between retry attempts.

Jitter introduces randomness to prevent
many clients from retrying simultaneously.

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

retry = Retry(
    total=3,
    backoff_factor=0.5,
    backoff_jitter=0.3,
    status_forcelist=[429, 502, 503, 504],
    allowed_methods={"GET", "HEAD"},
    respect_retry_after_header=True
)

with requests.Session() as session:
    adapter = HTTPAdapter(max_retries=retry)

    session.mount("http://", adapter)
    session.mount("https://", adapter)

    response = session.get(
        "http://localhost:8080/health",
        timeout=5
    )

    response.raise_for_status()
```

This example requires a compatible urllib3 version.

Do not retry non-idempotent operations blindly.

Retries can amplify incidents and overload.

Use bounded retries and operation deadlines.

---

## 44. API Pagination

Pagination divides large API results
into smaller responses.

Illustrative API example:

```python
import requests

url = "https://api.example.com/resources"
page = 1

with requests.Session() as session:
    while page <= 100:
        response = session.get(
            url,
            params={"page": page},
            timeout=5
        )

        response.raise_for_status()
        data = response.json()

        for item in data["items"]:
            print(item)

        if not data.get("has_more"):
            break

        page += 1
```

Pagination formats depend on the API.

Common mechanisms:

- Page numbers.
- Offset and limit.
- Cursor tokens.
- Next-page links.

Always handle API rate limits.

---

## 45. Idempotency

An idempotent operation can be repeated
without changing the intended final result.

Example:

```python
from pathlib import Path

Path("reports").mkdir(
    parents=True,
    exist_ok=True
)
```

Production automation should avoid creating
duplicate resources or repeating unsafe actions.

Important for:

- Infrastructure provisioning.
- API operations.
- Configuration management.
- Recovery workflows.

---

## 46. Command-Line Interfaces

argparse creates command-line interfaces.

```python
import argparse

parser = argparse.ArgumentParser(
    description="SRE CPU threshold checker"
)

parser.add_argument(
    "--threshold",
    type=float,
    default=80
)

parser.add_argument(
    "--dry-run",
    action="store_true"
)

args = parser.parse_args()

print(args.threshold)
print(args.dry_run)
```

Run:

```bash
python script.py --threshold 90 --dry-run
```

Professional automation tools should provide:

- Help messages.
- Input validation.
- Meaningful exit codes.
- Configurable thresholds.
- Dry-run for modifying operations.

---

## 47. System Monitoring with psutil

Install:

```bash
python -m pip install psutil
```

CPU:

```python
import psutil

print(psutil.cpu_percent(interval=1))
```

Memory:

```python
memory = psutil.virtual_memory()

print(memory.percent)
print(memory.available)
```

Disk:

```python
disk = psutil.disk_usage("/")

print(disk.percent)
```

Network counters:

```python
print(psutil.net_io_counters())
```

System uptime:

```python
import time
import psutil

uptime_seconds = time.time() - psutil.boot_time()

print(f"Uptime: {uptime_seconds / 3600:.2f} hours")
```

Inside containers, system metrics may represent
host-level values rather than container limits.

---

## 48. Process Monitoring

```python
import psutil

for process in psutil.process_iter(
    ["pid", "name", "memory_percent"]
):
    try:
        print(process.info)

    except (
        psutil.NoSuchProcess,
        psutil.AccessDenied
    ):
        continue
```

Processes can terminate while being inspected.

Always account for disappearing processes
and insufficient permissions.

---

## 49. Threading

Threads execute multiple tasks concurrently
within the same process.

Useful for I/O-bound operations:

- HTTP requests.
- Network checks.
- File operations.
- API calls.

Example:

```python
from concurrent.futures import ThreadPoolExecutor
import requests


def check(url):
    try:
        response = requests.get(url, timeout=5)
        return url, response.status_code

    except requests.RequestException:
        return url, "FAILED"


urls = [
    "http://localhost:8080",
    "http://localhost:8081"
]

with ThreadPoolExecutor(max_workers=5) as executor:
    for result in executor.map(check, urls):
        print(result)
```

Always limit the number of workers.

---

## 50. Multiprocessing

Multiprocessing executes tasks
in separate processes.

Useful for CPU-bound operations.

```python
from concurrent.futures import ProcessPoolExecutor


def calculate(number):
    return number ** 2


if __name__ == "__main__":
    with ProcessPoolExecutor(max_workers=2) as executor:
        print(list(executor.map(calculate, range(10))))
```

Processes have separate memory spaces.

Inter-process communication introduces overhead.

---

## 51. Global Interpreter Lock

The GIL is a CPython mechanism that,
in traditional GIL-enabled builds, limits
execution of Python bytecode to one thread at a time.

Threads remain useful for I/O-bound workloads.

Multiprocessing can provide CPU parallelism.

Free-threaded CPython builds also exist.

Do not assume all Python implementations
or builds have identical concurrency behavior.

---

## 52. Asyncio

Asyncio provides cooperative concurrency
using async and await.

Useful for handling many I/O operations.

```python
import asyncio


async def task(name):
    await asyncio.sleep(1)
    print(f"Completed {name}")


async def main():
    await asyncio.gather(
        task("service-01"),
        task("service-02")
    )


asyncio.run(main())
```

Avoid blocking operations inside the event loop.

---

## 53. Asynchronous HTTP Requests

Install:

```bash
python -m pip install aiohttp
```

Example:

```python
import asyncio
import aiohttp


async def check(session, url, semaphore):
    async with semaphore:
        try:
            async with session.get(url) as response:
                return url, response.status

        except (aiohttp.ClientError, TimeoutError):
            return url, "FAILED"


async def main():
    urls = [
        "http://localhost:8080/health",
        "http://localhost:8081/health"
    ]

    semaphore = asyncio.Semaphore(10)
    timeout = aiohttp.ClientTimeout(total=5)

    async with aiohttp.ClientSession(
        timeout=timeout
    ) as session:

        results = await asyncio.gather(
            *[
                check(session, url, semaphore)
                for url in urls
            ]
        )

        for result in results:
            print(result)


asyncio.run(main())
```

Semaphores limit concurrent operations.

---

## 54. Concurrency vs. Parallelism

| Concept | Description |
|---|---|
| Concurrency | Multiple tasks make progress during overlapping periods. |
| Parallelism | Multiple tasks execute simultaneously. |
| Threading | Concurrent tasks within one process. |
| Multiprocessing | Tasks running in separate processes. |
| Asyncio | Cooperative asynchronous task execution. |

Typical selection:

- HTTP requests: Threading or asyncio.
- CPU-intensive processing: Multiprocessing.
- Simple automation: Sequential execution.

Use concurrency only when it provides a benefit.

---

## 55. Scheduling and Automation

Common scheduling mechanisms:

- Cron.
- Systemd timers.
- Kubernetes CronJobs.
- Jenkins scheduled pipelines.
- Cloud scheduling services.

Cron example:

```bash
*/5 * * * * /opt/sre/.venv/bin/python /opt/sre/health_check.py
```

Prevent overlapping Linux cron executions:

```bash
*/5 * * * * flock -n /tmp/sre-health.lock /opt/sre/.venv/bin/python /opt/sre/health_check.py
```

Use appropriate permissions for lock files.

Prefer external schedulers for periodic jobs
when continuous execution is unnecessary.

---

## 56. Graceful Shutdown

Automation processes should handle
termination signals appropriately.

```python
import signal
import threading

stop_event = threading.Event()


def shutdown(signum, frame):
    stop_event.set()


signal.signal(signal.SIGTERM, shutdown)
signal.signal(signal.SIGINT, shutdown)

while not stop_event.is_set():
    print("Performing monitoring check")
    stop_event.wait(10)

print("Shutdown completed")
```

Graceful shutdown allows resource cleanup
and controlled termination.

---

## 57. Prometheus Metrics

Install:

```bash
python -m pip install prometheus-client
```

Metric types:

| Type | Purpose |
|---|---|
| Counter | Cumulative increasing value, except resets. |
| Gauge | Value that can increase or decrease. |
| Histogram | Distribution of observations using buckets. |
| Summary | Tracks observations and their aggregate statistics. |

Example:

```python
from prometheus_client import Counter, Gauge, Histogram

checks = Counter(
    "sre_health_checks_total",
    "Total health checks"
)

healthy = Gauge(
    "sre_service_healthy",
    "Service health status"
)

duration = Histogram(
    "sre_health_check_duration_seconds",
    "Health check duration"
)

checks.inc()
healthy.set(1)
duration.observe(0.15)
```

Avoid high-cardinality metric labels.

Do not use request IDs, timestamps,
or arbitrary error messages as metric labels.

---

## 58. OpenTelemetry

OpenTelemetry provides vendor-neutral
instrumentation for telemetry.

Telemetry types:

- Metrics.
- Logs.
- Traces.

Install:

```bash
python -m pip install \
  opentelemetry-api \
  opentelemetry-sdk
```

Basic trace example:

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import (
    SimpleSpanProcessor,
    ConsoleSpanExporter
)

provider = TracerProvider()

provider.add_span_processor(
    SimpleSpanProcessor(ConsoleSpanExporter())
)

trace.set_tracer_provider(provider)

tracer = trace.get_tracer(__name__)

with tracer.start_as_current_span("health-check"):
    print("Checking service")
```

Production environments commonly export telemetry
through an OpenTelemetry Collector.

---

## 59. Database Integration

Python can interact with databases
using database drivers.

Common libraries:

| Database | Library |
|---|---|
| PostgreSQL | psycopg |
| MySQL | mysql-connector-python |
| Redis | redis |
| MongoDB | pymongo |
| IBM Db2 | ibm_db |
| SQLite | sqlite3 |

SQLite example:

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect("metrics.db")) as connection:
    with connection:
        connection.execute(
            """
            CREATE TABLE IF NOT EXISTS metrics (
                hostname TEXT,
                cpu REAL
            )
            """
        )

        connection.execute(
            "INSERT INTO metrics VALUES (?, ?)",
            ("worker-01", 85.5)
        )

    rows = connection.execute(
        "SELECT * FROM metrics"
    ).fetchall()

    print(rows)
```

Use parameterized queries.

Never concatenate untrusted values into SQL.

---

## 60. PostgreSQL Health Check

Install:

```bash
python -m pip install "psycopg[binary]"
```

Example:

```python
import os
import psycopg

with psycopg.connect(
    os.environ["DATABASE_URL"],
    connect_timeout=5,
    options="-c statement_timeout=5000"
) as connection:

    with connection.cursor() as cursor:
        cursor.execute("SELECT 1")
        print(cursor.fetchone())
```

A database health check should distinguish:

- Network connectivity.
- Authentication.
- Query execution.
- Read/write availability.
- Replication health.

Do not perform unnecessary production writes
as part of routine health checks.

---

## 61. Kubernetes Python Client

Install:

```bash
python -m pip install kubernetes
```

List nodes:

```python
from kubernetes import client, config

config.load_kube_config()

api = client.CoreV1Api()

nodes = api.list_node(
    _request_timeout=10
)

for node in nodes.items:
    print(node.metadata.name)
```

Inside Kubernetes:

```python
config.load_incluster_config()
```

In-cluster authentication commonly uses
a Kubernetes ServiceAccount.

Always configure least-privilege RBAC.

---

## 62. Kubernetes Pod Health Monitoring

```python
from kubernetes import client, config

config.load_kube_config()

api = client.CoreV1Api()

pods = api.list_namespaced_pod(
    namespace="default",
    _request_timeout=10
)

for pod in pods.items:
    print(
        pod.metadata.name,
        pod.status.phase
    )

    for container in pod.status.container_statuses or []:
        waiting = container.state.waiting

        if waiting:
            print(
                container.name,
                waiting.reason
            )

        print(
            "Restarts:",
            container.restart_count
        )
```

Pod phase alone does not determine
application readiness or container health.

Inspect conditions and container states.

---

## 63. Kubernetes Deployment Automation

```python
from kubernetes import client, config

config.load_kube_config()

api = client.AppsV1Api()

deployment = api.read_namespaced_deployment(
    name="frontend",
    namespace="default",
    _request_timeout=10
)

print("Desired:", deployment.spec.replicas)
print("Ready:", deployment.status.ready_replicas or 0)
print("Available:", deployment.status.available_replicas or 0)
```

Production deployment automation must consider:

- Rollout status.
- Deployment generation.
- Readiness.
- Availability.
- Application metrics.
- Rollback criteria.
- API failures.
- Authorization.

Prefer declarative GitOps workflows
for persistent infrastructure changes.

---

## 64. Kubernetes API Watch

Watch operations stream resource changes.

```python
from kubernetes import client, config, watch

config.load_kube_config()

api = client.CoreV1Api()
watcher = watch.Watch()

try:
    for event in watcher.stream(
        api.list_namespaced_pod,
        namespace="default",
        timeout_seconds=60,
        _request_timeout=70
    ):
        pod = event["object"]

        print(
            event["type"],
            pod.metadata.name,
            pod.status.phase
        )

finally:
    watcher.stop()
```

Production watchers must handle:

- Connection interruption.
- Resource version expiration.
- API rate limiting.
- Reconnection.
- Duplicate events.
- Graceful shutdown.

---

## 65. AWS Automation with Boto3

Install:

```bash
python -m pip install boto3
```

List EC2 instances:

```python
import boto3
from botocore.config import Config

ec2 = boto3.client(
    "ec2",
    region_name="us-east-1",
    config=Config(
        connect_timeout=5,
        read_timeout=10,
        retries={
            "mode": "standard",
            "total_max_attempts": 3
        }
    )
)

paginator = ec2.get_paginator(
    "describe_instances"
)

for page in paginator.paginate():
    for reservation in page["Reservations"]:
        for instance in reservation["Instances"]:
            print(
                instance["InstanceId"],
                instance["State"]["Name"]
            )
```

Use IAM roles and temporary credentials.

Do not hardcode AWS access keys.

---

## 66. Object Storage Automation

List S3 objects:

```python
import boto3

s3 = boto3.client("s3")

paginator = s3.get_paginator(
    "list_objects_v2"
)

for page in paginator.paginate(
    Bucket="YOUR_BUCKET"
):
    for obj in page.get("Contents", []):
        print(
            obj["Key"],
            obj["Size"],
            obj["LastModified"]
        )
```

Common SRE applications:

- Backup validation.
- Object storage inventory.
- Retention monitoring.
- Missing backup detection.
- Storage capacity reporting.

S3-compatible platforms may require
different endpoints and authentication.

---

## 67. Slack Webhook Integration

```python
import os
import requests

webhook = os.environ["SLACK_WEBHOOK_URL"]

response = requests.post(
    webhook,
    json={
        "text": "SRE alert: Service unavailable"
    },
    timeout=5
)

response.raise_for_status()
```

Treat webhook URLs as credentials.

Avoid duplicate alerts and notification storms.

Prefer Alertmanager for centralized
production alert routing and deduplication.

---

## 68. Email Notifications

```python
import smtplib
from email.message import EmailMessage

message = EmailMessage()

message["Subject"] = "SRE Alert"
message["From"] = "sre@example.com"
message["To"] = "admin@example.com"

message.set_content(
    "Service health check failed."
)

with smtplib.SMTP(
    "localhost",
    timeout=10
) as server:
    server.send_message(message)
```

This example assumes a configured local SMTP relay.

External SMTP services may require
authentication and TLS.

---

## 69. Unit Testing

A unit test validates an isolated piece of logic.

Install:

```bash
python -m pip install pytest
```

monitor.py:

```python
def is_high_cpu(
    usage: float,
    threshold: float = 80
) -> bool:
    return usage >= threshold
```

test_monitor.py:

```python
from monitor import is_high_cpu


def test_high_cpu():
    assert is_high_cpu(95)


def test_normal_cpu():
    assert not is_high_cpu(50)


def test_threshold_boundary():
    assert is_high_cpu(80)
```

Run:

```bash
pytest -v
```

Test normal cases, failure cases,
and boundary conditions.

---

## 70. Mocking

Mocking replaces external dependencies
with controlled test objects.

monitor.py:

```python
import requests


def check_service(url):
    try:
        response = requests.get(
            url,
            timeout=5
        )

        return response.status_code == 200

    except requests.RequestException:
        return False
```

test_monitor.py:

```python
from unittest.mock import patch
from monitor import check_service


@patch("monitor.requests.get")
def test_healthy_service(mock_get):
    mock_get.return_value.status_code = 200

    assert check_service(
        "http://example.test"
    )


@patch("monitor.requests.get")
def test_unhealthy_service(mock_get):
    mock_get.return_value.status_code = 503

    assert not check_service(
        "http://example.test"
    )
```

Mocking prevents unit tests from depending
on real production services.

---

## 71. Parameterized Tests

```python
import pytest
from monitor import is_high_cpu


@pytest.mark.parametrize(
    "usage,expected",
    [
        (30, False),
        (79, False),
        (80, True),
        (95, True)
    ]
)
def test_cpu_threshold(usage, expected):
    assert is_high_cpu(usage) == expected
```

Parameterized tests validate multiple inputs
without duplicating test logic.

---

## 72. Testing Strategy

| Test Type | Purpose |
|---|---|
| Unit Test | Validates isolated logic. |
| Integration Test | Validates interaction between components. |
| End-to-End Test | Validates a complete workflow. |
| Regression Test | Prevents previously fixed failures. |
| Load Test | Evaluates behavior under workload. |
| Failure Injection | Evaluates behavior during controlled failures. |

SRE automation should be tested before
receiving production privileges.

---

## 73. Code Quality

Recommended tools:

| Tool | Purpose |
|---|---|
| Ruff | Linting and formatting. |
| Black | Code formatting. |
| mypy | Static type checking. |
| pytest | Automated testing. |
| pytest-cov | Test coverage. |
| Bandit | Python security analysis. |
| pip-audit | Dependency vulnerability auditing. |

Install:

```bash
python -m pip install \
  ruff \
  mypy \
  pytest \
  pytest-cov \
  bandit \
  pip-audit
```

Run:

```bash
ruff check .

ruff format --check .

mypy .

pytest --cov=.

bandit -r src/

pip-audit
```

Adapt commands to the repository structure.

---

## 74. Debugging Python

Python debugger:

```python
breakpoint()
```

Run with pdb:

```bash
python -m pdb script.py
```

Common pdb commands:

| Command | Purpose |
|---|---|
| n | Next line |
| s | Step into function |
| c | Continue |
| p | Print expression |
| l | List source |
| q | Quit |

Inspect tracebacks:

```python
import logging

try:
    int("invalid")

except ValueError:
    logging.exception("Conversion failed")
```

Avoid leaving interactive breakpoints
in production automation.

---

## 75. Python Performance

Common performance tools:

- cProfile.
- timeit.
- tracemalloc.
- py-spy.

Profile a script:

```bash
python -m cProfile -s cumulative script.py
```

Measure an operation:

```bash
python -m timeit "sum(range(1000))"
```

Inspect Python memory allocations:

```python
import tracemalloc

tracemalloc.start()

data = list(range(100000))

current, peak = tracemalloc.get_traced_memory()

print(current)
print(peak)

tracemalloc.stop()
```

Optimize only after identifying the bottleneck.

---

## 76. Algorithm Complexity

Big O describes how resource requirements
grow with input size.

| Complexity | Example |
|---|---|
| O(1) | Average dictionary lookup |
| O(log n) | Binary search |
| O(n) | Iterating through a log file |
| O(n log n) | Efficient comparison sorting |
| O(n²) | Comparing every item with every other item |

For SRE automation:

- Use sets for membership checks.
- Use dictionaries for lookups.
- Stream large files.
- Avoid unnecessary nested loops.
- Avoid unbounded memory consumption.

---

## 77. Dependency Management

Example pyproject.toml:

```toml
[project]
name = "sre-toolkit"
version = "0.1.0"
requires-python = ">=3.11"

dependencies = [
    "requests",
    "psutil",
    "pyyaml",
    "prometheus-client"
]

[project.optional-dependencies]
dev = [
    "pytest",
    "ruff",
    "mypy"
]
```

Modern dependency management tools include:

- pip.
- uv.
- Poetry.

Use reproducible dependency versions
or lock files for production deployments.

---

## 78. Python Security Best Practices

- Never hardcode credentials.
- Use environment variables or secret managers.
- Validate external input.
- Use parameterized SQL queries.
- Avoid shell=True with untrusted input.
- Avoid eval() on external input.
- Avoid loading untrusted pickle data.
- Use yaml.safe_load().
- Verify TLS certificates.
- Configure timeouts.
- Audit dependencies.
- Apply least-privilege access.
- Restrict filesystem operations.
- Avoid logging sensitive data.

Python automation should not introduce
additional operational or security risks.

---

## 79. Production Automation Principles

Reliable automation should provide:

- Clear input validation.
- Explicit configuration.
- Meaningful exit codes.
- Structured logs.
- Bounded retries.
- Timeouts.
- Idempotency where appropriate.
- Dry-run support.
- Concurrency limits.
- Failure detection.
- Recovery validation.
- Auditability.
- Automated tests.
- Least-privilege access.

Automation must fail safely.

---

# Practical SRE Labs

All modifying operations should be tested
in an isolated lab environment.

---

## Lab 1 — Disk Space Checker

File: labs/disk_checker.py

```python
import argparse
import shutil


def main():
    parser = argparse.ArgumentParser()

    parser.add_argument("--path", default="/")
    parser.add_argument(
        "--threshold",
        type=float,
        default=80
    )

    args = parser.parse_args()

    if not 0 <= args.threshold <= 100:
        parser.error("Invalid threshold")

    try:
        total, used, free = shutil.disk_usage(args.path)

    except OSError as error:
        print(f"UNKNOWN: {error}")
        return 3

    usage = used / total * 100

    print(f"Disk usage: {usage:.2f}%")

    if usage >= args.threshold:
        print("WARNING: High disk usage")
        return 1

    print("OK")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Run:

```bash
python labs/disk_checker.py --threshold 80
```

Skills:

- CLI arguments.
- Filesystem metrics.
- Error handling.
- Exit codes.

---

## Lab 2 — CPU and Memory Monitor

File: labs/resource_monitor.py

```python
import psutil

CPU_THRESHOLD = 80
MEMORY_THRESHOLD = 85

cpu = psutil.cpu_percent(interval=1)
memory = psutil.virtual_memory().percent

print(f"CPU: {cpu:.2f}%")
print(f"Memory: {memory:.2f}%")

if cpu >= CPU_THRESHOLD:
    print("WARNING: High CPU")

if memory >= MEMORY_THRESHOLD:
    print("WARNING: High memory")
```

Skills:

- System monitoring.
- Threshold evaluation.
- Resource utilization.

Improvement:

Require multiple consecutive threshold violations
before generating an operational alert.

---

## Lab 3 — Streaming Log Parser

File: labs/log_parser.py

```python
from collections import Counter
from pathlib import Path
import argparse


def parse_log(path):
    counts = Counter()

    with path.open(
        encoding="utf-8",
        errors="replace"
    ) as file:

        for line in file:
            for level in ("ERROR", "WARNING", "INFO"):
                if level in line:
                    counts[level] += 1
                    break

    return counts


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("file", type=Path)

    args = parser.parse_args()

    try:
        counts = parse_log(args.file)

    except OSError as error:
        print(error)
        return 1

    for level, count in counts.items():
        print(f"{level}: {count}")

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Create sample logs:

```bash
printf 'INFO Started\nERROR Failed\nWARNING Slow\n' > app.log
```

Run:

```bash
python labs/log_parser.py app.log
```

This example uses simple keyword matching.

Structured logs should be parsed according
to their actual format.

---

## Lab 4 — Safe Log Cleanup

File: labs/log_cleanup.py

```python
import argparse
import time
from pathlib import Path


def main():
    parser = argparse.ArgumentParser()

    parser.add_argument("--directory", required=True)
    parser.add_argument("--days", type=int, default=7)
    parser.add_argument("--apply", action="store_true")

    args = parser.parse_args()

    if args.days < 1:
        parser.error("Days must be at least 1")

    allowed = Path("./lab-logs").resolve()
    directory = Path(args.directory).resolve()

    if directory != allowed:
        parser.error("Only ./lab-logs is permitted")

    if not directory.is_dir():
        parser.error("Directory does not exist")

    cutoff = time.time() - args.days * 86400

    for file in directory.glob("*.log"):

        try:
            if file.is_symlink() or not file.is_file():
                continue

            if file.stat().st_mtime < cutoff:
                if args.apply:
                    file.unlink()
                    print(f"Deleted: {file}")
                else:
                    print(f"Would delete: {file}")

        except OSError as error:
            print(f"Failed: {file}: {error}")
            return 1

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Prepare lab:

```bash
mkdir -p lab-logs

touch -t 202001010000 lab-logs/old.log
```

Dry-run:

```bash
python labs/log_cleanup.py --directory ./lab-logs
```

Apply:

```bash
python labs/log_cleanup.py --directory ./lab-logs --apply
```

Production log retention should normally
use logrotate or platform-native mechanisms.

This lab assumes a trusted, private directory.

---

## Lab 5 — HTTP Health Checker

File: labs/health_checker.py

```python
import argparse
import time
import requests


def check_service(url):
    start = time.monotonic()

    try:
        response = requests.get(
            url,
            timeout=(3, 5),
            allow_redirects=False
        )

        latency = time.monotonic() - start

        return {
            "url": url,
            "healthy": response.status_code == 200,
            "status": response.status_code,
            "latency_ms": round(latency * 1000, 2)
        }

    except requests.RequestException:
        return {
            "url": url,
            "healthy": False,
            "status": None,
            "latency_ms": round(
                (time.monotonic() - start) * 1000,
                2
            )
        }


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("url")

    args = parser.parse_args()

    result = check_service(args.url)

    print(result)

    return 0 if result["healthy"] else 1


if __name__ == "__main__":
    raise SystemExit(main())
```

Start a local test server:

```bash
python -m http.server 8080 --bind 127.0.0.1
```

Run from another terminal:

```bash
python labs/health_checker.py http://localhost:8080/
```

Stop the server and repeat the health check.

Skills:

- HTTP requests.
- Latency measurement.
- Error handling.
- Availability checks.

---

## Lab 6 — Concurrent Multi-Service Monitoring

File: labs/multi_service_monitor.py

```python
from concurrent.futures import ThreadPoolExecutor
from health_checker import check_service

SERVICES = [
    "http://localhost:8080",
    "http://localhost:8081",
    "http://localhost:8082"
]


def main():
    with ThreadPoolExecutor(max_workers=5) as executor:
        results = list(
            executor.map(check_service, SERVICES)
        )

    for result in results:
        print(result)

    return 0 if all(
        result["healthy"] for result in results
    ) else 1


if __name__ == "__main__":
    raise SystemExit(main())
```

Skills:

- Reusable modules.
- Thread pools.
- Concurrent network checks.
- Failure aggregation.

---

## Lab 7 — JSON Infrastructure Report

File: labs/system_report.py

```python
import json
import socket
from datetime import datetime, timezone
import psutil

report = {
    "timestamp": datetime.now(timezone.utc).isoformat(),
    "hostname": socket.gethostname(),
    "cpu_percent": psutil.cpu_percent(interval=1),
    "memory_percent": psutil.virtual_memory().percent,
    "disk_percent": psutil.disk_usage("/").percent
}

with open("system_report.json", "w") as file:
    json.dump(report, file, indent=2)

print(json.dumps(report, indent=2))
```

Run:

```bash
python labs/system_report.py
```

Skills:

- JSON.
- System metrics.
- Structured operational reports.

---

## Lab 8 — Configurable Monitoring

File: config.yaml

```yaml
monitoring:
  cpu_threshold: 80
  memory_threshold: 85
  disk_threshold: 80
```

File: labs/config_monitor.py

```python
import yaml
import psutil

with open("config.yaml") as file:
    config = yaml.safe_load(file)

thresholds = config["monitoring"]

for threshold in thresholds.values():
    if not isinstance(threshold, (int, float)):
        raise ValueError("Threshold must be numeric")

    if not 0 <= threshold <= 100:
        raise ValueError("Invalid threshold")

metrics = {
    "cpu": psutil.cpu_percent(interval=1),
    "memory": psutil.virtual_memory().percent,
    "disk": psutil.disk_usage("/").percent
}

for name, value in metrics.items():
    threshold = thresholds[f"{name}_threshold"]

    status = "WARNING" if value >= threshold else "OK"

    print(f"{name}: {value:.2f}% {status}")
```

Skills:

- YAML.
- Configuration validation.
- Configurable automation.

---

## Lab 9 — Prometheus System Exporter

File: labs/metrics_exporter.py

```python
import time
import psutil

from prometheus_client import (
    Gauge,
    start_http_server
)

cpu = Gauge(
    "sre_host_cpu_usage_percent",
    "Host CPU utilization"
)

memory = Gauge(
    "sre_host_memory_usage_percent",
    "Host memory utilization"
)

disk = Gauge(
    "sre_host_disk_usage_percent",
    "Host disk utilization"
)

start_http_server(
    8000,
    addr="127.0.0.1"
)

while True:
    cpu.set(psutil.cpu_percent(interval=1))
    memory.set(psutil.virtual_memory().percent)
    disk.set(psutil.disk_usage("/").percent)

    time.sleep(5)
```

Run:

```bash
python labs/metrics_exporter.py
```

Inspect metrics:

```bash
curl http://localhost:8000/metrics
```

Prometheus configuration for a local installation:

```yaml
scrape_configs:
  - job_name: python-sre-exporter
    static_configs:
      - targets:
          - localhost:8000
```

Example PromQL:

```promql
sre_host_cpu_usage_percent
```

```promql
sre_host_memory_usage_percent > 85
```

```promql
sre_host_disk_usage_percent > 80
```

Adjust the listening address and network
configuration when Prometheus runs elsewhere.

Use Node Exporter for standard production
host metrics when appropriate.

---

## Lab 10 — Service Availability Exporter

File: labs/service_exporter.py

```python
import time
import requests

from prometheus_client import (
    Counter,
    Gauge,
    Histogram,
    start_http_server
)

SERVICES = {
    "frontend": "http://localhost:8080/",
    "backend": "http://localhost:8081/"
}

health = Gauge(
    "sre_service_healthy",
    "Service health",
    ["service"]
)

checks = Counter(
    "sre_service_checks_total",
    "Health check results",
    ["service", "result"]
)

duration = Histogram(
    "sre_service_check_duration_seconds",
    "Health check duration",
    ["service"]
)

start_http_server(8001, addr="127.0.0.1")

while True:
    for service, url in SERVICES.items():

        with duration.labels(service).time():
            try:
                response = requests.get(
                    url,
                    timeout=5,
                    allow_redirects=False
                )

                healthy = response.status_code == 200

            except requests.RequestException:
                healthy = False

        health.labels(service).set(int(healthy))

        checks.labels(
            service,
            "success" if healthy else "failure"
        ).inc()

    time.sleep(10)
```

Example PromQL:

```promql
sre_service_healthy == 0
```

```promql
histogram_quantile(
  0.95,
  sum by (le, service) (
    rate(sre_service_check_duration_seconds_bucket[5m])
  )
)
```

Probe success ratio:

```promql
sum by (service) (
  rate(sre_service_checks_total{result="success"}[5m])
)
/
sum by (service) (
  rate(sre_service_checks_total[5m])
)
```

Probe success ratio is not necessarily
the same as customer-facing request availability.

---

## Lab 11 — Prometheus Alerting Rules

File: monitoring/alerts.yml

```yaml
groups:
  - name: sre-python-alerts

    rules:
      - alert: ServiceUnavailable

        expr: sre_service_healthy == 0

        for: 2m

        labels:
          severity: critical

        annotations:
          summary: "Service health check failed"

      - alert: HighDiskUsage

        expr: sre_host_disk_usage_percent > 80

        for: 5m

        labels:
          severity: warning

        annotations:
          summary: "Disk usage exceeds threshold"
```

Also configure alerts for exporter unavailability.

Validate:

```bash
promtool check rules monitoring/alerts.yml
```

Skills:

- Python instrumentation.
- Prometheus.
- Alerting rules.
- Alertmanager integration.

---

## Lab 12 — Incident Diagnostics Collector

File: labs/incident_diagnostics.py

```python
import json
import subprocess
from datetime import datetime, timezone

COMMANDS = {
    "uptime": ["uptime"],
    "memory": ["free", "-h"],
    "disk": ["df", "-hT"],
    "network": ["ss", "-s"],
    "processes": [
        "ps", "-eo", "pid,comm,%cpu,%mem",
        "--sort=-%cpu"
    ]
}

report = {
    "timestamp": datetime.now(timezone.utc).isoformat(),
    "diagnostics": {}
}

for name, command in COMMANDS.items():

    try:
        result = subprocess.run(
            command,
            capture_output=True,
            text=True,
            timeout=10
        )

        report["diagnostics"][name] = {
            "returncode": result.returncode,
            "stdout": result.stdout[:20000],
            "stderr": result.stderr[:2000]
        }

    except (OSError, subprocess.TimeoutExpired) as error:
        report["diagnostics"][name] = {
            "error": str(error)
        }

with open("incident_report.json", "w") as file:
    json.dump(report, file, indent=2)

print("Incident report generated")
```

Run on Linux:

```bash
python labs/incident_diagnostics.py
```

Review reports for sensitive information
before sharing them.

Skills:

- Incident automation.
- System diagnostics.
- Subprocess management.
- Structured evidence collection.

---

## Lab 13 — Kubernetes Restart Report

File: labs/kubernetes_report.py

```python
import json

from kubernetes import client, config

config.load_kube_config()

api = client.CoreV1Api()

report = []

pods = api.list_namespaced_pod(
    namespace="default",
    _request_timeout=10
)

for pod in pods.items:

    for container in pod.status.container_statuses or []:

        if container.restart_count > 0:

            report.append({
                "namespace": pod.metadata.namespace,
                "pod": pod.metadata.name,
                "container": container.name,
                "restarts": container.restart_count,
                "ready": container.ready
            })

report.sort(
    key=lambda item: item["restarts"],
    reverse=True
)

print(json.dumps(report, indent=2))
```

Skills:

- Kubernetes API.
- Pod diagnostics.
- Data filtering.
- Operational reporting.

Extend the tool to include:

- OOMKilled.
- CrashLoopBackOff.
- ImagePullBackOff.
- Pending Pods.
- Node readiness.
- Deployment availability.

---

## Lab 14 — Database Backup Validation

File: labs/backup_validator.py

```python
import argparse
import time
from pathlib import Path

parser = argparse.ArgumentParser()

parser.add_argument("--directory", required=True)
parser.add_argument(
    "--max-age-hours",
    type=float,
    default=24
)

args = parser.parse_args()

directory = Path(args.directory)

if not directory.is_dir():
    raise SystemExit("Backup directory does not exist")

backups = [
    file for file in directory.glob("*.dump")
    if file.is_file() and not file.is_symlink()
]

if not backups:
    raise SystemExit("CRITICAL: No backups found")

latest = max(
    backups,
    key=lambda file: file.stat().st_mtime
)

metadata = latest.stat()

age_hours = (
    time.time() - metadata.st_mtime
) / 3600

print(f"Latest backup: {latest.name}")
print(f"Age: {age_hours:.2f} hours")
print(f"Size: {metadata.st_size} bytes")

if metadata.st_size == 0:
    raise SystemExit("CRITICAL: Empty backup")

if age_hours > args.max_age_hours:
    raise SystemExit("CRITICAL: Backup too old")

print("OK: Backup freshness and size checks passed")
```

Run:

```bash
python labs/backup_validator.py --directory ./backups
```

A recent nonempty backup is not necessarily recoverable.

Extend this lab with checksum validation
and an automated isolated restore test.

---

## Lab 15 — Controlled Self-Healing

File: labs/self_healing.py

```python
import argparse
import logging
import subprocess
import time

SERVICE = "sre-demo.service"

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s"
)


def service_state():
    result = subprocess.run(
        ["systemctl", "is-active", SERVICE],
        capture_output=True,
        text=True,
        timeout=10
    )

    return result.stdout.strip()


def main():
    parser = argparse.ArgumentParser()

    parser.add_argument(
        "--apply",
        action="store_true"
    )

    args = parser.parse_args()

    for attempt in range(3):

        state = service_state()

        if state == "active":
            logging.info("Service is active")
            return 0

        if state != "failed":
            logging.error(
                "Unexpected service state: %s",
                state
            )
            return 1

        if attempt < 2:
            time.sleep(5)

    if not args.apply:
        logging.warning(
            "Dry-run: Would restart %s",
            SERVICE
        )
        return 1

    logging.warning("Restarting %s", SERVICE)

    subprocess.run(
        ["systemctl", "restart", SERVICE],
        check=True,
        timeout=30
    )

    if service_state() == "active":
        logging.info("Service process recovered")
        return 0

    logging.error("Recovery failed")
    return 1


if __name__ == "__main__":
    try:
        raise SystemExit(main())

    except (
        OSError,
        subprocess.SubprocessError
    ):
        logging.exception("Remediation failed")
        raise SystemExit(1)
```

This lab requires a dedicated systemd test service.

Default behavior is dry-run.

Apply only in an isolated lab:

```bash
python labs/self_healing.py --apply
```

Production improvements required:

- Application-level health validation.
- Restart cooldown.
- Persistent attempt tracking.
- Concurrency locking.
- Maximum remediation attempts.
- Maintenance window awareness.
- Incident notification.
- Dependency health checks.
- Approval for high-impact actions.

Never restart a database primary blindly.

---

## Lab 16 — Canary Deployment Controller

Objective:

Build a Python tool that evaluates
the health of a canary deployment.

Example architecture:

    Stable Deployment
           |
    Production Traffic
           |
    Canary Deployment
           |
    Prometheus Metrics
           |
    Python Decision Engine
           |
    Promote / Hold / Rollback

Example decision function:

```python
def evaluate_canary(
    error_rate: float,
    p95_latency_ms: float,
    request_count: int
) -> str:

    if request_count < 100:
        return "HOLD"

    if error_rate > 0.01:
        return "ROLLBACK"

    if p95_latency_ms > 500:
        return "ROLLBACK"

    return "PROMOTE"
```

These thresholds are illustrative.

A production controller must also evaluate:

- Stable-version baseline.
- Minimum observation duration.
- Minimum traffic volume.
- Missing telemetry.
- Deployment readiness.
- Consecutive healthy observations.
- SLO impact.
- Rollback safety.

Recommended integration:

- Kubernetes API.
- Prometheus API.
- Argo Rollouts.
- GitOps.
- Alertmanager.

Do not implement automatic production promotion
using a single metric observation.

---

## Lab 17 — Prometheus API Integration

File: labs/prometheus_query.py

```python
import os
import requests

PROMETHEUS_URL = os.getenv(
    "PROMETHEUS_URL",
    "http://localhost:9090"
)

query = 'up'

response = requests.get(
    f"{PROMETHEUS_URL}/api/v1/query",
    params={"query": query},
    timeout=10
)

response.raise_for_status()

data = response.json()

if data.get("status") != "success":
    raise SystemExit("Prometheus query failed")

for result in data["data"]["result"]:
    print(
        result["metric"],
        result["value"]
    )
```

Skills:

- Prometheus HTTP API.
- JSON processing.
- Monitoring automation.
- Operational decision support.

---

## Lab 18 — AI-Assisted Incident Analysis

Objective:

Build an automation workflow that collects
incident evidence and generates a diagnostic summary.

Architecture:

    Prometheus Alert
           |
    Alertmanager Webhook
           |
    Python Incident Collector
           |
    Kubernetes / Logs / Metrics
           |
    Evidence Sanitization
           |
    AI Analysis
           |
    Human Review
           |
    Approved Remediation

Required safeguards:

- Remove credentials and sensitive data.
- Treat logs as untrusted input.
- Validate AI-generated recommendations.
- Restrict tool permissions.
- Require approval for modifying operations.
- Record operational actions.
- Prevent repeated remediation loops.

AI should assist incident investigation.

It should not receive unrestricted
production administrative privileges.

---

# Production Engineering

---

## 80. Recommended Repository Structure

```text
python-sre-toolkit/
├── README.md
├── pyproject.toml
├── requirements.txt
├── .gitignore
├── .env.example
├── Dockerfile
├── compose.yaml
├── config.yaml
├── src/
│   └── sre_toolkit/
│       ├── __init__.py
│       ├── cli.py
│       ├── config.py
│       ├── logging.py
│       ├── monitoring.py
│       ├── health.py
│       ├── diagnostics.py
│       ├── kubernetes_ops.py
│       ├── cloud_ops.py
│       ├── database_ops.py
│       ├── alerts.py
│       └── remediation.py
├── labs/
│   ├── disk_checker.py
│   ├── resource_monitor.py
│   ├── log_parser.py
│   ├── log_cleanup.py
│   ├── health_checker.py
│   ├── multi_service_monitor.py
│   ├── system_report.py
│   ├── config_monitor.py
│   ├── metrics_exporter.py
│   ├── service_exporter.py
│   ├── incident_diagnostics.py
│   ├── kubernetes_report.py
│   ├── backup_validator.py
│   ├── self_healing.py
│   └── prometheus_query.py
├── tests/
│   ├── test_monitoring.py
│   ├── test_health.py
│   ├── test_config.py
│   └── test_remediation.py
├── monitoring/
│   ├── prometheus.yml
│   ├── alerts.yml
│   └── grafana/
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── serviceaccount.yaml
│   └── rbac.yaml
├── runbooks/
│   ├── high-cpu.md
│   ├── disk-full.md
│   ├── service-unavailable.md
│   └── remediation-failed.md
└── .github/
    └── workflows/
        └── ci.yml
```

---

## 81. Git Ignore

Example .gitignore:

```gitignore
.venv/
__pycache__/
*.pyc
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/
.env
.env.*
!.env.example
*.log
*.pem
*.key
build/
dist/
*.egg-info/
```

Never commit credentials,
production diagnostic reports,
or sensitive infrastructure data.

---

## 82. Python Dockerfile

Example:

```dockerfile
FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

RUN useradd --create-home --uid 10001 sre

COPY labs/health_checker.py .

USER sre

ENTRYPOINT ["python", "health_checker.py"]
```

Build:

```bash
docker build -t sre-health-checker .
```

Run:

```bash
docker run --rm sre-health-checker http://example.com
```

For production:

- Pin dependencies.
- Use trusted base images.
- Scan images.
- Avoid root execution.
- Restrict privileges.
- Configure resource limits.

---

## 83. GitHub Actions CI

File: .github/workflows/ci.yml

```yaml
name: Python SRE CI

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install -r requirements.txt
          python -m pip install pytest ruff

      - name: Lint
        run: ruff check .

      - name: Test
        run: pytest -v
```

Action versions are illustrative.

Production pipelines should use
approved action versions or pinned commit SHAs.

---

## 84. Python Automation Troubleshooting

| Symptom | Investigation |
|---|---|
| ModuleNotFoundError | Check virtual environment and dependencies. |
| PermissionError | Check filesystem and API permissions. |
| Connection refused | Check listener and destination port. |
| Connection timeout | Check routing, firewall, and service health. |
| HTTP 401 | Check authentication credentials. |
| HTTP 403 | Check authorization and RBAC. |
| HTTP 429 | Check API rate limits and retry behavior. |
| JSONDecodeError | Validate response format and content. |
| KeyError | Validate input structure and required fields. |
| High memory usage | Investigate large collections and allocations. |
| Script hangs | Investigate missing timeouts and blocking operations. |
| Duplicate actions | Investigate idempotency and concurrent execution. |
| Repeated restarts | Investigate remediation limits and cooldowns. |
| Missing metrics | Check exporter, scraping, and network connectivity. |

---

## 85. Senior SRE Python Interview Questions

### What is Python?

A high-level, general-purpose programming language
commonly used for automation and application development.

### Why use Python instead of Bash?

Python is better suited for complex logic,
APIs, structured data, testing, and maintainable tools.

### What is dynamic typing?

Object types are determined at runtime rather than
being fixed by variable declarations.

### What is a virtual environment?

An isolated environment for Python project dependencies.

### What is the difference between a list and a tuple?

Lists are mutable; tuples are immutable.

### What is a dictionary?

A mapping that associates keys with values.

### What is a set?

A collection of unique elements.

### What is a generator?

A lazy iterator that produces values as needed.

### Why use generators for log processing?

They allow large files to be processed
without loading all records into memory.

### What is a decorator?

A callable that wraps or modifies another callable.

### What is a context manager?

A mechanism that manages resource acquisition
and cleanup through a defined context.

### What is a type hint?

An annotation describing an expected type.

### What is exception handling?

Handling runtime failures using controlled error paths.

### What is the difference between raise and return?

raise signals an exception;
return provides a normal function result.

### What is subprocess?

A standard library module for executing external programs.

### Why avoid shell=True with untrusted input?

It can introduce shell command injection vulnerabilities.

### What is the GIL?

A mechanism in traditional CPython builds
that limits simultaneous Python bytecode execution.

### What is the difference between threading and multiprocessing?

Threads share a process;
multiprocessing uses separate processes.

### What is asyncio?

A framework for cooperative asynchronous concurrency.

### What is an I/O-bound operation?

An operation primarily limited by external input/output.

### What is a CPU-bound operation?

An operation primarily limited by computation.

### What is a timeout?

A limit on how long an operation may wait.

### What is exponential backoff?

A retry strategy that progressively increases delays.

### What is jitter?

Random variation added to retry delays.

### What is idempotency?

Repeating an operation preserves the intended final state.

### What is mocking?

Replacing dependencies with controlled test objects.

### What is unit testing?

Testing an isolated component of software.

### What is structured logging?

Representing log events using machine-readable fields.

### What is a Prometheus exporter?

A service that exposes metrics for Prometheus scraping.

### What is a Counter?

A cumulative metric that increases except when reset.

### What is a Gauge?

A metric that can increase or decrease.

### What is a Histogram?

A metric that records distributions using buckets.

### How do you securely store API credentials?

Use secret managers, workload identity,
or securely injected runtime configuration.

### How do you monitor hundreds of endpoints?

Use bounded concurrency, connection reuse,
timeouts, and controlled retries.

### How do you make automation production-ready?

Add validation, testing, logging, timeouts,
security controls, and safe failure behavior.

### How do you prevent retry storms?

Use bounded retries, exponential backoff,
jitter, and concurrency limits.

### How do you prevent duplicate remediation?

Use idempotency, locking, cooldowns,
and persistent operation tracking.

### How do you troubleshoot a slow Python script?

Profile execution and inspect CPU,
memory, I/O, and external dependencies.

### How do you automate Kubernetes operations?

Use the Kubernetes Python client
with appropriate authentication and RBAC.

### How do you automate AWS operations?

Use Boto3 with IAM roles,
pagination, timeouts, and controlled retries.

### How do you test infrastructure automation?

Use unit tests, mocked dependencies,
integration environments, and failure injection.

### How do you design a self-healing system?

Detect persistent failures, validate conditions,
apply bounded remediation, and verify recovery.

### How do you integrate AI into SRE automation?

Collect sanitized evidence, generate recommendations,
validate outputs, and require appropriate approval.

---

## 86. Essential Python Libraries for SRE

| Library | Purpose |
|---|---|
| os | Operating system interfaces. |
| pathlib | Filesystem paths. |
| shutil | Filesystem utilities. |
| subprocess | External command execution. |
| sys | Interpreter and process interfaces. |
| argparse | Command-line interfaces. |
| logging | Application logging. |
| json | JSON processing. |
| re | Regular expressions. |
| datetime | Date and time handling. |
| time | Timing and sleep operations. |
| collections | Specialized collections. |
| dataclasses | Structured data classes. |
| typing | Type annotations. |
| threading | Thread-based concurrency. |
| asyncio | Asynchronous concurrency. |
| concurrent.futures | Thread and process executors. |
| tempfile | Temporary files and directories. |
| signal | Process signal handling. |
| socket | Network interfaces. |
| requests | HTTP requests. |
| aiohttp | Asynchronous HTTP requests. |
| psutil | System and process metrics. |
| PyYAML | YAML processing. |
| prometheus-client | Prometheus instrumentation. |
| kubernetes | Kubernetes API client. |
| boto3 | AWS SDK. |
| psycopg | PostgreSQL connectivity. |
| ibm_db | IBM Db2 connectivity. |
| pytest | Automated testing. |
| unittest.mock | Mocking dependencies. |
| pydantic | Data and configuration validation. |
| tenacity | Configurable retry behavior. |
| paramiko | SSH automation. |
| opentelemetry | Telemetry instrumentation. |

---

## 87. Senior SRE Python Skills Checklist

### Python Fundamentals

- [ ] Variables and data types.
- [ ] Lists, dictionaries, tuples, and sets.
- [ ] Conditionals and loops.
- [ ] Functions and modules.
- [ ] Type hints.
- [ ] Classes and dataclasses.
- [ ] Generators.
- [ ] Decorators.
- [ ] Context managers.

### System Automation

- [ ] Filesystem operations.
- [ ] Log processing.
- [ ] Subprocess execution.
- [ ] System metrics.
- [ ] Process monitoring.
- [ ] Environment variables.
- [ ] CLI development.
- [ ] Scheduling.
- [ ] Graceful shutdown.

### Production Engineering

- [ ] Exception handling.
- [ ] Structured logging.
- [ ] Timeouts.
- [ ] Retries and backoff.
- [ ] Idempotency.
- [ ] Dry-run operations.
- [ ] Concurrency control.
- [ ] Safe remediation.

### Infrastructure Integrations

- [ ] REST APIs.
- [ ] Kubernetes API.
- [ ] AWS SDK.
- [ ] Database connectivity.
- [ ] Object storage.
- [ ] Prometheus API.
- [ ] Slack integrations.

### Software Engineering

- [ ] Virtual environments.
- [ ] Dependency management.
- [ ] Unit testing.
- [ ] Mocking.
- [ ] Integration testing.
- [ ] Static analysis.
- [ ] Code formatting.
- [ ] Security scanning.
- [ ] CI/CD.
- [ ] Containerization.

### Advanced Automation

- [ ] Threading.
- [ ] Multiprocessing.
- [ ] Asyncio.
- [ ] Incident diagnostics.
- [ ] Backup validation.
- [ ] Canary evaluation.
- [ ] Self-healing.
- [ ] AI-assisted incident analysis.

---

## 88. Official Documentation

Python:

https://docs.python.org/3/

Python Packaging:

https://packaging.python.org/

Requests:

https://requests.readthedocs.io/

psutil:

https://psutil.readthedocs.io/

Pytest:

https://docs.pytest.org/

Ruff:

https://docs.astral.sh/ruff/

Kubernetes Python Client:

https://github.com/kubernetes-client/python

Boto3:

https://boto3.amazonaws.com/v1/documentation/api/latest/

Prometheus Python Client:

https://prometheus.github.io/client_python/

OpenTelemetry:

https://opentelemetry.io/docs/languages/python/

Google SRE Books:

https://sre.google/books/

---

## 89. Final Python Engineering Principles

- Write simple and readable code.
- Automate repetitive operational tasks.
- Prefer reusable functions.
- Validate all external inputs.
- Configure network and command timeouts.
- Handle expected failures explicitly.
- Use bounded retries.
- Avoid uncontrolled concurrency.
- Protect credentials.
- Test before deployment.
- Instrument automation.
- Collect evidence before remediation.
- Verify recovery after operational changes.
- Use least-privilege access.
- Design automation to fail safely.

A Senior SRE does not need to memorize
every Python library.

A Senior SRE must know how to transform
operational problems into reliable,
maintainable, observable, and secure automation.
