# LumenDental - Dental Clinic Booking System

A comprehensive web-based dental clinic booking system built with Spring Boot and React/TypeScript. The system allows patients to book appointments, dentists to manage their schedules, and administrators to manage clinic operations.

## Project Structure

### Backend (Spring Boot)

**Models:**
- `User.java` - Patient/User entity
- `Dentist.java` - Dentist information with specialties
- `Appointment.java` - Appointment bookings
- `Treatment.java` - Available treatments/procedures
- `Schedule.java` - Dentist schedules
- `Role.java` - User roles (Admin, Dentist, Patient)

**Services:**
- `DentistService` - Dentist management operations
- `AppointmentService` - Appointment handling
- `TreatmentService` - Treatment management
- `ScheduleService` - Schedule management
- `AuthService` - Authentication (existing)

**Controllers:**
- `DentistController` - `/api/v1/dentists` endpoints
- `AppointmentController` - `/api/v1/appointments` endpoints
- `TreatmentController` - `/api/v1/treatments` endpoints
- `ScheduleController` - `/api/v1/schedules` endpoints
- `DashboardController` - `/api/v1/dashboard` endpoints

**Repositories:**
- `DentistRepository`
- `AppointmentRepository`
- `TreatmentRepository`
- `ScheduleRepository`

### Frontend (React + TypeScript)

**Pages:**
- `HomePage.tsx` - Landing page with navigation
- `Login.tsx` - Patient/Admin login
- `Register.tsx` - New account registration
- `BookingPage.tsx` - Multi-step appointment booking
- `AdminDashboard.tsx` - Admin dashboard overview
- `DoctorDashboard.tsx` - Dentist/Doctor dashboard
- `ManageDentists.tsx` - Admin dentist management
- `ManageTreatments.tsx` - Admin treatment management
- `ManageSchedules.tsx` - Admin schedule management

**API Clients:**
- `authApi.ts` - Authentication endpoints
- `dentistApi.ts` - Dentist operations
- `appointmentApi.ts` - Appointment operations
- `treatmentApi.ts` - Treatment operations
- `dashboardApi.ts` - Dashboard statistics

**Styles:**
- `Home.css` - Home page styling
- `Auth.css` - Login/Register styling
- `BookingPage.css` - Booking flow styling
- `Dashboard.css` - Admin dashboard styling
- `DoctorDashboard.css` - Doctor dashboard styling
- `AdminManage.css` - Management pages styling

## Features

### Patient Features
- ✅ User registration and login
- ✅ View available dentists with specialties and ratings
- ✅ Book appointments with multi-step form
- ✅ Select treatment types
- ✅ Mark emergency appointments
- ✅ Choose preferred time slots
- ✅ Cancel appointments (up to 4 hours before)

### Dentist Features
- ✅ View daily appointments schedule
- ✅ See patient details and treatment information
- ✅ Manage emergency appointments
- ✅ Track appointment status

### Admin Features
- ✅ Dashboard with clinic statistics
- ✅ Manage dentists (add, edit, remove)
- ✅ Manage treatments (procedures, pricing)
- ✅ Configure schedules and availability
- ✅ Manage emergency queue
- ✅ View all appointments
- ✅ Monitor clinic utilization

## API Endpoints

### Dentists
- `GET /api/v1/dentists` - Get all dentists
- `GET /api/v1/dentists/{id}` - Get dentist by ID
- `POST /api/v1/dentists` - Create dentist
- `PUT /api/v1/dentists/{id}` - Update dentist
- `DELETE /api/v1/dentists/{id}` - Delete dentist
- `GET /api/v1/dentists/specialty/{specialty}` - Get dentists by specialty

### Appointments
- `GET /api/v1/appointments` - Get all appointments
- `GET /api/v1/appointments/{id}` - Get appointment by ID
- `GET /api/v1/appointments/patient/{patientId}` - Get patient appointments
- `GET /api/v1/appointments/dentist/{dentistId}` - Get dentist appointments
- `GET /api/v1/appointments/status/{status}` - Get appointments by status
- `GET /api/v1/appointments/emergencies` - Get emergency appointments
- `POST /api/v1/appointments/create/{patientId}` - Create appointment
- `PUT /api/v1/appointments/{id}/status` - Update appointment status
- `DELETE /api/v1/appointments/{id}` - Delete appointment

### Treatments
- `GET /api/v1/treatments` - Get all treatments
- `GET /api/v1/treatments/{id}` - Get treatment by ID
- `POST /api/v1/treatments` - Create treatment
- `PUT /api/v1/treatments/{id}` - Update treatment
- `DELETE /api/v1/treatments/{id}` - Delete treatment
- `GET /api/v1/treatments/category/{category}` - Get treatments by category

### Schedules
- `GET /api/v1/schedules` - Get all schedules
- `GET /api/v1/schedules/dentist/{dentistId}` - Get schedules by dentist
- `POST /api/v1/schedules` - Create schedule
- `PUT /api/v1/schedules/{id}` - Update schedule
- `DELETE /api/v1/schedules/{id}` - Delete schedule

### Dashboard
- `GET /api/v1/dashboard/stats` - Get dashboard statistics

## Setup Instructions

### Backend Setup

1. Install MySQL database
2. Update `application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/backend_c
   spring.datasource.username=root
   spring.datasource.password=
   ```
3. Build and run:
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

### Frontend Setup

1. Install dependencies:
   ```bash
   cd frontend-c
   npm install
   ```
2. Start development server:
   ```bash
   npm run dev
   ```
3. Build for production:
   ```bash
   npm run build
   ```

## Technology Stack

### Backend
- Java 21
- Spring Boot 3.5.11
- Spring Data JPA
- MySQL
- JWT for authentication
- Lombok

### Frontend
- React 19
- TypeScript
- Vite
- React Router
- Axios
- CSS3

## Color Scheme

- **Primary (Teal):** `#00d4d4`
- **Secondary (Pink):** `#ff69b4`
- **Text:** `#333`
- **Light Gray:** `#f0f0f0`
- **Light Background:** `#fafafa`

## Responsive Design

All pages are fully responsive and work on:
- Desktop (1024px and above)
- Tablet (768px - 1023px)
- Mobile (below 768px)

## Authentication

- JWT-based authentication
- Access tokens stored in localStorage
- User roles: Patient, Dentist, Admin
- Protected routes based on roles

## Future Enhancements

- [ ] Payment integration
- [ ] Email notifications
- [ ] SMS reminders
- [ ] Video consultation support
- [ ] Patient medical history tracking
- [ ] Advanced scheduling algorithms
- [ ] Mobile app
- [ ] Multi-language support
- [ ] Rating and review system
- [ ] Report generation

## License

This project is proprietary and confidential.

## Author

Software Engineering Team 2026
