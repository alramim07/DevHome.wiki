## 📖 Documentation {#documentation}

### 🔧 Quick Start
1. **Clone & Setup**
   ```bash
   git clone https://github.com/lynsromero/DevHome.git
   cd DevHome
   composer run setup
   ```

2. **Configure Environment**
   ```bash
   cp .env.example .env
   # Edit .env with your database & mail credentials
   ```

3. **Run Development Server**
   ```bash
   composer run dev
   ```

### 🔐 Default Credentials
| Role | Email | Password |
|------|-------|----------|
| **Super Admin** | `devhomeadmin@gmail.com` | `DevhOme@sp01` |
| **Demo Member** | `john.doe@example.com` | `password` |

### 🌐 Key Routes
| Purpose | URL |
|---------|-----|
| Homepage | `/` |
| Admin Login | `/login` |
| Admin Dashboard | `/dashboard` |
| Projects Admin | `/add-project`, `/project-list` |
| Blog Admin | `/add-blog`, `/blog-list` |
| Team Management | `/positions`, `/teams`, `/members` |
| Public Blog | `/blog/{slug}` |
| Team Profiles | `/team/{slug}` |
| Project View | `/project/{slug}` |
| Sitemap | `/sitemap.xml` |
| Robots.txt | `/robots.txt` |

### 🛡️ RBAC Permissions
| Section | Description |
|---------|-------------|
| `projects` | Project CRUD operations |
| `blog` | Blog CRUD operations |
| `team_management` | Positions, Teams, Members management |
| `website_settings` | Site configuration |
| `website_contacts` | Contact form submissions |
| `join_requests` | Team join requests |
| `email_list` | Email submissions |
| `todo` | Task management |

### 🛡️ RBAC Roles
| Role | Permissions |
|------|-------------|
| **Super Admin** | All sections + user/role management + super admin protection |
| **Admin** | Granted sections only |
| **Member** | Granted sections only (position preset pre-fills) |

### 🔧 Key Artisan Commands
```bash
# Testing
php artisan test                    # Run all tests (110 tests)
php artisan test --filter=SitemapTest

# Cache Management
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan cache:clear

# Database
php artisan migrate --force
php artisan db:seed --force

# Assets
npm run build
npm run dev
```

### 🚀 Deployment
```bash
# Production Build
npm run build
composer install --optimize-autoloader --no-dev

# Database
php artisan migrate --force
php artisan db:seed --force

# Optimization
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan optimize
```

### 🔧 Environment Variables
```bash
APP_NAME=DevHome
APP_URL=https://yourdomain.com
APP_DEBUG=false

DB_CONNECTION=mysql
DB_HOST=your-db-host
DB_DATABASE=your-db
DB_USERNAME=your-user
DB_PASSWORD=your-password

MAIL_MAILER=smtp
MAIL_HOST=your-mail-server
MAIL_PORT=587
MAIL_USERNAME=your-email
MAIL_PASSWORD=your-password

BROWSERSHOT_CHROME_PATH=/usr/bin/google-chrome
```

---

## 📞 Support

- 📧 **Email**: [sakibramim4@gmail.com](mailto:sakibramim4@gmail.com)
- 🐛 **Issues**: [GitHub Issues](https://github.com/lynsromero/DevHome/issues)

---

<div align="center">

**⭐ Star this repository if it helped you!**

[🔝 Back to top](#devhome---developer-portfolio-platform)

</div>
