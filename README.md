# Intelligent query on Movies

This application is a RESTAPI that a user can call to ask movie questions in natural languages (eg. "Make a recommendation for a film from 2010", "Who is the director of Memento?") and the system will retrieve structured data about movies and respond leveraging conversational LLM.

## Table of content
- [Installation](#installation)
- [Execution / Usage](#execution--usage)

## Requirements

- python3.11+
- SQLite
- OpenAI API ?

## Installation
Get SQLite: [Download SQLite](https://www.sqlite.org/download.html)

Clone the repos

```sh
git clone 
```

## Execution / Usage

Create virtual environment and activate it

```sh
python3 -m venv .venv
```

MacOS/Linux
```sh
source .venv/bin/activate
```

Windows
```sh
.venv/Script/activate
```

Install dependencies
```sh
pip install -r requirements.txt
```

## Swagger

You can access the swagger to test the endpoints directly from you browser by following when it is running http://localhost:8000/docs.

