# .NET E-commerce Request Pipeline

This checklist tracks the work to add an ASP.NET Core API for the existing Lootify storefront.

## Phases

- [x] **1. Inspect and plan** — Map current frontend routes, response shapes, and backend responsibilities.
- [x] **2. Build the application pipeline** — Add the .NET project, exception and request logging middleware, routing, CORS, endpoint binding, validation, service logic, and JSON responses.
- [x] **3. Implement e-commerce flows** — Add product and category listing, cart management, and server-calculated order checkout with in-memory state.
- [x] **4. Integrate and document** — Keep the frontend API contract, add .NET run instructions, and document the pipeline and endpoints.
- [ ] **5. Build and exercise the API** — Run `dotnet build` and verify the manual API and storefront checks. This phase remains open until run with an installed .NET SDK.

## Request Flow

`HTTP request → request logging → exception middleware → endpoint routing → CORS → route/model binding → validation → e-commerce service → JSON response`

## Run

From `backend/dotnet/`, run `dotnet run --urls http://localhost:3000`. Then serve the repository root with `python -m http.server 5500` and visit `http://localhost:5500`. State is in memory and resets when the API process restarts.
