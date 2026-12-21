# From route page to reserved seat

**Next.js · TypeScript · WordPress · Python**

A marketing editor needs to update a destination guide. A traveller reading it needs to see an available departure and book a seat. The two tasks share a website but run on very different schedules.

![Booking workflow. Explore a route, choose a seat, then verify booking.](assets/workflow.png)

## How it works

I used WordPress for editorial pages and Next.js for trip selection and the passenger account. The editorial team can revise route information while the booking interface reads current availability from the reservation system.

The companion QR flow brings passengers in through a partner link. I designed the booking service to handle repeat requests and check whether the reservation was recorded before giving a definitive answer.

## A scenario I design for

A passenger selects the last seat and loses connectivity during confirmation. If they try again, the service checks the earlier request. An uncertain outcome stays pending until it can be reconciled.

## The trade-off

A pending state is harder to explain than a success screen, but it lets the passenger and support team distinguish a delayed response from a failed reservation.

## Related projects

- [QR booking](https://github.com/nteepee/nteepee/blob/main/projects/qr-booking.md) — When a passenger taps twice
- [Partner booking sync](https://github.com/nteepee/nteepee/blob/main/projects/booking-sync.md) — Matching a cancellation to the original booking
- [Zalo Mini App](https://github.com/nteepee/nteepee/blob/main/projects/mini-app.md) — Choosing a seat inside a chat app
- [Ticketing ERP lab](https://github.com/nteepee/nteepee/blob/main/projects/ticketing-lab.md) — Testing a rebuild beside a live system

---

[Phil Nguyen](https://github.com/nteepee) · [Next case study · Onboard TV](https://github.com/nteepee/onboard-signage) · [Portfolio](https://profile.philng.name.vn/)
