---
layout: page
title: Travel & Accomodation Booking Platform
description: A layered RESTful hotel booking API built with ASP.NET Core, EF Core, and SQL Server.
img:
importance: 1
category: work
related_publications: false
---

A RESTful API for an online hotel booking system, built with **ASP.NET Core Web API (.NET 10)**, **Entity Framework Core**, and **SQL Server**. It covers user authentication, hotel search with filters, room booking, reviews, featured deals, and admin management.

**Code:** [github.com/jorgearayac/Travel-Accomodation-Booking-Platform](https://github.com/jorgearayac/Travel-Accomodation-Booking-Platform)

### Architecture

The project follows a layered architecture:

```
Controller → Service → Repository → DbContext (SQL Server)
```

- **Result pattern** — services return `Result<T>` instead of throwing exceptions; controllers translate results to HTTP responses via a shared `ApiControllerBase.ToProblem()` helper.
- **Generic repository pattern** — base CRUD operations shared across entities via `Repository<T>`.
- **Dependency injection** throughout, with DI registration centralized in `Extensions/`.
- **DTO pattern** — domain models are never exposed directly; all API contracts use DTOs.
- **Price snapshotting** — room price is captured at booking time (`BookingRoom.PriceAtBooking`).
- **Transactional booking** — room availability updates and booking creation are wrapped in a single DB transaction.
- **DB-level integrity** — business rules (date ranges, positive prices, uniqueness) are enforced with SQL check constraints and unique indexes, in addition to application validation.

### Features

- JWT Bearer authentication with role-based access (`User` / `Admin`) and BCrypt password hashing.
- Hotel search with filters: price range, star rating, room type, check-in/out dates, guest and room counts, with pagination.
- Booking, reviews, featured deals, and admin management endpoints (cities, hotels, rooms, images).
- RFC 9457 `ProblemDetails` error responses.
- Swagger / OpenAPI documentation.

### Testing

Unit tested with **xUnit** and **Moq**, covering authentication, booking (date validation, price calculation, room availability), and review services (duplicate prevention, ownership validation).

<div class="caption">
This project is still under active development — this page will be updated as new features land.
</div>
