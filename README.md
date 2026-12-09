# Cash Register

A Python `CashRegister` class that simulates a cash register for an e-commerce site.

## Features

- Add items with a price and quantity
- Apply a percentage discount (an integer from 0 to 100)
- Void the last transaction

## Usage

```python
from lib.cash_register import CashRegister

register = CashRegister(20)
register.add_item("shirt", 50, 2)
register.add_item("hat", 10)
register.apply_discount()
register.void_last_transaction()
```

## Running the tests

```bash
pipenv install
pipenv shell
pytest
```

## Screenshot

![tests passing](king.png)

## Author

Eugene Osano Ogero
