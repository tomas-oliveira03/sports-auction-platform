<div align="center">

<img src="ProjectCode/BlazorApp1/BlazorApp1/wwwroot/images/logo.png" alt="Match Worn Items logo" width="140">

# Match Worn Items

**A web auction platform for match-worn sports memorabilia, built with Blazor and SQL Server.**

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![Blazor Server](https://img.shields.io/badge/Blazor-Interactive_Server-512BD4?logo=blazor&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-database-CC2927)
![Dapper](https://img.shields.io/badge/Dapper-2.1.28-2C3E50)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)

</div>

Match Worn Items lets people sell and bid on shirts, balls, equipment and other items used by athletes. Sellers list an item with a valid authentication number, buyers bid or pay the "buy now" price, and prices and countdowns refresh on screen while the auction runs.

It was developed by a team of four for the *Computer Labs 4* course at the University of Minho (Universidade do Minho), with a **final grade of 16/20**.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Database](#database)
- [Pages](#pages)
- [Design Mockups](#design-mockups)
- [Known Limitations](#known-limitations)
- [Authors](#authors)

## Features

- **Accounts:** registration with format and uniqueness checks on email, phone number and bank account number (NIB), plus login and logout.
- **Auction listing:** active auctions from other sellers, filtered by category (Shirts, Utensils, Balls, Others), 12 per page.
- **Bidding:** a one-click bid at the next minimum amount, or a custom bid between that minimum and the "buy now" price.
- **Buy now:** a bid equal to the "buy now" price closes the auction immediately as sold.
- **Refreshing data:** auction pages reload from the database every 0.5 to 1 second, so new bids and the time left appear without a page refresh.
- **Selling:** listings with an image upload (JPG, PNG or WebP, up to 500 KB), prices, minimum increment and closing date.
- **Item authentication:** a listing is only accepted if its 6-digit authentication number is in the list of valid numbers and has not been used before.
- **Personal pages:** your auctions (Sold, Pending or Expired), your bids (Winning, Outbid or Lost) and the auctions you won, with payment instructions.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language and runtime | C# on .NET 8 |
| Web framework | ASP.NET Core, Blazor with interactive server rendering |
| Interface | Razor components, HTML, CSS, Bootstrap 5 |
| Data access | Dapper 2.1.28, System.Data.SqlClient 4.8.6 |
| Database | Microsoft SQL Server |

## Architecture

The application is a single ASP.NET Core project. UI events travel from the browser to the server over the Blazor connection, and the server queries the database with parameterised SQL.

```mermaid
flowchart LR
    Browser <-->|Blazor connection| Pages[Razor pages]
    Pages --> Queries[DatabaseQueries]
    Pages --> Models[Domain classes]
    Queries --> Access[SqlDataAccess with Dapper]
    Access --> DB[(SQL Server)]
```

| Part | Responsibility |
| --- | --- |
| `Components/Pages` | Pages, form validation and periodic refresh |
| `Components/Code` | Domain classes, pagination, refresh flags and all SQL queries |
| `DataLibrary` | `ISqlDataAccess` and its Dapper implementation |
| `wwwroot` | Stylesheets and images, including uploaded item images |

The domain classes and the database use Portuguese names: `Leilao` (auction), `Licitacao` (bid), `Utilizador` (user) and `Categoria` (category).

## Project Structure

```text
.
├── DB-Queries/
│   ├── Criação.sql              # Creates the tables
│   └── Povoamento.sql           # Inserts sample data
├── ProjectCode/BlazorApp1/
│   ├── BlazorApp1.sln
│   └── BlazorApp1/
│       ├── Components/
│       │   ├── Code/            # Domain classes and queries
│       │   ├── Layout/          # Main layout
│       │   └── Pages/           # Application pages
│       ├── DataLibrary/         # Database access
│       ├── Properties/          # Launch profiles
│       ├── wwwroot/             # CSS and images
│       ├── Program.cs           # Entry point
│       └── appsettings.json     # Connection string
└── mockups/                     # Interface designs
```

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server, either installed locally or running in [Docker](https://docs.docker.com/get-started/get-docker/)

The commands below use Bash and run SQL Server in Docker. With your own SQL Server, skip step 2, create a database named `MatchWornItems`, run the two scripts in [Database](#database), and use your own connection string in step 4.

### 1. Clone the repository

```bash
git clone https://github.com/tomas-oliveira03/Sports-Auction-Dotnet-Webapp.git
cd Sports-Auction-Dotnet-Webapp
```

### 2. Start SQL Server

Choose your own strong password and keep the same terminal open for the next steps.

```bash
export DB_PASSWORD='Choose_A_Strong_1'
docker run -d --name match-worn-sql -p 1433:1433 \
  -e ACCEPT_EULA=Y -e MSSQL_SA_PASSWORD="$DB_PASSWORD" \
  mcr.microsoft.com/mssql/server:2022-latest
```

### 3. Create and fill the database

SQL Server needs some time to start, from a few seconds to a few minutes on slower machines. If the first `sqlcmd` command fails, wait and run it again.

```bash
docker cp DB-Queries match-worn-sql:/tmp/db
run_sql() { docker exec match-worn-sql /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P "$DB_PASSWORD" "$@"; }

run_sql -Q "CREATE DATABASE MatchWornItems"
run_sql -i "/tmp/db/Criação.sql"
run_sql -i /tmp/db/Povoamento.sql
```

The sample auctions closed in January 2024. Extend them **before opening the application**, otherwise they are marked as ended on the first visit and the listing is empty:

```bash
run_sql -d MatchWornItems -Q "UPDATE ArtigoLeilao SET DataFinalizacaoLeilao = DATEADD(DAY, 30, GETDATE()) WHERE EstadoLeilao = 'A decorrer'"
```

### 4. Run the application

```bash
export ConnectionStrings__DefaultConnection="Server=localhost,1433;Database=MatchWornItems;User Id=sa;Password=$DB_PASSWORD;TrustServerCertificate=True"
cd ProjectCode/BlazorApp1/BlazorApp1
dotnet run --launch-profile http
```

Open <http://localhost:5249> and create an account, or log in with one of the fictional users in [`Povoamento.sql`](DB-Queries/Povoamento.sql). To list an item, use a number from the `NumeroAutenticacaoValido` table that no auction uses yet, such as `920384`.

## Configuration

| Setting | Where | Purpose |
| --- | --- | --- |
| `ConnectionStrings:DefaultConnection` | [`appsettings.json`](ProjectCode/BlazorApp1/BlazorApp1/appsettings.json) or the `ConnectionStrings__DefaultConnection` environment variable | SQL Server connection |
| `applicationUrl` | [`launchSettings.json`](ProjectCode/BlazorApp1/BlazorApp1/Properties/launchSettings.json) | Local addresses: `http://localhost:5249` and `https://localhost:7284` |

The connection string in `appsettings.json` points to a development machine, so you need to replace or override it. The environment variable takes priority and keeps passwords out of the repository.

## Database

Run the scripts in this order, after creating the `MatchWornItems` database:

1. [`Criação.sql`](DB-Queries/Cria%C3%A7%C3%A3o.sql) creates the tables.
2. [`Povoamento.sql`](DB-Queries/Povoamento.sql) adds 4 categories, 30 users, 23 auctions, 10 bids and 50 authentication number entries.

| Table | Contents |
| --- | --- |
| `Utilizador` | Users, identified by their bank account number (NIB) |
| `Categoria` | Item categories |
| `ArtigoLeilao` | Items and their auctions: prices, closing date, seller and state |
| `Licitacao` | Bids, linked to a user and an auction |
| `NumeroAutenticacaoValido` | Authentication numbers accepted for new listings |

An auction is `A decorrer` (running), `Vendido` (sold) or `Expirado` (ended without bids).

## Pages

| Route | Page |
| --- | --- |
| `/` | Welcome page |
| `/login`, `/signup` | Login and registration |
| `/{userID}/{category}/auctions/{page?}` | Active auctions, where category `0` shows all |
| `/{userID}/buyMenu/{auctionID}` | Item details and bidding |
| `/{userID}/addItem` | New listing |
| `/{userID}/myAuctions/{page?}` | Auctions you created |
| `/{userID}/myBids/{page?}` | Auctions you bid on |
| `/{userID}/auctionsWon/{page?}` | Auctions you won |
| `/{userID}/itemSold/{auctionID}` | Delivery details for a sold item |
| `/{userID}/itemWon/{auctionID}` | Payment details for an item you won |

## Design Mockups

These are the original interface designs, not screenshots. The final application differs in some details.

| Auction listing | Bidding |
| --- | --- |
| ![Mockup of the auction listing](mockups/Main%20Menu.png) | ![Mockup of the bidding page](mockups/Make%20Bid.png) |
| **New listing** | **My bids** |
| ![Mockup of the new listing form](mockups/AddItem.png) | ![Mockup of the bids page](mockups/MyBids.png) |

All designs are in the [`mockups`](mockups) folder.

## Known Limitations

This is an academic project and is not ready for production:

- Passwords are stored in plain text.
- There are no session cookies or tokens. The user ID is part of the URL, and login state is a flag in the database, so anyone with the URL of a logged-in user can open that account.
- An auction that reaches its closing date is only marked as sold or expired when someone opens a listing that includes it.
- Payment and delivery are shown as instructions; no payment is processed.
- There are no automated tests.

## Authors

Developed by students of Universidade do Minho:

| Name | GitHub |
| --- | --- |
| João Gomes Dias de Faria | [@JoaoGDFaria](https://github.com/JoaoGDFaria) |
| Tomás Barbosa Oliveira | [@tomas-oliveira03](https://github.com/tomas-oliveira03) |
| Hugo António Ramos | [@hramos04](https://github.com/hramos04) |
| Diogo Pinto Araújo | [@diogoaraujo017](https://github.com/diogoaraujo017) |
