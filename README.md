# Wayrung

**A simple point-of-sale and management system for small food stalls (*warung*), built for both cashiers and owners.**

Wayrung helps a warung run its daily operations in one place: cashiers ring up orders quickly, while owners manage the menu, keep track of stock, and review sales performance.

> Final project for the **Golang Vibe Coding Bootcamp**.

---

## Features

- **Point of Sale (POS)** – create and process customer transactions at the counter.
- **Menu & product management** – add, edit, and remove menu items and products.
- **Stock management** – track inventory levels for your products.
- **Sales reports & owner dashboard** – review sales performance at a glance.
- **Role-based access** – separate **Owner** and **Cashier** roles, each with their own permissions.
<!-- TODO: verify what each role can access, and confirm the auth method (check go.mod for golang-jwt). -->

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | [Next.js](https://nextjs.org/) |
| Backend | [Go](https://go.dev/) with [Gin](https://gin-gonic.com/) |
| ORM | [GORM](https://gorm.io/) |
| Database | [PostgreSQL](https://www.postgresql.org/) |

---

## Project Structure

```
Wayrung/
├── backend-wayrung/    # Go (Gin + GORM) REST API
├── frontend-wayrung/   # Next.js web application
├── openspec/           # Feature specifications used during development
└── .claude/            # Claude Code project configuration
```

| Folder | Details |
| --- | --- |
| [`backend-wayrung`](./backend-wayrung) | Setup, environment variables, and API docs → see its [README](./backend-wayrung/README.md) |
| [`frontend-wayrung`](./frontend-wayrung) | Setup, environment variables, and build → see its [README](./frontend-wayrung/README.md) |

<!-- TODO: confirm what openspec/ and .claude/ contain and adjust if needed. -->

---

## Quick Start

You need [Go](https://go.dev/dl/), [Node.js](https://nodejs.org/), and [PostgreSQL](https://www.postgresql.org/download/) installed.

```bash
# 1. Clone the repository
git clone https://github.com/FaudinCahyoW/Wayrung.git
cd Wayrung
```

Then start the two parts, **backend first**:

1. **Backend** – follow [`backend-wayrung/README.md`](./backend-wayrung/README.md) to set up the database and run the API.
2. **Frontend** – follow [`frontend-wayrung/README.md`](./frontend-wayrung/README.md) to point the app at the API and start it.

Once both are running, open [http://localhost:3000](http://localhost:3000).
<!-- TODO: verify the frontend port and that this order works. -->

---

## Development Approach

Wayrung was built as part of a vibe coding bootcamp, using an AI-assisted, spec-driven workflow. Feature specifications live in the [`openspec/`](./openspec) folder.

---

## Roadmap

- [ ] Deploy the backend and database to a cloud provider
- [ ] Add automated tests
- [ ] Receipt printing
<!-- TODO: edit or replace with your real plans. -->

---

## License

<!-- TODO: add a LICENSE file (e.g. MIT) or remove this section. -->
This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

---

## Author

**Faudin Cahyo W** – [@FaudinCahyoW](https://github.com/FaudinCahyoW)
