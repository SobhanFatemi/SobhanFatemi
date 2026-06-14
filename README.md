# Sobhan Fatemi

**Backend Developer**

Computers and math have been my thing for as long as I can remember. The kind of person who always wanted to know how things work underneath, and spent more time behind a screen than anywhere else. That obsession eventually made me do something most people thought was crazy — finish a surgical technology degree and then walk away from it to write code full time. No regrets.

I care about building things that actually work. Not demos, not half-finished tutorials — real software with real logic behind it.

---

## Skills (for now)

**Languages:** Python, SQL, JavaScript, HTML/CSS  
**Frameworks:** Django, Django REST Framework  
**Backend:** RESTful API design, Authentication & RBAC, Multi-tenant architecture, Middleware, Swagger/OpenAPI, JWT  
**Databases & infra:** PostgreSQL, Redis, Docker, Git, Linux  

---

## Projects

**[Online Cafe Reservation System](https://github.com/SobhanFatemi/online-cafe-reservation-system)**  
A complete café booking and ordering platform — built entirely by me, front to back.

Customers can browse the menu, reserve a table for a specific time slot, pre-order food with automatically recalculated totals, and leave reviews after their visit. Staff get a custom dashboard to manage everything: tables, time slots, working hours, menu, stacking discounts (both item-level and category-level), and reservations.

A few things I'm proud of under the hood: soft-delete on all major models, a slot-generation engine that builds available time slots from configured working hours, automatic price recalculation through Django signals, and a global settings record that controls cancellation rules and slot duration across the whole system.

`Django` `PostgreSQL` `HTML/CSS` `JavaScript`  
[See the data model →](https://github.com/SobhanFatemi/online-cafe-reservation-system/blob/main/ERD.png)

---

**[Instagram Clone](https://github.com/SobhanFatemi/instagram-clone)**  
A backend-focused clone of Instagram's core feature set. The backend is entirely my own work; the React frontend was built with AI assistance so every API endpoint gets exercised end to end.

On the backend: passwordless OTP authentication over email or phone, JWT access and refresh tokens, a service-layer architecture, Redis handling OTP storage, rate-limiting, counters, and feed caching, and full OpenAPI documentation. Feature-wise it covers profiles, social graph with follow and block, multi-image and video posts, 24-hour stories, an explore feed, direct and group messaging with delivery and read receipts, and a notification system.

`Django` `Django REST Framework` `PostgreSQL` `Redis` `Docker` `JWT` `OpenAPI`  
[See the data model →](https://github.com/SobhanFatemi/instagram-clone/blob/main/ERD.png)

---

**Multi-tenant Production Forecasting Platform** *(private — in active development)*  
A SaaS platform for cafés and pastry shops. Each tenant's data is fully isolated, the user model has owner/staff/admin roles, and the API is split by domain — inventory, sales, waste, production batches. A subscription middleware controls access per tenant, and there's a machine-learning engine that trains a separate forecasting model for each café.

I own the backend architecture and most of the implementation. We're a team of four — my teammates handle UI/UX and product.

`Django` `Django REST Framework` `PostgreSQL`

---

## A bit more context

I got my surgical technology degree from Shahid Beheshti University of Medical Sciences, but the pull toward programming never went away. I took a proper Python and Django course at Maktab Sharif, built real projects to prove to myself I could actually ship working software, and made the switch. I also work at a pastry shop — which happens to be exactly the domain my forecasting platform is built for — so I understand the problem from both sides of the counter.

Fast learner, strong math background, comfortable with English technical documentation, and genuinely interested in systems that are designed well — for now focused on backend, but always expanding.

---

## Contact

Email: sobhanfatemi55@gmail.com  
GitHub: [github.com/SobhanFatemi](https://github.com/SobhanFatemi)
