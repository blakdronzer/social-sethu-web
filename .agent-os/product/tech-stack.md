# Technical Stack

> Last Updated: 2025-08-01
> Version: 1.1.0

## Core Technologies

### Application Framework
- **Framework:** Laravel
- **Version:** 12.x (latest stable)
- **Language:** PHP 8.2+

### Database System
- **Primary Database:** MariaDB
- **Version:** 10.11+
- **ORM:** Eloquent (Laravel native)

### Frontend Framework
- **Template Engine:** Laravel Blade for complex interfaces
- **Interactive Components:** Livewire 3.0 for small/medium reactive features
- **JavaScript:** Alpine.js for client-side interactivity
- **Build Tool:** Vite (Laravel native integration)
- **Architecture:** Modular, reusable component design

### Import Strategy
- **Strategy:** Node modules
- **Package Manager:** npm
- **Node Version:** 22 LTS

### CSS Framework
- **Framework:** TailwindCSS
- **Version:** 4.0+
- **Approach:** Utility-first with custom components

### UI Component Library
- **Library:** Modular Blade/Livewire components
- **Component Strategy:** 
  - Blade components for complex, data-heavy interfaces
  - Livewire components for interactive, real-time features
  - Reusable component patterns for consistency
- **Design System:** In-house component library with atomic design principles
- **Accessibility:** WCAG 2.1 AA compliant

### Fonts Provider
- **Provider:** Self-hosted Google Fonts
- **Primary Font:** Inter
- **Fallback:** System fonts

### Icon Library
- **Library:** Lucide Icons
- **Implementation:** SVG sprites
- **Custom Icons:** As needed for social media platforms

## Infrastructure

### Application Hosting
- **Provider:** Neevcloud
- **Environment:** Custom cloud instances
- **Configuration:** Load balanced with auto-scaling

### Database Hosting
- **Provider:** Neevcloud
- **Type:** Unmanaged MariaDB instance
- **Backup:** Daily automated backups with 30-day retention

### Asset Hosting
- **Provider:** Amazon S3
- **CDN:** CloudFront
- **Strategy:** Private access with signed URLs for user uploads

### Deployment Solution
- **CI/CD:** GitHub Actions
- **Strategy:** Branch-based deployments
  - main → production
  - staging → staging environment
- **Zero-downtime:** Rolling deployments

### Code Repository
- **URL:** https://github.com/[to-be-determined]/social-sethu-web
- **Access:** Private repository
- **Branching:** Git Flow strategy

## API Architecture

### Service Layer Design
- **Pattern:** Repository pattern with service layer
- **API Type:** RESTful API
- **Authentication:** Laravel Sanctum for API tokens
- **Documentation:** 
  - OpenAPI/Swagger specification (mandatory for all endpoints)
  - Auto-generated using L5-Swagger package
  - Interactive API documentation at /api/documentation

### Mobile App Support
- **Strategy:** Shared business logic via API endpoints
- **Format:** JSON responses
- **Versioning:** URL-based API versioning (/api/v1)

## File Storage

### User Uploads
- **Images:** S3 with image optimization pipeline
- **PDFs:** S3 with virus scanning
- **Videos:** S3 with size limits and encoding queue
- **Access Control:** Signed URLs with expiration

## Security

### Authentication
- **Method:** Laravel native authentication
- **2FA:** Optional two-factor authentication
- **Session:** Database sessions with Redis cache

### Payment Integration
- **Gateway:** To be determined (Razorpay/Stripe recommended)
- **Escrow:** Custom escrow implementation
- **Security:** PCI DSS compliance through payment gateway

## Development Tools

### Code Quality
- **Linter:** PHP CS Fixer
- **Static Analysis:** PHPStan Level 8
- **Testing:** PHPUnit for backend, Playwright for E2E

### Development Environment
- **Local:** Laravel Sail (Docker-based)
- **IDE:** VS Code with PHP and Laravel extensions
- **Version Control:** Git with conventional commits

## Performance Optimization

### Caching
- **Cache Driver:** Redis
- **Strategy:** Query caching, view caching, API response caching
- **CDN:** CloudFront for static assets

### Queue System
- **Driver:** Redis
- **Workers:** Supervisor-managed queue workers
- **Jobs:** Email notifications, video processing, report generation

## Monitoring

### Application Monitoring
- **APM:** To be determined (New Relic/Datadog recommended)
- **Error Tracking:** Sentry
- **Uptime:** UptimeRobot

### Analytics
- **User Analytics:** Google Analytics 4
- **Custom Events:** In-house event tracking
- **Business Metrics:** Custom dashboard for super admin