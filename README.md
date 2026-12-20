# Lune Beauty Studio

A responsive, mobile-first salon website and front-end appointment booking demo. It uses plain HTML, CSS and JavaScript with no install step or third-party runtime packages.

## Run it

From this folder:

```sh
npm start
```

Open <http://127.0.0.1:4173> in a browser. To use a different port, set `PORT` before starting the server.

## What is included

- Responsive navigation, service catalog filters, price and duration labels, and a portfolio gallery.
- Three-step booking: choose a service, choose a date/time/stylist, then enter guest details.
- Local appointment confirmation, lookup by appointment code and phone number, and rescheduling.
- Contact form validation with inline errors and a local demo success state.
- Location, hours, hygiene messaging, sample reviews, and clear booking calls to action.
- Keyboard focus styles, semantic landmarks, accessible dialog labels, reduced-motion support, and a mobile sticky booking bar.

## Demo data to replace before launch

The brand name, Jind location, hours, menu, prices, stylists, portfolio photography, testimonials and contact details are sample content. The reviews are explicitly labelled as preview examples. Replace them with the studio's approved business information and verified customer reviews. Image assets are loaded from Unsplash URLs; replace them with licensed studio photography if you need images to work offline.

Bookings are stored in this browser's `localStorage`; they are not sent to a salon, server, email or SMS provider. The contact form validates and displays a demo success message but does not transmit the message. Connect a booking backend and email/SMS provider before accepting real appointments.

## Design and UX plan

### Page layout

1. Compact location and hours strip, followed by a sticky desktop navigation and a working mobile menu.
2. Editorial hero with a primary booking action, service discovery link and salon imagery.
3. Four trust signals covering considered service, tool hygiene, personal care and guest feedback.
4. Filterable service catalog for hair, skin, bridal, nails and spa with starting price and duration visible on every card.
5. Studio approach statement and a three-image inspiration gallery with service-linked booking actions.
6. Guest review preview, location/hours panel, map link and validated contact form.
7. Closing booking prompt, utility footer and a mobile fixed booking button.

### Booking flow

1. Pick one service. Service name, category, duration and starting price appear together.
2. Pick a date, time and stylist (or ask the studio to pair one).
3. Enter name and phone, optionally add an email, then confirm. The success screen shows a booking code and a reschedule action.

The Manage booking link looks up a local demo booking using its code and phone number. Rescheduling returns to the time step with the selected service and guest details retained.

### Component inventory

- Announcement bar, responsive nav, mobile menu, buttons and sticky mobile booking bar.
- Hero image card, trust strip, category filter chips, service cards and portfolio cards.
- Approach panel, review cards, location/hours rows, map link and validated contact form.
- Booking dialog with step indicator, service picker, date/time/stylist selectors, guest form and confirmation state.
- Manage-booking dialog, validation states and status toast.

### UX copy patterns

- Primary action: “Find your appointment” / “Book your visit”.
- Discovery: “Find your feel-good.”
- Service selection: “What are you in the mood for?”
- Confirmation: “It’s a date.”
- Rescheduling: “A little change of plans?”
- Contact: “Questions? We’re listening.”

### Responsive notes

- Desktop: wide editorial hero, multi-column catalog, two-column visit/contact sections and full footer.
- Tablet: narrower gaps and two-column service grid; trust signals wrap into two rows.
- Mobile: stacked hero and content, horizontally scrollable service filters, compact service cards, two-column portfolio, full-screen booking flow, collapsed nav and persistent bottom booking action.
- Small screens: buttons remain touch-sized, content uses a single column where needed, and the booking date selector preserves seven readable day choices.

## Source document note

The supplied PDF is a separate 30-page blueprint titled **Court Voice Typing Software — Full Blueprint & Documentation (India)**. It describes an offline Hindi/English court dictation tool for typists, with editing, approval, court templates and audit records. It contains no salon services, pricing, location, hours or brand information, so none of its product-specific directions were used to shape this salon site.
