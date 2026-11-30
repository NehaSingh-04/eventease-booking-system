<div align="center">
<img width="100%" alt="Pink header" src="https://capsule-render.vercel.app/api?type=waving&color=F7B6C8&height=100&section=header" />

# EventEase ♡

### Event, Venue & Booking Management System

![C#](https://img.shields.io/badge/C%23-F7B6C8?style=for-the-badge)
![.NET 8](https://img.shields.io/badge/.NET_8-E8D7FF?style=for-the-badge)
![Azure](https://img.shields.io/badge/Microsoft_Azure-F7B6C8?style=for-the-badge)
![SQL Server](https://img.shields.io/badge/SQL_Server-E8D7FF?style=for-the-badge)
</div>

## ౨ৎ Overview

EventEase is an ASP.NET Core MVC university project for managing events, venues and bookings, with SQL Server and Azure Blob Storage integration.

## ✧ Features

- Manage events, venues and bookings using CRUD operations.
- Check venue availability and browse consolidated bookings.
- Filter bookings and events.
- Upload images to Azure Blob Storage.

## ♡ Technology stack

C#, .NET 8, ASP.NET Core MVC, Entity Framework Core, SQL Server, Azure Blob Storage.

## ✦ Application Architecture

The project follows the Model-View-Controller (MVC) pattern:

| Component | Responsibility |
| --- | --- |
| Controllers | Event, venue and booking requests |
| Models | Application entities and database context |
| Views | Razor user interfaces |
| Services | Azure Blob Storage integration |
| Migrations | Database schema changes |

## Getting started

Install the .NET 8 SDK and provide a SQL Server database. For image uploads, provide an Azure Storage account and a container suitable for public, non-sensitive event images. The original upload service uses public blob access; do not use it for private data. Azure must permit that access for uploads to work as originally designed.

From the repository root:

```bash
cd EventEaseBookingSystem
dotnet restore
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "YOUR_SQL_SERVER_CONNECTION_STRING"
dotnet user-secrets set "AzureStorage:ConnectionString" "YOUR_STORAGE_CONNECTION_STRING"
dotnet user-secrets set "AzureStorage:ContainerName" "eventimages"
dotnet run
```

The placeholders above must be replaced locally. Never commit real credentials. For hosted deployments, use environment variables `ConnectionStrings__DefaultConnection` and `AzureStorage__ConnectionString` instead.

Database schema: the original EF Core migrations are retained. Review them against your database before applying migrations; the original project may require an existing compatible schema.

## ୨୧ Project background

Developed for a university Cloud Development module during my studies in Application Development. This portfolio copy removes generated build output and private deployment settings.

## Author

**Neha Singh** · [LinkedIn](https://www.linkedin.com/in/neha-singh12/) · [GitHub](https://github.com/NehaSingh-04)

<div align="center">
<img width="100%" alt="Pink footer" src="https://capsule-render.vercel.app/api?type=waving&color=F7B6C8&height=80&section=footer" />
</div>
