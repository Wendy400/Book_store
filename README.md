# Book Store

A simple Python Object-Oriented Programming (OOP) exercise modeling `Book` and `Coffee` objects with property validation and custom instance methods.

## Features

- **`Book` Class**
  - **Attributes:** `title`, `page_count` (validated via `@property` to ensure it is an integer).
  - **Methods:** `turn_page()` — prints `"Flipping the page...wow, you read fast!"`.
- **`Coffee` Class**
  - **Attributes:** `size` (validated via `@property` to be `"Small"`, `"Medium"`, or `"Large"`), `price`.
  - **Methods:** `tip()` — prints `"This coffee is great, here's a tip!"` and increases `price` by `1`.

## Project Structure

```text
Book_store/
├── Pipfile
├── Pipfile.lock
├── lib/              # Source code containing Book and Coffee models
└── testing/          # Automated test suite
```
*(Note: Adjust folder names above if your model or test files are located directly in the root directory.)*

## Setup & Installation

1. **Clone the repository and navigate into the project folder:**
   ```bash
   cd Book_store
   ```

2. **Install dependencies using `pipenv`:**
   ```bash
   pipenv install
   ```

3. **Activate the virtual environment:**
   ```bash
   pipenv shell
   ```

## Running Tests

With the virtual environment active, run the test suite using `pytest`:

```bash
pytest
```

Or run it directly without entering the shell:

```bash
pipenv run pytest
```