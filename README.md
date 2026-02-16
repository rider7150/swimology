# Swimology

Swimology is a comprehensive swim lesson management system designed for swim schools and organizations. The application provides role-based access for Super Admins, Organization Admins, Instructors, and Parents to manage swim lessons, track student progress, handle enrollments, and send notifications.

## Application Overview

Swimology is a full-stack web application that enables swim schools to:
- Manage multiple organizations with their own admins, instructors, and parents
- Create and manage class levels with customizable skills
- Schedule lessons with instructors
- Track student progress through skill completion
- Handle student enrollments in lessons
- Send push notifications to parents (iOS)
- Provide mobile API endpoints for iOS app integration

### Key Features

- **Multi-Organization Support**: Super admins can manage multiple swim school organizations
- **Role-Based Access Control**: Four user roles (Super Admin, Admin, Instructor, Parent) with appropriate permissions
- **Class Level Management**: Create swim levels with associated skills and track student progress
- **Lesson Scheduling**: Schedule recurring lessons with instructors and manage enrollments
- **Progress Tracking**: Track individual student skill progress (Not Started, In Progress, Completed)
- **Push Notifications**: iOS push notifications for parents via Apple Push Notification Service (APNs)
- **Email Integration**: Email notifications for password resets, welcome messages, and lesson confirmations
- **Mobile API**: RESTful API endpoints for mobile app integration
- **Password Management**: Secure password hashing with bcrypt and password reset functionality

## Technology Stack

### Frontend
- **Next.js 14.1.3** - React framework with App Router
- **React 18.2.0** - UI library
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Accessible component primitives
- **React Hook Form** - Form management
- **Zod** - Schema validation
- **SWR** - Data fetching and caching

### Backend
- **Next.js API Routes** - Server-side API endpoints
- **NextAuth.js 4.24.11** - Authentication and session management
- **Prisma 6.6.0** - ORM and database toolkit
- **PostgreSQL** - Relational database

### Additional Services
- **Resend** - Email service for transactional emails
- **APNs (Apple Push Notification Service)** - iOS push notifications
- **bcryptjs** - Password hashing

### Development Tools
- **ESLint** - Code linting
- **TypeScript** - Type checking
- **Prisma Migrate** - Database migrations

## Prerequisites

- Node.js (v18 or higher recommended)
- PostgreSQL database
- npm, yarn, pnpm, or bun package manager
- Apple Developer account (for push notifications)

## Environment Variables

Create a `.env.local` file in the root directory with the following variables:

### Required Variables

```bash
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/swimology?schema=public"

# NextAuth Configuration
NEXTAUTH_SECRET="your-secret-key-here"  # Generate a random string for production
NEXTAUTH_URL="http://localhost:3000"   # Your application URL

# Application URL (for password reset links)
NEXT_PUBLIC_APP_URL="http://localhost:3000"

# Email Service (Resend)
RESEND_API_KEY="your-resend-api-key-here"
```

### Optional Variables (for Push Notifications)

```bash
# Apple Push Notification Service (APNs) Configuration
APNS_KEY_ID="your_key_id_here"
APNS_TEAM_ID="your_team_id_here"
APNS_BUNDLE_ID="com.swimology.app"
```

### Obtaining Credentials

1. **DATABASE_URL**: PostgreSQL connection string. Format: `postgresql://username:password@host:port/database`
2. **NEXTAUTH_SECRET**: Generate a secure random string (e.g., `openssl rand -base64 32`)
3. **RESEND_API_KEY**: Sign up at [resend.com](https://resend.com) and create an API key
4. **APNS Credentials**: See `push-notification-env-setup.md` for detailed instructions on obtaining Apple Push Notification credentials

### APNs Key File

Place your Apple Push Notification private key file (`APNsKey.p8`) in the root directory of the project. This file should contain your private key from Apple Developer account.

## Installation

1. **Clone the repository** (if applicable)
   ```bash
   git clone <repository-url>
   cd swimology
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Set up environment variables**
   - Create `.env.local` file in the root directory
   - Add all required environment variables (see above)

4. **Set up the database**
   ```bash
   # Generate Prisma Client
   npx prisma generate
   
   # Run database migrations
   npx prisma migrate dev
   
   # (Optional) Seed the database with initial data
   npx ts-node src/scripts/setup-db.ts
   ```

5. **Set up APNs key file** (if using push notifications)
   - Place `APNsKey.p8` file in the root directory
   - Ensure the file contains a valid Apple private key

## Starting the Application

### Development Mode

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

The application will start on [http://localhost:3000](http://localhost:3000) by default.

### Production Mode

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Start the production server**
   ```bash
   npm start
   ```

The production server will start on port 3000 by default (configurable via `PORT` environment variable).

## Stopping the Application

### Development Mode
- Press `Ctrl+C` in the terminal where the dev server is running

### Production Mode
- Press `Ctrl+C` in the terminal where the production server is running
- If running as a service, use your process manager (PM2, systemd, etc.) to stop it

## Database Management

### Running Migrations

```bash
# Create and apply a new migration
npx prisma migrate dev

# Apply migrations in production
npx prisma migrate deploy
```

### Database Scripts

The application includes several utility scripts in `src/scripts/`:

- **setup-db.ts**: Creates a super admin user (email: `super@demo.com`, password: `sts131`)
- **reset-db.ts**: Resets the database and creates a new super admin (email: `super@admin.com`, password: `super`)
- **create-super-admin.ts**: Creates a super admin user
- **seed-swim-levels.ts**: Seeds the database with example swim levels
- **add-example-skills.ts**: Adds example skills to class levels

Run scripts with:
```bash
npx ts-node src/scripts/<script-name>.ts
```

### Prisma Studio

View and edit database data using Prisma Studio:
```bash
npx prisma studio
```

## User Roles

1. **SUPER_ADMIN**: Can manage all organizations
2. **ADMIN**: Manages a specific organization (instructors, class levels, parents)
3. **INSTRUCTOR**: Views and manages assigned lessons, tracks student progress
4. **PARENT**: Views children's lessons, progress, and receives notifications

## Default Credentials

After running `setup-db.ts`, you can log in with:
- **Email**: `super@demo.com`
- **Password**: `sts131`

**Note**: Change these credentials in production!

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/forgot-password` - Request password reset
- `POST /api/auth/reset-password` - Reset password with token

### Mobile API
- `POST /api/mobile/auth` - Mobile authentication
- `POST /api/mobile/register` - Mobile user registration
- `GET /api/mobile/parents/[parentId]/children` - Get parent's children
- `GET /api/mobile/enrollments/next` - Get next enrollment
- `POST /api/mobile/device-tokens` - Register device token for push notifications

### Organizations
- `GET /api/organizations` - List organizations (Super Admin only)
- `POST /api/organizations` - Create organization
- `GET /api/organizations/[id]` - Get organization details

### Lessons & Enrollments
- `GET /api/lessons` - List lessons
- `POST /api/enrollments` - Create enrollment
- `GET /api/enrollments/[id]` - Get enrollment details

### Notifications
- `GET /api/notifications/[parentId]` - Get parent notifications
- `POST /api/notifications` - Create notification

## Project Structure

```
swimology/
├── prisma/
│   ├── schema.prisma          # Database schema
│   └── migrations/            # Database migrations
├── public/                    # Static assets
├── src/
│   ├── app/                   # Next.js App Router pages and API routes
│   │   ├── api/              # API endpoints
│   │   ├── login/            # Login page
│   │   ├── register/         # Registration page
│   │   └── organizations/     # Organization management pages
│   ├── components/           # React components
│   │   ├── auth/             # Authentication components
│   │   ├── organizations/    # Organization components
│   │   ├── instructors/      # Instructor components
│   │   ├── parents/          # Parent components
│   │   └── ui/               # UI components
│   ├── lib/                  # Utility libraries
│   │   ├── auth.ts           # NextAuth configuration
│   │   ├── prisma.ts         # Prisma client
│   │   ├── email.ts          # Email service
│   │   └── apn-service.ts    # Push notification service
│   ├── scripts/              # Database utility scripts
│   └── middleware.ts         # Next.js middleware for route protection
├── APNsKey.p8                # Apple Push Notification private key
├── package.json
└── README.md
```

## Push Notifications Setup

For detailed instructions on setting up iOS push notifications, see `push-notification-env-setup.md`.

Quick setup:
1. Add APNs environment variables to `.env.local`
2. Place `APNsKey.p8` file in the root directory
3. Run database migrations to ensure `DeviceToken` model exists
4. Uncomment push notification code in API routes if needed

## Troubleshooting

### Database Connection Issues
- Verify `DATABASE_URL` is correct
- Ensure PostgreSQL is running
- Check database credentials and permissions

### Authentication Issues
- Verify `NEXTAUTH_SECRET` is set
- Check `NEXTAUTH_URL` matches your application URL
- Ensure session cookies are enabled in your browser

### Email Not Sending
- Verify `RESEND_API_KEY` is set correctly
- Check Resend account status and API limits
- Review email service logs

### Push Notifications Not Working
- Verify APNs environment variables are set
- Check `APNsKey.p8` file exists and is valid
- Ensure device tokens are registered
- Check APNs configuration in `src/lib/apn-service.ts`

## Development

### Linting
```bash
npm run lint
```

### Type Checking
TypeScript type checking is performed during build. For standalone checking:
```bash
npx tsc --noEmit
```

## Deployment

The application can be deployed to:
- **Vercel** (recommended for Next.js)
- **Netlify** (includes Netlify plugin)
- Any Node.js hosting platform

Ensure all environment variables are set in your deployment platform's environment settings.

## License

[Add your license information here]

## Support

For issues and questions, please [create an issue in the repository] or contact the development team.
