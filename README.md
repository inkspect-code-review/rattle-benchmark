# rattle-benchmark

A small box office written in [Rattle's Rust dialect](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/tests/dialect/README.md).
The demo processes four requests against a single 12-seat show.

Each adult can bring one child for free. Everyone needs a seat.
Adult tickets cost $24 each, or $20 each for groups of six or more paying adults.
A request either reserves the entire party or leaves the show unchanged.

## Follow a booking

- [main.rt](src/main.rt) creates the show and submits each party to [booking.rt](src/booking.rt).
- [party.rt](src/party.rt) validates the guest counts. [inventory.rt](src/inventory.rt) uses the seat count and [pricing.rt](src/pricing.rt) uses the paid ticket count.
- [receipt.rt](src/receipt.rt) displays the total and availability immediately after the sale.

## Run with Rattle

On x86-64 Linux, follow the [upstream compiler setup](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md#building-from-source).
The Bazel configuration expects the Anthropic repository at `../rattle` and its built compiler at `../rattle/rattle/build/rattle`.
From this repository, run

```sh
bazel test //:box_office_test
bazel run //:box_office
```
