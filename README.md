# College TechFest Website

A full-stack web application for managing a college technical and cultural festival. Students can explore events, register for competitions, view schedules and announcements, while administrators manage events, registrations and festival operations.

## Project information

- **Repository:** `college-techfest-website`
- **Project type:** Team-based full-stack web application
- **Proposed stack:** MERN (MongoDB, Express.js, React.js, Node.js)
- **Frontend:** React.js, Tailwind CSS, React Router
- **Backend:** Node.js, Express.js
- **Database:** MongoDB with Mongoose
- **Authentication:** JWT and bcrypt
- **Development tools:** Git, GitHub, Postman, VS Code
- **Optional integrations:** Razorpay for payments, Cloudinary for event images, email service for notifications

> This README defines a recommended implementation. Confirm the final stack, payment provider, event rules and team responsibilities with your project team before implementation.

## 1. Project objectives

1. Provide one central website for all fest information.
2. Allow students to browse events and register online.
3. Prevent duplicate registrations where event rules prohibit them.
4. Publish event dates, venues, rules and announcements.
5. Give authorized administrators tools to manage the fest.
6. Maintain registration and payment records.
7. Provide a responsive and accessible experience on mobile and desktop.

## 2. User roles

### Student
- Create an account and sign in.
- Browse and search events by category.
- View event details, rules, venue, date, time and available seats.
- Register for individual or team events.
- View registration status and registration history.
- View announcements and event schedules.
- Cancel a registration when the event policy permits it.

### Administrator
- Sign in through an authorized admin account.
- Create, update, publish and archive events.
- Set capacity, registration deadlines, fees and team-size limits.
- View, search, approve or cancel registrations.
- Manage announcements and schedules.
- Review payment status and export reports.
- Manage user roles and event coordinators.

Never provide a public sign-up option that lets a user assign themselves the administrator role.

## 3. Core modules

| Module | Main functionality |
|---|---|
| Authentication | Registration, login, logout, password hashing and role-based access |
| Home page | Fest introduction, highlights, countdown and featured events |
| Events | Event listing, categories, details, rules and search |
| Registration | Individual/team registration, capacity checks and status |
| Student dashboard | My registrations, payment status and schedule |
| Admin dashboard | Event, user, registration and announcement management |
| Schedule | Date-wise event timetable and venue information |
| Announcements | Important notices and updates |
| Payments (optional) | Payment order creation, verification and transaction records |
| Reports | Registration counts, event-wise participation and CSV export |

## 4. Suggested pages

### Public pages
- `/` – Home
- `/events` – All events
- `/events/:id` – Event details
- `/schedule` – Fest schedule
- `/announcements` – Notices
- `/login` – Login
- `/register` – Student registration

### Student pages
- `/dashboard` – Student dashboard
- `/my-registrations` – Registration history
- `/profile` – Student profile

### Admin pages
- `/admin` – Admin overview
- `/admin/events` – Manage events
- `/admin/registrations` – Manage registrations
- `/admin/users` – Manage users
- `/admin/announcements` – Manage announcements
- `/admin/reports` – Reports

Protect student and admin routes on the server. Hiding a page in React is not a security boundary.

## 5. Repository structure

```text
college-techfest-website/
├── client/
│   ├── public/
│   │   ├── images/
│   │   └── favicon.ico
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── layout/
│   │   │   ├── events/
│   │   │   └── forms/
│   │   ├── pages/
│   │   │   ├── public/
│   │   │   ├── student/
│   │   │   └── admin/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── routes/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   └── package.json
├── server/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── validators/
│   │   ├── utils/
│   │   ├── app.js
│   │   └── server.js
│   ├── .env.example
│   └── package.json
├── docs/
│   ├── requirements.md
│   ├── project-plan.md
│   ├── database-design.md
│   └── api-documentation.md
├── .gitignore
├── package.json
└── README.md
```

## 6. Database design

Use MongoDB collections for `users`, `events`, `registrations`, `announcements` and, if payments are enabled, `payments`.

### User document
```js
{
  name: "Aarav Sharma",
  email: "aarav@example.com",
  password: "<bcrypt-hash>",
  phone: "9876543210",
  collegeId: "STU2026001",
  role: "student", // student | admin
  createdAt: new Date()
}
```

### Event document
```js
{
  title: "Code Clash",
  description: "Competitive programming contest",
  category: "Technical",
  venue: "Computer Lab 1",
  startAt: new Date("2026-12-15T10:00:00"),
  endAt: new Date("2026-12-15T13:00:00"),
  registrationDeadline: new Date("2026-12-14T23:59:00"),
  capacity: 100,
  registrationCount: 0,
  fee: 0,
  minTeamSize: 1,
  maxTeamSize: 1,
  status: "published" // draft | published | cancelled | completed
}
```

### Registration document
```js
{
  event: ObjectId("..."),
  student: ObjectId("..."),
  teamName: null,
  teamMembers: [],
  status: "confirmed", // pending | confirmed | cancelled
  paymentStatus: "not_required", // not_required | pending | paid | failed | refunded
  registeredAt: new Date()
}
```

### Announcement document
```js
{
  title: "Reporting Time",
  message: "Participants should report 30 minutes before the event.",
  priority: "normal", // normal | important
  published: true,
  createdBy: ObjectId("..."),
  createdAt: new Date()
}
```

For a production implementation, define Mongoose schemas, validation, references and indexes. Add a unique compound index on `{ event: 1, student: 1 }` if each student may register only once per event. For team events, design a separate team/member model or a clearly validated membership structure.

## 7. Suggested REST API

Base URL: `/api`

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/auth/register` | Public | Create student account |
| POST | `/auth/login` | Public | Login |
| GET | `/auth/me` | Logged-in | Current user |
| GET | `/events` | Public | List published events |
| GET | `/events/:id` | Public | Event details |
| POST | `/events` | Admin | Create event |
| PATCH | `/events/:id` | Admin | Update event |
| DELETE | `/events/:id` | Admin | Archive/delete event |
| POST | `/registrations` | Student | Register for event |
| GET | `/registrations/me` | Student | My registrations |
| GET | `/registrations` | Admin | All registrations |
| PATCH | `/registrations/:id/status` | Admin | Update registration |
| GET | `/announcements` | Public | Published announcements |
| POST | `/announcements` | Admin | Create announcement |

Validate request bodies on the server, verify ownership before allowing student actions, and enforce role permissions in middleware.

## 8. Local development setup

### Prerequisites
- Node.js LTS and npm
- MongoDB local installation or MongoDB Atlas database
- Git
- Code editor

### Clone the repository
```bash
git clone https://github.com/<your-username>/college-techfest-website.git
cd college-techfest-website
```

### Install dependencies
Install client and server dependencies separately:

```bash
cd client
npm install

cd ../server
npm install
```

### Environment variables

Create `server/.env` using `server/.env.example`:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/college_techfest
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
```

Create `client/.env` if the frontend needs a backend URL:

```env
VITE_API_URL=http://localhost:5000/api
```

Do not commit `.env` files, database credentials, JWT secrets or payment secrets.

### Run the application

Start the backend from `server/`:
```bash
npm run dev
```

Start the frontend from `client/`:
```bash
npm run dev
```

Add the corresponding scripts to each `package.json` during setup. The frontend commonly runs at `http://localhost:5173` and the backend at `http://localhost:5000`.

## 9. Security and quality requirements

- Hash passwords with bcrypt; never store plain-text passwords.
- Keep secrets in environment variables.
- Validate and sanitize all incoming data.
- Use authentication and role-based authorization middleware.
- Apply rate limiting to login and registration endpoints.
- Configure CORS for the expected frontend origin.
- Use secure HTTP-only cookies or carefully managed tokens.
- Verify payment status using the provider's server-side signature/webhook; never trust a frontend success message.
- Prevent overbooking with atomic capacity checks or transactions.
- Add database indexes for frequently queried fields.
- Handle errors centrally and avoid exposing stack traces in production.
- Test mobile layouts, keyboard navigation and form validation.

## 10. Testing checklist

- Student can register and log in.
- Invalid credentials are rejected.
- Passwords are stored as hashes.
- Students cannot access admin APIs.
- Admin can create and update events.
- Draft or cancelled events are not open for registration.
- Registration closes after the deadline.
- Capacity limits are enforced under concurrent requests.
- Duplicate registrations are rejected.
- Team-size limits are validated.
- Payment status is verified on the server if payments are enabled.
- Announcements display correctly.
- Layout works on mobile, tablet and desktop.

## 11. Team workflow

1. Create feature branches from `main`.
2. Use descriptive branch names such as `feature/event-listing` or `fix/registration-validation`.
3. Make focused commits.
4. Open pull requests for review.
5. Test changes before merging.
6. Keep issues and project tasks updated.
7. Do not commit generated build folders, `node_modules` or secrets.

Suggested commit format:
```text
feat: add event listing page
fix: prevent duplicate event registration
docs: update database design
test: add registration API tests
```

## 12. Future enhancements

- QR-code based event check-in.
- Automated email confirmations and reminders.
- Live event updates.
- Certificates with downloadable PDFs.
- Team registration and team leader workflows.
- Event feedback and ratings.
- Analytics dashboard.
- Sponsor and gallery sections.
- Payment refunds and reconciliation.

## 13. Project success criteria

The first release is successful when a student can create an account, browse published events, complete an eligible registration and view its status; an administrator can securely manage events and registrations; and the application works reliably on mobile and desktop.

---

**Built as a team project for planning and managing a college tech fest.**
