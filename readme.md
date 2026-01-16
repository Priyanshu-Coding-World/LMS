# Learning Management System (LMS)

A comprehensive Learning Management System built with modern web technologies, providing a complete platform for online education and tutoring services.

## 🌟 Features

### Multi-User System
- **Admin Panel**: Complete administrative control over courses, tutors, students, and system management
- **Tutor Dashboard**: Tools for instructors to manage classes, students, materials, and sessions
- **Student Portal**: Interactive learning environment with course enrollment, assignments, and progress tracking

### Core Functionality
- **Course Management**: Create, organize, and manage educational courses
- **Class Sessions**: Real-time video conferencing with Jitsi integration
- **Assignment System**: Task creation, submission, and grading capabilities
- **File Management**: Document viewing with PDFTron WebViewer
- **Rating & Reviews**: Comprehensive feedback system for tutors and classes
- **Real-time Communication**: Socket.io-powered messaging and notifications
- **Calendar Integration**: Schedule management with FullCalendar
- **Room Management**: Virtual classroom organization

### Advanced Features
- **Real-time Notifications**: Instant updates using WebSocket technology
- **File Upload & Processing**: Support for various document formats
- **User Authentication**: Secure JWT-based authentication system
- **Responsive Design**: Mobile-friendly Material-UI interface
- **Data Analytics**: Dashboard with charts and progress tracking

## 🛠 Technology Stack

### Backend
- **Runtime**: Node.js 14.15.0
- **Framework**: Express.js with TypeScript
- **Database**: MySQL with Sequelize ORM
- **Real-time**: Socket.io for WebSocket communications
- **Authentication**: JWT (JSON Web Tokens)
- **File Processing**: Multer, image-thumbnail, pdf-thumbnail
- **PDF Generation**: html-pdf, Puppeteer

### Frontend
- **Framework**: React 17 with TypeScript
- **UI Library**: Material-UI (MUI) v4
- **State Management**: Redux with Redux Thunk
- **Routing**: React Router DOM
- **Forms**: Formik with Yup validation
- **Calendar**: FullCalendar React
- **Charts**: Chart.js with react-chartjs-2
- **Video Conferencing**: Jitsi Meet integration
- **Document Viewer**: PDFTron WebViewer
- **Styling**: Styled Components

## 🚀 Quick Start

### Prerequisites
- Node.js 14.15.0 or higher
- MySQL database
- NPM or Yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd LMS-Learning-Management-System
   ```

2. **Install server dependencies**
   ```bash
   npm install
   ```

3. **Install client dependencies**
   ```bash
   cd client
   npm install
   cd ..
   ```

4. **Environment Configuration**
   - Create `.env` file in the root directory
   - Configure database connection and other environment variables

5. **Database Setup**
   - Create MySQL database
   - Run database migrations/setup

### Development

1. **Start the backend server**
   ```bash
   npm run watch    # TypeScript compilation in watch mode
   npm run dev      # Start development server with nodemon
   ```

2. **Start the frontend application**
   ```bash
   cd client
   npm start        # Start React development server
   ```

3. **Production Build**
   ```bash
   npm run build    # Build backend
   cd client
   npm run build    # Build frontend
   ```

## 📁 Project Structure

```
├── src/                    # Backend source code
│   ├── Controllers/        # API controllers
│   ├── Models/            # Database models
│   ├── Middlewares/       # Authentication & validation
│   ├── Hooks/             # Utility functions
│   └── Registry/          # Route & socket registries
├── client/                # Frontend React application
│   ├── src/
│   │   ├── Views/         # Page components
│   │   ├── Component/     # Reusable UI components
│   │   ├── Services/      # API calls & Redux store
│   │   ├── Hooks/         # Custom React hooks
│   │   └── Styles/        # Styling and themes
│   └── public/
└── dist/                  # Compiled backend code
```

## 🔑 Key Components

- **User Management**: Admin, tutor, and student role-based access control
- **Class Management**: Course creation, enrollment, and session handling
- **Communication**: Real-time messaging and notifications
- **Content Management**: File uploads, document viewing, and material organization
- **Assessment**: Assignment creation, submission, and grading system
- **Analytics**: Progress tracking and reporting dashboards

## 📱 User Roles

### Admin
- Manage tutors and students
- Create and organize courses
- Monitor system activity
- Generate reports and analytics

### Tutor
- Create and manage classes
- Upload course materials
- Conduct live sessions
- Grade assignments and provide feedback

### Student
- Browse and enroll in courses
- Attend virtual classes
- Submit assignments
- Track learning progress

## 🔧 Development Status

This LMS platform is actively under development with ongoing improvements to:
- User interface layout for tutor and student views
- File viewing capabilities
- Socket.io real-time features
- Room entry/exit functionality
- Video streaming UI optimization

---

*Built with ❤️ for modern online education*
