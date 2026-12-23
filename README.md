# HotelPay · Lab 2 · Recording charges

**How does a new charge change the balance at reception?** This first editable version focuses on payment entry, guest search and a totals-only CSV. Staff can move between the ledger and reports without a server.

<a href="docs/review/desktop.webp"><img width="75%" src="docs/review/desktop.webp" alt="Guest ledger with paid and pending sample transactions"></a> <a href="docs/review/mobile.webp"><img width="22%" src="docs/review/mobile.webp" alt="Guest ledger with paid and pending sample transactions on a phone"></a>

*Local demo with fictional guests. ₹600 paid and ₹350 pending make ₹950 billed · [Desktop](docs/review/desktop.webp) · [Mobile](docs/review/mobile.webp)*

## How it works

The payment form validates each entry. Browser session storage carries records between HTML pages. Search and status filters determine the visible totals.

**Collected revenue** includes Paid rows only. **Pending** is the outstanding balance. **Billed** is the sum of the two. This project records payments and does not process money.

## Run locally

Use a modern browser and Python 3. From the repository root run the following. There is no build or database setup.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/payments.html`. Use a fresh tab for each demo.

## Try it and verify

1. Open Payments. Record ₹600 as Paid and ₹350 as Pending for two fictional guests.
2. Check ₹950 billed and ₹600 collected. Select Pending. The matching balance should be ₹350 and collected revenue should be zero.
3. Clear filters. Search for a missing guest to check the empty state, then restore the full ledger.

## Privacy and persistence

Use fictional records. Closing the tab can discard the session. Browser storage provides no access control. Keep any downloaded reports private. There are no server accounts or durable guest records to back up. Git stores the source. Retain an independent copy of any approved exports.

**Next step** · Test the export against empty and mixed-status selections.

### Media and license

The screenshots show this project running locally. The bundled utilities include Tailwind CSS 3.4.19 under MIT with its notice in the CSS and original line icons. Dependencies retain their own licenses. No standalone project license is included. Ask the author before redistribution.
