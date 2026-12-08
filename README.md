# BG auf Zack · From quote request to follow-up

I built the German-language website and staff dashboard for BG Umzug und Reinigung GmbH, a moving and cleaning company. Customers use the site to describe a job. The team uses the dashboard to see which enquiries still need a response.

**First documented version** · 17 September 2026

[Visit the live website](https://bg-auf-zack.de/) · [Auf Deutsch lesen](README.de.md)

## Tech stack

| Area | Technologies | How I used them |
| --- | --- | --- |
| Frontend | JavaScript, React, React Router, CSS, Vite | React renders the customer forms and staff dashboard, React Router handles navigation, and CSS adapts the layout to phones and desktops. Vite builds the frontend for deployment. |
| Backend | Node.js, Express | The API validates form submissions and handles updates to each enquiry’s status. |
| Database | PostgreSQL | Stores enquiries and their current status so staff can pick up where they left off. |
| Deployment | Docker Compose, Nginx | Compose runs the frontend, API and database as separate services. Nginx serves the frontend and forwards API requests to Express. |

![BG auf Zack homepage with the company vehicle and a button to request a free quote.](images/home.webp)

## Requesting a quote

A move and a window-cleaning job need different details. The quote form asks customers to choose a service, give the location and describe the work in their own words. A phone number is required for follow-up, and email is optional. Field-level messages show customers what to correct before they submit.

![German quote form with fields for the service, location, job description and contact details.](images/quote.webp)

## Following up in the staff dashboard

Staff sign in to a shared inbox for quote requests and general enquiries. The server checks their session before returning customer details. A staff member can filter for new requests, open one to read the job description and mark it as contacted. When a customer calls back, staff can find the same request by name, contact details or service and update its status.

The screenshot below comes from a local demo. All people, contact details, enquiries and visit counts shown are fictional.

![Local staff dashboard showing three fictional enquiries marked new, in progress and completed.](images/dashboard.webp)

Project by [Walid Rafiq](https://github.com/walid-dev16).
