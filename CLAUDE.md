# FCT-Track (working name)

Position tracking and scheduling for FAA Contract Towers (FCTs). Reality Aviation product, separate from SIA.

The full MVP spec lives in the claude.ai Reality Aviation project ("FCT Facility Management System — MVP Spec"). Key points:

- **Not the official record.** The FAA paper/PDF position log stays the record; this is an awareness and monitoring tool.
- **Multi-tenant:** contractor → facility → positions / employees / schedules. Every facility-owned row is scoped to a facility.
- **Times:** store everything in UTC; each facility has its own time zone and hours of operation. Display local and Zulu.
- **Positions:** one controller can hold several positions at once (combined). Time on position counts toward every position held.
- **Tower board:** controllers identify with name + 6-digit PIN (hashed). No badges.
- **Audit:** every relief, combine, correction, schedule and setup change is written to the audit log with old and new values.
- **Development data:** a fake facility (made-up ICAO-style ID), open 0700–2100 local. Use only fake people.

## Stack
Laravel 13, PHP 8.3+, PostgreSQL, Livewire 4. Docker + Caddy on the VPS (same host as SIA for now).

## Working rules
- Keep the product name out of code identifiers, table names and folder names; it is likely to change. Use `config('app.name')` for display.
- Run `php artisan test` before every commit.
- The repo is `beals-tyler/fct-track`. Tyler mirrors it to the Reality-Aviation org himself; never push anywhere else.
