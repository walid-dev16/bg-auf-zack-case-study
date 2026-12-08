# BG auf Zack · From quote request to follow-up

I built the German-language website and staff dashboard for BG Umzug und Reinigung GmbH, a moving and cleaning company. Customers use the site to describe a job. The team uses the dashboard to see which enquiries still need a response.

[Visit the live website](https://bg-auf-zack.de/) · [Auf Deutsch lesen](README.de.md)

![BG auf Zack homepage with the company vehicle and a button to request a free quote.](images/home.webp)

## Requesting a quote

A move and a window-cleaning job need different details. The quote form asks customers to choose a service, give the location and describe the work in their own words. A phone number is required for follow-up, and email is optional. Field-level messages show customers what to correct before they submit.

![German quote form with fields for the service, location, job description and contact details.](images/quote.webp)

## Following up in the staff dashboard

The team sees quote requests and general enquiries in a single inbox. A staff member can filter for new requests, open one to read the job description and mark it as contacted. When a customer calls back, staff can find the same request by name, contact details or service and update its status.

The screenshot below comes from a local demo. All people, contact details, enquiries and visit counts shown are fictional.

![Local staff dashboard showing three fictional enquiries marked new, in progress and completed.](images/dashboard.webp)

## Implementation

- **Customer and staff interfaces** — React, React Router and Vite. The two forms share a submission flow and retain the distinction between an enquiry and a quote.
- **Request handling** — Node.js and Express validate submissions. PostgreSQL stores each request and its current status so the team can return to it later.
- **Staff access** — Staff sign in to view customer details and update requests. The server checks the staff session when it serves the dashboard data.

Project by [Walid Rafiq](https://github.com/walid-dev16).
