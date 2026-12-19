# SkillSwap

SkillSwap is a full-stack MERN application designed
to connect individuals who want to teach and learn
skills through a collaborative skill exchange platform.

## Features

- User registration and authentication
- Secure JWT-based authentication
- User profile management
- Teach and learn skill listings
- Skill exchange requests
- Accept, reject and cancel requests
- Session scheduling and confirmation
- Session completion tracking
- User ratings and feedback
- User reliability tracking
- Notifications
- User reporting system

## Technology Stack

### Frontend
- React.js
- Vite
- Tailwind CSS

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas

### Authentication
- JSON Web Tokens (JWT)

## Project Structure

```text
skillswap/
├── client/
├── server/
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm
- MongoDB
- Git

### Clone the Repository

```bash
git clone https://github.com/Keerthanars01/skillswap.git
cd skillswap
```

### Install Frontend Dependencies

```bash
cd client
npm install
```

### Install Backend Dependencies

```bash
cd ../server
npm install
```

### Environment Configuration

Configure the required MongoDB connection,
JWT secret and other environment variables
before starting the application.

Never commit sensitive credentials or .env files.

### Run the Frontend

```bash
cd client
npm run dev
```

Start the backend using the script specified
in server/package.json.

## Project Objectives

- Encourage collaborative learning.
- Make skill sharing more accessible.
- Connect people with complementary skills.
- Build a community-driven learning platform.

## Contributing

Contributions, suggestions and bug reports
are welcome.

Fork the repository, create a branch,
make your changes and submit a pull request.

## Maintainer

Keerthana R S

## Future Improvements

- Real-time messaging
- Improved skill recommendations
- Automated testing
- Enhanced accessibility
- Improved mobile experience
