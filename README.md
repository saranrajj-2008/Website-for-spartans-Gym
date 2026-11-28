# SPARTANS GYM — Website & Management System

A modern, responsive website and gym management system developed for **Spartans Gym, Alangudi, Tamil Nadu**.

The project combines a public-facing gym website with an administrative dashboard to help manage gym members and membership information.

## Project Overview

Spartans Gym is a unisex fitness center website designed with a bold black, red and white visual theme. It provides visitors with information about the gym, equipment, trainer, membership plans, timings and contact details.

The admin dashboard provides tools to manage member records and membership information using Supabase.

## Features

### Public Website
- Modern and responsive homepage.
- About the gym section.
- Gym equipment showcase.
- Gym interior gallery.
- Trainer information.
- Membership details and special student offers.
- Gym timings and contact information.
- Google Reviews section.
- Navigation and contact links.

### Admin Dashboard
- Admin login using email and password.
- Add and manage gym members.
- Edit member information.
- Store member profile pictures.
- Membership start and end date management.
- Monthly membership fee management.
- Active and inactive member status.
- Search and view member records.

### Backend and Database
- Supabase database integration.
- Supabase Authentication for admin access.
- Supabase Storage for member profile pictures.
- Database policies for access control.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive design |
| JavaScript | Website functionality |
| Supabase | Backend and database |
| Supabase Auth | Admin authentication |
| Supabase Storage | Profile-picture storage |
| Vercel | Website deployment |
| GitHub | Source code management |

## Project Structure

```text
spartans-gym/
│
├── index.html
├── assets/
│   ├── images/
│   └── logos/
│
└── README.md
```

*The structure above is illustrative; actual folders may differ.*

## Backend Configuration

This project uses Supabase.

To configure your own backend:

1. Create a Supabase project.
2. Configure the required database tables.
3. Set up Supabase Authentication for admin access.
4. Create a private Storage bucket named `member-photos`.
5. Configure the required Row Level Security and Storage policies.
6. Add your Supabase project URL and public anon key to the application configuration.

**Security:** Never publish your Supabase service-role key, admin passwords or other private credentials in your GitHub repository.

## Deployment

The website is deployed using Vercel and its source code is maintained on GitHub.

To deploy your own copy:

1. Fork or clone this repository.
2. Configure the Supabase backend.
3. Connect the repository to Vercel.
4. Configure the required environment settings, if applicable.
5. Deploy the project.

## Future Improvements

- Attendance management system.
- Monthly payment tracking.
- Separate paid and pending member lists.
- WhatsApp payment reminder integration.
- Membership expiry notifications.
- Improved dashboard analytics.

## Project Information

**Project:** Spartans Gym Website & Management System

**Gym:** Spartans Gym

**Location:** Alangudi, Tamil Nadu, India

**Deployment:** Vercel

**Backend:** Supabase

---

Developed as a practical web development project to support gym operations and improve the digital experience for gym members.

**Made with HTML, CSS, JavaScript and Supabase.**
