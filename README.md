# tapsilat-zig

Zig client library for the [Tapsilat](https://tapsilat.com) payment API.

## Requirements

- Zig **0.17.0** or later

## Installation

Add `tapsilat-zig` as a dependency in your `build.zig.zon`:

```zig
.dependencies = .{
    .tapsilat = .{
        .url = "https://github.com/tapsilat/tapsilat-zig/archive/refs/heads/main.tar.gz",
        // Run `zig fetch` to get the hash:
        // zig fetch https://github.com/tapsilat/tapsilat-zig/archive/refs/heads/main.tar.gz
        .hash = "...",
    },
},
```

Then add the module import in your `build.zig`:

```zig
const tapsilat_dep = b.dependency("tapsilat", .{
    .target = target,
    .optimize = optimize,
});
exe.root_module.addImport("tapsilat", tapsilat_dep.module("tapsilat"));
```

## Quick Start

```zig
const std = @import("std");
const tapsilat = @import("tapsilat");

pub fn main(init: std.process.Init) !void {
    var client = tapsilat.Client.init(init.gpa, init.io, .{
        .api_key = "YOUR_API_KEY",
        // Optional; defaults to https://panel.tapsilat.dev/api/v1
        .base_url = "https://panel.tapsilat.dev/api/v1",
    });
    defer client.deinit();

    const response = client.createOrder(.{
        .amount = 5,
        .currency = "TRY",
        .locale = "tr",
        .conversation_id = "order-0001",
        .buyer = .{
            .name = "John",
            .surname = "Doe",
            .email = "john@example.com",
            .gsm_number = "+90 555 123 45 67", // cleaned to +905551234567
        },
        .basket_items = &.{.{ .id = "item-1", .name = "Product", .category1 = "General", .price = 5, .item_type = "PHYSICAL" }},
        .redirect_success_url = "https://shop.example/success",
    }) catch |err| {
        if (client.last_api_error) |api_error| {
            std.debug.print("{f}\n", .{api_error});
        } else {
            std.debug.print("error: {t}\n", .{err});
        }
        return;
    };
    defer response.deinit();

    std.debug.print("reference: {s}, checkout: {s}\n", .{
        response.value.reference_id orelse "-",
        response.value.checkout_url orelse "-",
    });
}
```

## Usage

`Client.init(allocator, io, config)` takes the allocator and `std.Io` used for requests. The client
is not thread safe.

Calls return `std.json.Parsed(T)`; call `deinit` on the result to free it. Optional request fields
left `null` are omitted from the request body, and every response field is optional because the
server omits empty values.

Services are reached through accessors on the client:

| Accessor | Covers |
|---|---|
| `client.orders()` | Orders, lists with filters, status, payments, transactions, charge, refunds, payment terms, callback and related-order updates |
| `client.cards()` | Card installments, the installment table and saved cards (tokenization) |
| `client.organization()` | Settings, currencies, currency presets, users, user tokens and sub-organizations |
| `client.submerchants()` | Submerchants, settlement approval, payment item updates and payout events |
| `client.vpos()` | Virtual POS, acquirers, card schemes, templates and VPOS submerchants |
| `client.subscriptions()` | Subscriptions |
| `client.marketplace()` | Marketplace sellers, payouts, payout operations and policies (API v2) |
| `client.elements()` | Tapsilat Elements sessions for the native card sheet: create, get and cancel |

```zig
const order = try client.orders().get("reference-id");
defer order.deinit();

const page = try client.orders().list(.{ .page = 1, .per_page = 50, .start_date = "2026-01-01", .status = 3 });
defer page.deinit();

const charged = try client.orders().charge(.{ .order_reference_id = "reference-id" });
defer charged.deinit();

const options = try client.cards().getInstallments(.{ .bin = "54066200", .amount = 1000, .currency = "TRY" });
defer options.deinit();

// Payment terms: order_id is the order's ID, not its reference ID; dates use YYYY-MM-DD
const term = try client.orders().createTerm(.{ .order_id = "order-id", .required = true, .amount = 50, .due_date = "2026-02-01" });
defer term.deinit();
```

Payment terms sent with an order need a `due_date`, and their dates are RFC3339 timestamps such
as `"2026-01-15T00:00:00Z"`.

A VPOS update replaces the whole configuration: read it with `client.vpos().get` and send every
field back.

### Marketplace (API v2)

Marketplace calls use the `/api/v2` URL derived from `base_url`. Seller and payout revisions are
opaque strings: send them back exactly as received.

```zig
const seller = try client.marketplace().getSubmerchant("seller-id");
defer seller.deinit();
const updated = try client.marketplace().updateSubmerchant("seller-id", .{ .name = "New name", .revision = seller.value.revision.? });
defer updated.deinit();

// The approval policy currency must be a UUID; a unit such as "TRY" is resolved for you
try client.marketplace().createApprovalPolicy(.{ .name = "Large orders", .min_amount = "1000", .currency_id = "TRY", .mode = "manual" });
```

Currency references are otherwise sent as given; the server resolves units. Use
`client.resolveCurrencyId(allocator, "TRY")` where a UUID is required.

### Tapsilat Elements sessions

Tapsilat Elements is the native Android and iOS card sheet. Your backend creates a session with
its secret API key and passes only the session's `client_secret` to the app, which opens the sheet
with it. Card data goes from the sheet to Tapsilat encrypted and never reaches your backend.

```zig
const created = try client.elements().createSession(.{
    .purpose = @tagName(tapsilat.ElementsPurpose.pay),
    .order_reference_id = "reference-id",
    .save_card = true,
});
defer created.deinit();
// Return created.value.id and created.value.client_secret to your app. Do not log or store the secret.

// Later, read the outcome on your backend instead of trusting the app
const outcome = try client.elements().getSession(session_id);
defer outcome.deinit();
if (outcome.value.knownStatus() == .succeeded) {
    // fulfil the order; outcome.value.card has the brand, last4 and expiry
}
```

| Call | Route | Returns |
|---|---|---|
| `client.elements().createSession(request)` | `POST /elements/sessions` | `ElementsSessionWithSecret` |
| `client.elements().getSession(id)` | `GET /elements/sessions/{id}` | `ElementsSession` |
| `client.elements().cancelSession(id)` | `POST /elements/sessions/{id}/cancel` | `ElementsSession` |

A `pay` session needs `order_reference_id`. A `tokenize` session saves a card for `user_id`, with
`mode` set to `ElementsMode.secure.code()` (3D Secure), `.half_secure` or `.non_secure`.
`cancelSession` cancels a session that is still waiting for a card; a session that is confirming
or has completed comes back unchanged.

To pay with a saved card, set `card_id` on a `pay` session to a saved card of the order's customer.
The card sheet then shows that card and asks only for its CVC. `card_id` cannot be combined with
`save_card = true`. On success `card.id` is that card, and `card.exp_month` and `card.exp_year` are
0. If the card was deleted after the session was created, the session is `failed` with
`last_error.code` `card_unavailable` and nothing was charged.

`status`, `purpose` and the card `brand` are kept as text, so values added later still decode.
`knownStatus()`, `knownPurpose()` and `knownBrand()` return them as `ElementsStatus`,
`ElementsPurpose` and `ElementsCardBrand`, or null for a value this SDK version does not know.

Only `createSession` returns the client secret. Formatting an `ElementsSessionWithSecret` with
`{f}` writes it as `[redacted]`, and `.session()` returns the session without it, while
`std.json.Stringify` keeps it so you can send it to the app. Do not print the type with `{any}`,
which writes every field. Elements errors carry a stable `code` (for example
`elements_not_enabled` or `session_not_found`) and `retryable` in `client.last_api_error`.

### Webhooks

Tapsilat signs every callback it sends to your callback URLs, and to an order's
`payment_success_url` and `payment_failure_url`, with the webhook secret from the panel's callback
settings. The `Tapsilat-Signature` header (`tapsilat.webhooks.signature_header`) looks like
`t=1726480000,v1=3e0039…`: `v1` is the hex HMAC-SHA256 of the timestamp, a dot and the raw body.

`tapsilat.webhooks.verify` checks it in constant time and rejects a timestamp more than 5 minutes
from the current time, so a captured callback cannot be replayed. Pass the raw body, not
re-encoded JSON.

```zig
/// `body` is the raw request body and `signature` the Tapsilat-Signature header.
fn handleCallback(gpa: std.mem.Allocator, io: std.Io, body: []const u8, signature: []const u8) !std.http.Status {
    if (!tapsilat.webhooks.verifyNow(io, body, signature, "your_webhook_secret")) return .bad_request;

    const event = try tapsilat.WebhookEvent.parse(gpa, body);
    defer event.deinit();
    // event.value.type: "order_lite" (the default), "order", "order_payment_detail", ...
    // event.value.reference_id: the order's reference ID, whatever the callback type
    // event.value.conversation_id, and event.value.statusName(): "Paid", when the type carries a status

    if (event.value.isPaid()) {
        // fulfil the order
    }
    return .ok;
}
```

`verifyNow` reads the time from `io`'s real-time clock. `verify` takes the time and, optionally,
a different tolerance in seconds (`0` disables the timestamp check):

```zig
const valid = tapsilat.webhooks.verify(body, signature, secret, .{
    .now = std.Io.Clock.real.now(io).toSeconds(),
    .tolerance_seconds = 600,
});
```

A bare hex HMAC-SHA256 of the body, with or without a `sha256=` prefix, is still accepted for
signatures made the way earlier SDK versions documented.

### Order statuses

`tapsilat.OrderStatusCode` has the numeric status codes that callbacks and order details carry, the
names `client.orders().getStatus` returns, and the groups most integrations need:

```zig
const status = try client.orders().getStatus("reference-id");
defer status.deinit();
if (status.value.code()) |code| { // e.g. .waiting_for_payment; code.code() is 7, code.name() "Waiting for payment"
    if (code.isPaid()) {} // Paid, Completed, Sub merchant payment approved
    if (code.isFailed()) {} // Cancelled, Fraud, Rejected, Failure, Expired, Terminated
    if (code.isRefunded()) {} // Refunded, Partially refunded
}
```

`OrderStatusCode.parse` accepts a code as text ("7") or a name in any case, `fromCode` a number
and `fromJson` a decoded JSON value.

### Errors

A call that gets an error status, or a response that is not JSON (such as an HTML page from a
wrong `base_url`), returns `error.ApiError` and leaves the details in `client.last_api_error`:
`status_code`, `status`, `code`, `message`, `errors_json` (per-field validation messages),
`retryable` and `raw_body`. The client frees them on the next request or on `deinit`. Format the
error with `{f}` for the common message, for example
`API request failed with status 400 (Bad Request): [400000] INVALID_REQUEST_BODY`.

Elements routes nest the error as `{"error": {"code": "...", "message": "...", "retryable": true}}`;
`code`, `message` and `retryable` are read from that object. `retryable` is true only when the
error says the request can be retried, as a 503 `unavailable` does.

### Timeouts and redirects

`std.http.Client` has no request timeout in Zig 0.17; cancel the request through your `std.Io`
implementation if you need one. Redirects are refused so the API token is never sent to another
host.

### Testing

`Config.transport` replaces the HTTP transport, so tests can record requests and return canned
responses without a network; see `src/tests.zig`.

### Validators

```zig
const cleaned = try tapsilat.validators.validateGsmNumber(allocator, "+90 (555) 123-45-67"); // "+905551234567"
defer allocator.free(cleaned);
const installments = try tapsilat.validators.parseInstallments(allocator, "1,3,6"); // { 1, 3, 6 }
defer allocator.free(installments);
```

## Running the Example

```bash
TAPSILAT_API_KEY=your-key zig build example
```

Set `TAPSILAT_BASE_URL` to use another deployment.

## Running Tests

```bash
zig build test
```

## Project Structure

```
tapsilat-zig/
├── build.zig
├── build.zig.zon
├── src/
│   ├── tapsilat.zig       # Root module and re-exports
│   ├── client.zig         # Client, configuration, query and path helpers
│   ├── transport.zig      # HTTP transport (std.http.Client)
│   ├── errors.zig         # ApiError
│   ├── models.zig         # Request and response types
│   ├── orders.zig, cards.zig, organization.zig, submerchants.zig,
│   │   vpos.zig, subscriptions.zig, marketplace.zig, elements.zig
│   ├── validators.zig
│   ├── webhooks.zig       # Callback signature verification and decoding
│   └── tests.zig          # Contract tests with a fake transport
├── examples/
│   └── create_order.zig
└── README.md
```

## License

MIT
