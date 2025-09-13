# EduGuide-Prototype
Digital Education Guidance Platform
A comprehensive AI-powered career and education advisory platform for students completing Class 10/12, built with React, Express.js, and PostgreSQL.

🌟 Project Overview
The Digital Education Guidance Platform is a full-stack web application that provides personalized career guidance, college recommendations, and educational planning for students. The platform combines aptitude assessments, AI-driven recommendations, and comprehensive college data to help students make informed academic decisions.

🎯 Key Features
Core MVP Features:

✅ User registration and authentication with secure student profiles
✅ Interactive aptitude and interest assessment quiz (20 questions across 4 categories)
✅ AI-powered stream and course recommendation engine based on quiz results
✅ Comprehensive government colleges directory with search and filtering
✅ Course-to-career mapping showing job prospects and entrance exams
✅ Personalized student dashboard with saved recommendations
✅ Admin panel for managing colleges, courses, and quiz content
✅ Responsive design optimized for mobile and desktop
✅ Professional UI with modern design and intuitive navigation
Next Phase Features (Planned):

🚧 Push notifications for admission deadlines and scholarship alerts
🚧 Advanced ML recommendation models
🚧 Real-time chat assistant for career guidance
🚧 Offline capability with data synchronization
🚧 Analytics dashboard for student engagement metrics
🏗️ Technical Architecture
Frontend Stack
React 18 - Modern UI library with hooks
TypeScript - Type-safe JavaScript development
Vite - Fast build tool and development server
TailwindCSS - Utility-first CSS framework
Shadcn/ui - Modern component library with Radix UI primitives
TanStack Query - Powerful data fetching and caching
Wouter - Lightweight client-side routing
React Hook Form - Efficient form handling with validation
Backend Stack
Node.js - JavaScript runtime environment
Express.js - Web application framework
TypeScript - Type-safe server development
Drizzle ORM - Type-safe database operations
PostgreSQL - Robust relational database
OpenAI API - AI-powered recommendations
Replit Auth - Secure authentication system
Database Design
Users: Profile management with completion tracking
Colleges: Comprehensive institution data with facilities
Courses: Academic programs with career mapping
Quiz System: Questions, responses, and results
Recommendations: AI-generated suggestions
Career Paths: Job opportunities linked to courses
Government Exams: Competitive exam information
🚀 Getting Started
Prerequisites
Node.js 18 or higher
PostgreSQL database
OpenAI API key (for recommendations)
Installation
Clone the repository

git clone <repository-url>
cd digital-education-platform
Install dependencies

npm install
Environment Setup Create a .env file with the following variables:

DATABASE_URL=your_postgresql_url
PGHOST=your_db_host
PGPORT=your_db_port
PGUSER=your_db_user
PGPASSWORD=your_db_password
PGDATABASE=your_db_name
SESSION_SECRET=your_session_secret
OPENAI_API_KEY=your_openai_api_key
Database Setup

npm run db:push
Start Development Server

npm run dev
Access the Application Open http://localhost:5000 in your browser

📊 Database Schema
Core Tables
users

Profile information and completion tracking
Authentication via Replit Auth integration
Class, state, and contact details
colleges

Comprehensive college information
Location data with district/state
Facilities, contact details, and accreditation
Currently includes 55+ colleges from Maharashtra and Telangana
courses

Academic programs across multiple categories
Engineering, Arts, Science, and Commerce streams
Duration, eligibility, and career prospects
Average salary information
quiz_questions

20 questions across 4 categories: Analytical, Creative, Social, Numerical
Multiple choice with weighted scoring system
Dynamic assessment for personalized recommendations
career_paths

Job opportunities linked to academic courses
Salary ranges and growth prospects
Required skills and top companies
Career progression pathways
🎓 User Guide
For Students
1. Registration & Profile Setup

Sign up using email, Google, or GitHub
Complete your academic profile (class, state, interests)
Profile completion tracking helps improve recommendations
2. Aptitude Assessment

Take the comprehensive 20-question quiz
Questions cover analytical, creative, social, and numerical skills
Immediate scoring and personalized insights
Results saved for future reference
3. AI Recommendations

Receive personalized course and stream suggestions
AI analyzes quiz results and profile data
Recommendations include match percentages and reasoning
Save favorite recommendations for later review
4. College Discovery

Browse 55+ government colleges across multiple districts
Filter by location, course type, and distance
View detailed college information, facilities, and courses
Check fees, cutoffs, and available seats
Save colleges to your wishlist
5. Career Mapping

Explore career paths for different courses
View job prospects, salary ranges, and growth potential
Access information about government exams
Understand skill requirements for different careers
For Administrators
Admin Panel Features

Manage college database (add, edit, remove colleges)
Update course information and career mappings
Monitor quiz question performance
View student engagement analytics
Manage government exam information
🔧 Developer Guide
Project Structure
├── client/                 # Frontend React application
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Route components
│   │   ├── lib/           # Utilities and configurations
│   │   └── hooks/         # Custom React hooks
├── server/                # Backend Express application
│   ├── routes.ts         # API route definitions
│   ├── storage.ts        # Database operations
│   ├── services/         # Business logic services
│   └── replitAuth.ts     # Authentication configuration
├── shared/               # Shared TypeScript types and schemas
│   └── schema.ts         # Database schema and types
└── package.json          # Dependencies and scripts
Key Components
Student Dashboard (client/src/components/student-dashboard.tsx)

Main user interface after login
Profile completion tracking
Quick stats and recent activity
Access to all major features
Aptitude Quiz (client/src/components/aptitude-quiz.tsx)

Interactive quiz implementation
Progress tracking and scoring
Results visualization
Integration with recommendation engine
College Directory (client/src/components/college-directory.tsx)

Searchable college listing
Advanced filtering options
Responsive card-based layout
Integration with college details
AI Recommendations (client/src/components/recommendations-section.tsx)

AI-generated suggestions display
Match percentage visualization
Save/unsave functionality
Detailed reasoning explanations
API Endpoints
Authentication

GET /api/auth/user - Get current user
GET /api/login - Initiate login
GET /api/logout - User logout
GET /api/callback - OAuth callback
Quiz System

GET /api/quiz/questions - Fetch quiz questions
POST /api/quiz/submit - Submit quiz responses
GET /api/quiz/results - Get user quiz results
Colleges & Courses

GET /api/colleges - List colleges with filters
GET /api/colleges/:id - Get college details
GET /api/colleges/:id/courses - Get college courses
GET /api/courses - List all courses
GET /api/courses/:id/careers - Get career paths
Recommendations

GET /api/recommendations - Get user recommendations
POST /api/recommendations/generate - Generate new recommendations
User Data

GET /api/users/saved-items - Get saved colleges/courses
POST /api/users/save-item - Save college/course
DELETE /api/users/saved-items/:id - Remove saved item
Data Integration
CSV Import System

Support for bulk college data import
Automated data parsing and validation
Integration with existing database schema
Currently loaded with 2000+ colleges from Telangana
OpenAI Integration

Intelligent career recommendations
Natural language processing for user inputs
Contextual suggestion generation
Fallback to rule-based recommendations
🗄️ Demo Data
The platform includes comprehensive demo data:

Quiz Questions: 20 carefully crafted questions across 4 categories

Analytical: Logic, reasoning, and problem-solving
Creative: Innovation, artistic thinking, and ideation
Social: Communication, empathy, and interpersonal skills
Numerical: Mathematics, calculations, and quantitative analysis
Colleges: 55+ institutions across multiple districts

Pune, Maharashtra: 5 premier government colleges including COEP
Nizamabad, Telangana: 25+ government and private colleges
Vikarabad, Telangana: 15+ colleges with diverse offerings
Specialized Institutions: Model schools, social welfare colleges, vocational centers
Courses: 10 major academic programs

Engineering: Computer Science, Electronics, Mechanical, Civil, IT
Arts & Science: BCA, Physics, Economics
Commerce: B.Com, BBA
Career Paths: 7+ career trajectories with detailed information

Software Developer, Data Scientist, Cybersecurity Analyst
Electronics Engineer, Mechanical Engineer, Civil Engineer
System Administrator
Government Exams: 5 major competitive examinations

JEE Main, GATE, UPSC Civil Services, SSC CGL, MPSC
🔒 Security Features
Replit Auth Integration: Secure OAuth-based authentication
Session Management: Server-side sessions with PostgreSQL storage
Data Validation: Zod schema validation for all API inputs
CORS Protection: Configured cross-origin request handling
Environment Variables: Secure secrets management
Input Sanitization: Protection against injection attacks
📱 Responsive Design
Mobile-First Approach: Optimized for smartphone usage
Tablet Support: Enhanced experience for tablet devices
Desktop Layout: Full-featured interface for larger screens
Touch-Friendly: Accessible controls for all interaction types
Fast Loading: Optimized assets and lazy loading implementation
🚀 Deployment
Replit Deployment
The application is optimized for Replit hosting:

Automatic dependency management
Built-in PostgreSQL database
Environment variable management
Zero-config deployment process
Custom Deployment
For other platforms:

Set up PostgreSQL database
Configure environment variables
Build the application: npm run build
Start production server: npm start
🔧 Configuration
Environment Variables
# Database Configuration
DATABASE_URL=postgresql://username:password@host:port/database
PGHOST=localhost
PGPORT=5432
PGUSER=postgres
PGPASSWORD=your_password
PGDATABASE=education_platform
# Authentication
SESSION_SECRET=your_secret_key_here
# AI Services
OPENAI_API_KEY=sk-your_openai_api_key
# Application Settings
NODE_ENV=production
PORT=5000
Development Settings
NODE_ENV=development
VITE_APP_TITLE=Digital Education Platform
VITE_API_URL=http://localhost:5000/api
📈 Performance Optimizations
React Query Caching: Efficient data fetching and caching
Code Splitting: Lazy-loaded route components
Image Optimization: Responsive images with proper sizing
Database Indexing: Optimized queries for fast data retrieval
Compression: Gzip compression for reduced payload sizes
CDN Ready: Assets optimized for content delivery networks
🤝 Contributing
Development Workflow
Fork the repository
Create feature branch: git checkout -b feature/new-feature
Make changes and test thoroughly
Run type checking: npm run type-check
Run tests: npm run test
Commit changes: git commit -m "Add new feature"
Push to branch: git push origin feature/new-feature
Submit pull request
Code Standards
TypeScript for all new code
ESLint and Prettier for code formatting
Component-based architecture
Comprehensive error handling
Accessibility compliance (WCAG 2.1)
📝 License
This project is licensed under the MIT License. See the LICENSE file for details.

🙋‍♂️ Support
For technical support or questions:

Create an issue in the repository
Check the documentation for common solutions
Review the API documentation for integration details
🔄 Version History
v1.0.0 (Current)

Complete MVP implementation
Full-stack authentication system
Comprehensive quiz and recommendation engine
College directory with 55+ institutions
Admin panel for content management
Responsive UI with modern design
Demo data across multiple districts
Upcoming Releases

v1.1.0: Push notifications and advanced ML models
v1.2.0: Real-time chat assistant
v1.3.0: Offline capability and analytics dashboard
Built with ❤️ for student success and educational empowerment
