# Python E2E ETL Pipeline

This is an ETL pipeline that

- `Extracts` data from `PostgresDB` using `SQLalchemy`
- `Transform` using `Pandas`
- `Modelled` after OneBigTable model
- `Loaded` back to a DB as a datamart report

## Architecture

![architecture](./architecture.png)

## Requirements 

- Python 3.9 or higher
- A PostgresDB with data

## System Setup

1. Clone the Repo

``` bash
    git clone https://github.com/heiskabeer/techky-academy-demo
```

2. Create a virtual ENV

``` bash
 python -m venv venv
```

3. Activate the virtual ENV

4. Install the dependencies.

```bash
pip install -r requirements.txt
```