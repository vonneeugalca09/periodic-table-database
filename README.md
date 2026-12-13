# Periodic Table Database

A Bash script that queries a PostgreSQL database for chemical elements. Built for the freeCodeCamp Relational Database certification.

## What it does
Run `./element.sh` with an atomic number, symbol, or element name, and it prints the element's name, symbol, type, atomic mass, melting point, and boiling point. If the element is missing, or no argument is given, it prints a clear message.

Example:
```
./element.sh 1
./element.sh He
./element.sh Lithium
```

## Built with
Bash, PostgreSQL, SQL

## Skills practiced
- Joining the `elements`, `properties`, and `types` tables
- Handling command-line arguments and input checks in Bash
- Cleaning and restructuring an existing database

## How to run
1. Create the database from `periodic_table.sql`.
2. Run `./element.sh <atomic number, symbol, or name>`.
