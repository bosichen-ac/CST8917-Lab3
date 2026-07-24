# CST8917 Lab3: FleetBook — Vehicle Booking with Service Bus, Logic Apps & Functions

Name: Bosi Chen\
Student Number: 041040774\
Course: CST8917 - Serverless Applications | Spring/Summer 2026

---

## Demo Video

[🎥 Demo Video Link](https://youtu.be/GQsj-QjCDmY)

---

## Instructions

### Azure Resources

This project uses the following Azure services:

| Service                      | Purpose                                                                                                                                                                             |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Azure Service Bus (Standard) | Receives booking requests through a queue and publishes booking results to a topic with filtered subscriptions.                                                                     |
| Azure Logic App              | Orchestrates the booking workflow by reading queue messages, calling the Azure Function, sending confirmation or rejection emails, and publishing results to the Service Bus topic. |
| Azure Function App           | Evaluates vehicle availability, calculates pricing, and returns the booking decision.                                                                                               |

### Local testing

Clone the repository.

```bash
git clone https://github.com/bosichen-ac/CST8917-Lab3
cd CST8917-Lab3
```

Create a virtual environment.

```bash
python -m venv .venv
source .venv/bin/activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Copy the example settings.

```bash
cp local.settings.example.json local.settings.json
```

Set the `AzureWebJobsStorage` value to `UseDevelopmentStorage=true`.

Start Azurite.

Run the Function App.

```bash
func start
```

Use the `test-function.http` to test Azure functions.


## AI Disclosure

Used ChatGPT to assist with documentation writing.