# Urban Spice — Restaurant UI Prototype

A single-file restaurant landing page with dish sections, gallery/lightbox interactions, testimonial controls, and a reservation-form preview.

## Code map

- [index.html](<index.html>)

## Run locally

~~~sh
git clone https://github.com/Anant23452/urbanResto.git
cd urbanResto
python -m http.server 8000
~~~

Open http://localhost:8000. Any static HTTP server is suitable; no npm build is required. If the page loads fonts, images, or libraries from a CDN, those resources need network access.

## Scope and credits

Restaurant details are demonstration content. The reservation form does not send email, create a booking, or confirm a table.

## Next improvement

Replace sample business details with verified content and connect a real booking/enquiry service before using the page for customers.

No automated browser or accessibility test suite is included. Check the actual page before making performance or accessibility claims.
