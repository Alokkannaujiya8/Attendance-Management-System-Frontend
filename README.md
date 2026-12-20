# Attendance Management System — Frontend (Angular 20)

Modern, responsive HRMS frontend for the **Attendance Management System (AMS)**, built with **Angular 20 Standalone Architecture**, **Angular Signals**, **Reactive Forms**, and **Bootstrap 5**.

- **Backend API Repository:** [Attendance-Management-System](https://github.com/Alokkannaujiya8/Attendance-Management-System) (.NET 10 Modular Monolith + Clean Architecture)
- **Live Dev URL:** `http://localhost:4200`
- **Default Backend API URL (Dev):** `http://localhost:5083`

---

## Tech Stack

| Category | Technology |
| :--- | :--- |
| **Framework** | Angular `20.3.x` (Standalone Components — zero `NgModule`) |
| **Language** | TypeScript `5.9` (strict mode) |
| **State Management** | Angular Signals (`signal`, `computed`) |
| **Forms** | Reactive Forms + inline validation |
| **Routing & Security** | Lazy-loaded routes, functional guards (`CanActivateFn`), functional interceptors (`HttpInterceptorFn`) |
| **Styling & UI** | Bootstrap 5, Bootstrap Icons, SCSS (`OnPush` change detection) |
| **Testing** | Jasmine + Karma (`ChromeHeadless`) |

---

## Enterprise Folder Structure

Every component follows **strict 3-file separation** (`.component.ts`, `.component.html`, `.component.scss`) with `ChangeDetectionStrategy.OnPush`:

```text
src/
├── environments/
│   ├── environment.ts                   # Production config (no hardcoded localhost)
│   └── environment.development.ts       # Local API base URL (http://localhost:5083)
├── styles.scss                          # Global HRMS theme tokens & variables
└── app/
    ├── core/
    │   ├── constants/
    │   │   ├── navigation.constants.ts  # Role-aware sidebar navigation config
    │   │   └── storage-keys.constants.ts# localStorage key constants
    │   ├── guards/
    │   │   ├── auth.guard.ts            # Requires valid JWT session
    │   │   ├── guest.guard.ts           # Redirects logged-in users away from /login
    │   │   ├── role.guard.ts            # Role-based route guard factory
    │   │   └── auth.guard.spec.ts
    │   ├── interceptors/
    │   │   ├── auth.interceptor.ts      # Attaches Bearer JWT & redirects on 401
    │   │   └── error.interceptor.ts     # Global 403 / 500 toast notifications
    │   ├── models/                      # Single-responsibility DTO interfaces
    │   │   ├── common.models.ts         # PagedResult<T>, ApiProblemDetails
    │   │   ├── auth.models.ts
    │   │   ├── employee.models.ts
    │   │   ├── shift.models.ts
    │   │   ├── holiday.models.ts
    │   │   ├── attendance.models.ts
    │   │   ├── leave.models.ts
    │   │   ├── dashboard.models.ts
    │   │   └── reports.models.ts
    │   ├── services/                    # Typed HTTP & Signal state services
    │   │   ├── auth.service.ts          (+ .spec.ts)
    │   │   ├── employee.service.ts
    │   │   ├── shift.service.ts
    │   │   ├── holiday.service.ts
    │   │   ├── attendance.service.ts
    │   │   ├── leave.service.ts
    │   │   ├── dashboard.service.ts
    │   │   ├── reports.service.ts
    │   │   ├── health.service.ts
    │   │   └── toast.service.ts
    │   └── utils/
    │       └── http-error.util.ts       # Shared ProblemDetails error extractor (+ .spec.ts)
    ├── shared/
    │   └── components/                  # Reusable UI library (.ts/.html/.scss)
    │       ├── page-header/
    │       ├── status-badge/            (+ .spec.ts)
    │       ├── loading-spinner/
    │       ├── empty-state/
    │       ├── pagination/
    │       ├── confirm-modal/
    │       └── toast-container/
    ├── layout/
    │   └── main-layout/                 # Dark navy sidebar, top navbar & profile dropdown
    ├── features/                        # Lazy-loaded business modules
    │   ├── auth/login/
    │   ├── dashboard/
    │   │   ├── admin-dashboard/         # Admin & HR KPIs
    │   │   └── employee-dashboard/      # Employee monthly & today overview
    │   ├── employees/
    │   │   ├── employees.routes.ts
    │   │   ├── employee-list/
    │   │   ├── employee-form/
    │   │   └── employee-details/
    │   ├── attendance/
    │   ├── leaves/
    │   ├── shifts/
    │   ├── holidays/
    │   └── reports/
    ├── app.config.ts
    ├── app.routes.ts
    └── app.{ts,html,scss,spec.ts}
```

---

## Application Routes & Role Access

| Route | Component / Module | Allowed Roles | Description |
| :--- | :--- | :--- | :--- |
| `/login` | `LoginComponent` | Guest only | Split-panel HRMS login with validation & password toggle |
| `/dashboard` | `DashboardComponent` | Admin, HR, Employee | Role-specific live KPIs & upcoming holidays |
| `/employees` | `EmployeeListComponent` | Admin, HR | Search, department/status filters, pagination, deactivate modal |
| `/employees/new` | `EmployeeFormComponent` | Admin, HR | Create employee + optional login account |
| `/employees/:id` | `EmployeeDetailsComponent` | Admin, HR, Owner | Employee profile & shift assignment |
| `/employees/:id/edit` | `EmployeeFormComponent` | Admin, HR | Edit employee details & active status |
| `/attendance` | `AttendanceComponent` | Admin, HR, Employee | Quick Check-In/Out, manual marking (Admin/HR), history |
| `/leaves` | `LeavesComponent` | Admin, HR, Employee | Apply leave, pending approvals (Admin/HR), history |
| `/shifts` | `ShiftsComponent` | Admin, HR | Configure shift timings & grace minutes |
| `/holidays` | `HolidaysComponent` | Admin, HR, Employee | View holiday calendar; add/delete (Admin/HR) |
| `/reports` | `ReportsComponent` | Admin, HR | Daily, monthly & employee-wise reports + **Excel/PDF export** |

---

## Authentication & HTTP Flow

```text
User signs in (/login)
  → AuthService stores JWT + expiry + user in localStorage & Signals
  → authInterceptor attaches "Authorization: Bearer <token>" to API requests
  → On 401: session cleared & redirected to /login
  → errorInterceptor displays toast messages on 403 & 5xx errors
  → roleGuard protects Admin/HR-only routes
```

---

## Local Setup & Commands

### Prerequisites
- Node.js `24+` & npm `11+`
- Backend API running at `http://localhost:5083` (see [Backend repo](https://github.com/Alokkannaujiya8/Attendance-Management-System))

### Install & Run

```powershell
# Install dependencies
npm install

# Start development server (http://localhost:4200)
npm start
```

### Build & Test

```powershell
# Production build (dist/attendance-management/browser/)
npm run build

# Development build
npx ng build --configuration development

# Run unit tests (Headless Chrome)
npx ng test --watch=false --browsers=ChromeHeadless
```

---

## Environment Configuration

Development URL is configured in `src/environments/environment.development.ts`:

```ts
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:5083'
};
```

For production deployments, update `src/environments/environment.ts` with your live API origin (never hardcode `localhost`). Ensure your server/CDN rewrites unknown routes to `index.html` for Angular client-side routing.

---

## Shared Reusable Components

| Component | Purpose |
| :--- | :--- |
| `app-page-header` | Consistent page title, subtitle, and right-aligned action buttons slot |
| `app-status-badge` | Standardized color-coded badges (`Present`, `Absent`, `HalfDay`, `OnLeave`, `Pending`, `Approved`, `Rejected`, `Active`, `Inactive`, `Late`, `Optional`, `Mandatory`) |
| `app-loading-spinner` | Centered loading state indicator |
| `app-empty-state` | Consistent empty table/list view with icon, message, and action slot |
| `app-pagination` | Reusable Prev/Next footer with page counts |
| `app-confirm-modal` | Reusable modal dialog for deactivate, approve, and reject flows |
| `app-toast-container` | Global Signal-driven toast notifications |

---

## Git Branch Workflow

- **`main`** — Stable, production-ready code
- **`a_dev`** — Active development branch

All changes are developed and verified on `a_dev` first, then promoted to `main` via Pull Request.
