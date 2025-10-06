# Foward
online community School

forward/  
├── .gitignore  
├── README.md  
├── xampp-setup-guide.txt (Local hosting instructions)  
├── .htaccess (URL routing rules)  
├── php.ini (XAMPP PHP config)  
├── xampp-vhosts.conf (Virtual host config)  

frontend/  
├── index.php (Homepage)  
├── login.php (Role-based login)  
├── register.php (Registration with CAPTCHA)  
├── about.php (Static page)  
├── contact.php (Static page)  
├── privacy.php (Static page)  
├── assets/  
│   ├── css/  
│   │   ├── style.css (Global)  
│   │   ├── teacher-dashboard.css  
│   │   ├── student-profile.css  
│   │   ├── admin-panel.css  
│   │   └── metaverse.css (3D campus)  
│   ├── js/  
│   │   ├── script.js (Global: form validation)  
│   │   ├── live-collaboration.js (WebRTC)  
│   │   ├── admin-dashboard.js (Chart.js)  
│   │   └── metaverse.js (Three.js)  
│   └── images/  
│       ├── logo.png  
│       ├── bg-campus.jpg  
│       ├── icons/ (Favicons, role badges)  
│       └── plugin-assets/  

├── teacher/  
│   ├── dashboard.php  
│   ├── create-course.php  
│   ├── edit-course.php  
│   ├── schedule.php  
│   ├── gradebook.php  
│   ├── certificates.php  
│   └── reports.php  

├── student/  
│   ├── dashboard.php  
│   ├── course-enroll.php  
│   ├── enrolled-courses.php  
│   ├── lesson-player.php  
│   ├── certificates.php  
│   ├── rewards.php  
│   └── peer-collaboration.php  

└── admin/  
    ├── dashboard.php  
    ├── user-manager.php  
    ├── course-manager.php  
    ├── certificate-issuer.php  
    ├── plugin-store.php  
    ├── audit-logs.php  
    └── settings.php  

backend/  
├── config/  
│   ├── db.php (MySQL credentials)  
│   ├── auth.php (Session settings)  
│   ├── web3.php (Blockchain config)  
│   └── third-party/ (API keys: Zoom, Stripe)  

├── includes/  
│   ├── header.php (Role-based nav)  
│   ├── footer.php (Shared footer)  
│   ├── functions.php (Sanitize, log, redirect)  
│   └── plugins/ (Third-party hooks)  

├── auth/  
│   ├── login.php  
│   ├── register.php  
│   ├── logout.php  
│   └── password-reset.php  

├── teacher/  
│   ├── create-course.php  
│   ├── schedule-handler.php  
│   ├── gradebook.php  
│   └── certificate-issuer.php  

├── student/  
│   ├── enroll-course.php  
│   ├── lesson-progress.php  
│   ├── certificate-request.php  
│   └── reward-redemption.php  

├── admin/  
│   ├── user-manager.php  
│   ├── course-manager.php  
│   ├── certificate-issuer.php  
│   ├── plugin-installer.php  
│   └── audit-logger.php  

├── courses/  
│   ├── view-course.php  
│   ├── lessons/ (lesson-1.php, lesson-2.php...)  
│   ├── quizzes/ (quiz-1.php, quiz-2.php...)  
│   └── assignments/ (assignment-1.php...)  

├── api/  
│   ├── auth/  
│   │   ├── login.php  
│   │   └── register.php  
│   ├── courses/  
│   │   ├── list.php  
│   │   ├── create.php  
│   │   └── enroll.php  
│   ├── certificates/  
│   │   ├── issue.php  
│   │   └── download.php  
│   ├── schedule/  
│   │   ├── availability.php  
│   │   └── book.php  
│   ├── live-class/  
│   │   └── signal.php  
│   ├── rewards/  
│   │   ├── balance.php  
│   │   └── redeem.php  
│   └── plugins/ (Third-party API endpoints)  

└── plugins/  
    ├── zoom-integration.php  
    ├── stripe-payment.php  
    ├── plagiarism-checker.php  
    └── analytics.php  

database/  
├── setup/  
│   └── forward.sql (Initial schema)  
├── migrations/  
│   ├── 001_initial.sql  
│   ├── 002_certificates.sql  
│   ├── 003_schedules.sql  
│   ├── 004_rewards.sql  
│   └── 005_plugins.sql  
├── seeds/  
│   ├── seed_users.sql  
│   ├── seed_courses.sql  
│   └── seed_transactions.sql  
└── backups/  

shared/  
├── templates/  
│   ├── header.php  
│   └── footer.php  
└── utils/  
    ├── sanitize.php  
    ├── pdf-generator.php  
    ├── blockchain-mock.php  
    └── captcha.php  

configs/  
├── .htaccess (URL routing rules)  
├── php.ini (XAMPP PHP settings)  
└── xampp-vhosts.conf (Virtual host)  

docs/  
├── architecture.md  
├── api-docs.md  
├── plugin-dev-guide.md  
└── user-manual.pdf  