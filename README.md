# Architecture notes

Study notes on how a very large online shop could be built in the cloud, with diagrams for the login, order and search steps: [ARCHITECTURE.md](ARCHITECTURE.md).

**This is a design on paper. I have not built it**, and numbers in it, such as "3000 metrics/sec", are examples and not measurements.

A shop with a few hundred orders a day needs none of this. My real shop, [Phimart](https://github.com/Athaher-Sayem/Phimart), is one Django application with one database. I would split it only for a measured reason, for example when search or payments must grow separately from the rest.

## Licence

[MIT](LICENSE).
