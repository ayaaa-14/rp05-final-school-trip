## About
A school trip bus booking rule system that helps students book seats and ensures unconfirmed bookings without parental consent are cancelled after 48 hours.


# School Trip Seat Booking

A simple Python rule checker for managing school trip seat bookings, deadlines, and parental consent holds.

## How to use it
The booking rules are in `rules.py`:
- **Seat limit:** Maximum 45 seats per trip.
- **Booking deadline:** Bookings close 3 days before the trip.
- **Parental consent hold:** Pending bookings are held for 48 hours awaiting parental consent.

To run the tests (`TC1`–`TC5`):

```
pip install pytest
python -m pytest
```

## How to add a change
1. Create a new branch from `main`.
2. Make your changes and commit them.
3. Open a Pull Request for review by a teammate.
4. Once approved, merge the Pull Request into `main`.

## Team (`sada`)
- **ayaaa-14**
- **yaraqueen**
- **jnaa35145-hue**
- **queennraheel**
