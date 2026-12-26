# Changelog

## [Unreleased]

## [0.11.9] - 2026-12-26

### Added

`PaymentMethod` carries an optional `country`: the ISO 3166-1 alpha-2 country the gateway reports for a saved method, which is a card's issuing country or the country of the bank a debit is drawn on. A host can use it as evidence of where a consumer lives. It defaults to null, so gateways and hosts that do not set it are unchanged. `FakePaymentGateway::withMethodCountry()` sets it in tests.

## [0.11.8] - 2026-12-08

### Changes

The laravel-tax constraint now allows 0.25 (`^0.17 || ^0.18 || ^0.19 || ^0.20 || ^0.21 || ^0.22 || ^0.23 || ^0.24 || ^0.25`). Tax 0.25 reads register schema 2.11: per-item levies and percentage deposits go on the line as their own charges, and minimum-price rows are never charged. The engine uses neither, so nothing here changes; the gate passes against v0.25.2. Without it a host cannot load a register release on schema 2.11, which is what Cbox Tax publishes now.

## [0.11.7] - 2026-12-05

### Changes

The laravel-tax constraint now allows 0.24 (`^0.17 || ^0.18 || ^0.19 || ^0.20 || ^0.21 || ^0.22 || ^0.23 || ^0.24`). Tax 0.24 reads `vat: in_base_at_line_rate` on deposit rows and flags a deposit whose VAT treatment it does not know. The engine uses neither deposits nor rate limits, so nothing here changes; the gate passes against v0.24.0.

## [0.11.6] - 2026-11-23

### Changes

The laravel-tax constraint now allows 0.23 (`^0.17 || ^0.18 || ^0.19 || ^0.20 || ^0.21 || ^0.22 || ^0.23`). Tax 0.23 adds the margin scheme and the EU small-business exemption, and a `TaxTreatment::MarginScheme` case. The engine never matches on `TaxTreatment`, so nothing here changes; a host with an exhaustive `match` over it needs the new arm.

## [0.11.5] - 2026-11-14

### Changes

The laravel-tax constraint now allows 0.22 (`^0.17 || ^0.18 || ^0.19 || ^0.20 || ^0.21 || ^0.22`). Tax 0.22 reads the rest of register schema 2.8: separate state levies (admissions, communications, lodging) added as their own tax lines beside the sales tax, `read_unstated` records, and the new Hawaii and Connecticut remote-seller obligation dates. Additive for this package: the only signature changes are a trailing optional `taxType` on breakdown, component and authority value objects, none of which the engine constructs, so the engine runtime is unchanged from 0.11.4.

## [0.11.4] - 2026-11-13

### Changes

The laravel-tax constraint now allows 0.20 and 0.21 (`^0.17 || ^0.18 || ^0.19 || ^0.20 || ^0.21`). Tax 0.20 adds an opt-in trusted redirect for register downloads, and 0.21 reads register schema 2.8 (a share of the price, `TaxRate::$taxableShare`). Both are additive: nothing the engine calls changed, so the engine runtime is unchanged from 0.11.3.

## [0.11.3] - 2026-11-12

### Changes

The laravel-tax constraint now allows 0.19 (`^0.17 || ^0.18 || ^0.19`). Tax 0.19 is additive only (new `RegisterData`, `DocumentDataset`, `DatasetConformance` and `DatasetComparison` contracts), so the engine runtime is unchanged from 0.11.2.

## [0.11.2] - 2026-11-07

### Changes

Accept the Tax 0.18 authenticated-register release while retaining the existing 0.17 family. Engine runtime is unchanged from public 0.11.1.

### Upgrade

Tax ^0.17 || ^0.18 supports both families. Hosts selecting Tax 0.18 must configure its server-side register integration token before compiling a store. Consumer applications must lock an explicitly approved dependency graph.
