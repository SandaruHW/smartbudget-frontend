# SmartBudget Frontend

This is the **frontend** application for **SmartBudget** — a modern expense tracker and budget manager built with Angular 17 and TypeScript.

---

## 🚀 Features

- User registration and login with JWT authentication
- Add, edit, and delete expenses
- View expense dashboard with interactive charts
- Responsive design for desktop and mobile
- Communicates with SmartBudget backend API

---

## 🛠️ Tech Stack

- Angular 17 + TypeScript
- Angular Router for navigation
- HTTPClient for REST API communication
- ngx-charts / Chart.js for data visualization
- Tailwind CSS (optional for styling)
- JWT token handling with @auth0/angular-jwt

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (version 18.0 or higher)
- **npm** (version 9.0 or higher) or **yarn**
- **Angular CLI** (version 17.0 or higher)

```bash
npm install -g @angular/cli
```

---

## 🚀 Getting Started

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/SandaruHW/smartbudget-frontend.git
   cd smartbudget-frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Configure environment**
   - Copy `src/environments/environment.example.ts` to `src/environments/environment.ts`
   - Update the API endpoint to match your backend server:
   ```typescript
   export const environment = {
     production: false,
     apiUrl: 'http://localhost:8080/api' 
   };
   ```

### Development Server

Run the development server:

```bash
ng serve
```

Navigate to `http://localhost:4200/`. The application will automatically reload if you change any source files.

### Build

To build the project for production:

```bash
ng build
```

The build artifacts will be stored in the `dist/` directory.

---

## 📁 Project Structure

```
src/
├── app/
│   ├── components/          # Reusable UI components
│   ├── pages/              # Page components
│   ├── services/           # Angular services
│   ├── models/             # TypeScript interfaces/models
│   ├── guards/             # Route guards
│   └── interceptors/       # HTTP interceptors
├── assets/                 # Static assets
├── environments/           # Environment configurations
└── styles/                # Global styles
```

---

## 🔧 Configuration

### API Integration

The frontend communicates with the SmartBudget backend API. Make sure to:

1. Update the `apiUrl` in your environment files
2. Ensure the backend server is running
3. Configure CORS settings on your backend if needed

### Authentication

JWT tokens are automatically handled by the `@auth0/angular-jwt` library. Tokens are stored in localStorage and included in API requests.

---

## 🧪 Running Tests

### Unit Tests

```bash
ng test
```

### End-to-End Tests

```bash
ng e2e
```

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🔗 Related Projects

- [SmartBudget Backend](https://github.com/SandaruHW/smartbudget-backend) - The backend API for this application

---

## 📞 Support

If you have any questions or need help, please open an issue or contact the development team.