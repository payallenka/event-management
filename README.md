# Event Management System

A full-stack event management application built with React.js frontend and Spring Boot backend, featuring real-time updates via WebSocket connections.

## Features

- **Event Management**: Create, edit, and delete events with detailed information
- **Task Management**: Add and track tasks for each event with completion status
- **Attendee Management**: Manage event attendees with confirmation status
- **Real-time Updates**: Live synchronization across all clients using WebSocket
- **Role-based Access**: Admin and User roles with different permissions
- **Calendar View**: Interactive calendar interface for event visualization
- **Responsive Design**: Modern, dark-themed UI that works on all devices

## Tech Stack

### Frontend
- **React.js** - Component-based UI library
- **JavaScript (ES6+)** - Modern JavaScript features
- **CSS3** - Styling with gradients and animations
- **WebSocket** - Real-time communication
- **React Icons** - Icon library for UI components

### Backend
- **Spring Boot** - Java-based backend framework
- **Spring WebSocket** - Real-time communication
- **Spring Data JPA** - Database abstraction layer
- **RESTful APIs** - HTTP-based web services
- **Maven** - Dependency management

## Project Structure

```
webknot/
├── frontend/                 # React.js application
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   ├── pages/          # Main application pages
│   │   ├── contexts/       # React context providers
│   │   ├── hooks/          # Custom React hooks
│   │   └── lib/           # Utility libraries
│   ├── public/            # Static assets
│   └── package.json       # Frontend dependencies
├── backend/                # Spring Boot application
│   └── demo/
│       ├── src/
│       │   └── main/
│       │       ├── java/   # Java source code
│       │       └── resources/ # Configuration files
│       └── pom.xml        # Backend dependencies
└── README.md             # Project documentation
```

## Setup and Installation

### Prerequisites
- **Node.js** (v14 or higher)
- **Java** (v11 or higher)
- **Maven** (v3.6 or higher)
- **Git**

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend/demo
   ```

2. Install dependencies and build:
   ```bash
   mvn clean install
   ```

3. Run the Spring Boot application:
   ```bash
   mvn spring-boot:run
   ```

   The backend server will start on `http://localhost:8080`

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

   The frontend application will start on `http://localhost:5173`

## Usage

1. **Access the Application**: Open your browser and navigate to `http://localhost:5173`

2. **Login**: Use the login system with Admin or User credentials

3. **Create Events**: 
   - Admins can create new events using the "Add Event" button
   - Fill in event details: name, description, location, and date

4. **Manage Tasks**:
   - Click on any event to view details
   - Add tasks related to the event
   - Mark tasks as completed in real-time

5. **Manage Attendees**:
   - Add attendees with name and email
   - Track attendance status (pending/confirmed)

6. **Real-time Updates**: 
   - All changes are synchronized across all connected clients
   - Live connection status indicator in the header

## API Endpoints

### Events
- `GET /api/events` - Get all events
- `POST /api/events` - Create new event
- `PUT /api/events/{id}` - Update event
- `DELETE /api/events/{id}` - Delete event

### Tasks
- `GET /api/events/{eventId}/tasks` - Get event tasks
- `POST /api/events/{eventId}/tasks` - Create task
- `PUT /api/events/{eventId}/tasks/{taskId}` - Update task
- `DELETE /api/events/{eventId}/tasks/{taskId}` - Delete task

### Attendees
- `GET /api/events/{eventId}/attendees` - Get event attendees
- `POST /api/events/{eventId}/attendees` - Add attendee
- `PUT /api/events/{eventId}/attendees/{attendeeId}` - Update attendee
- `DELETE /api/events/{eventId}/attendees/{attendeeId}` - Remove attendee

### WebSocket
- `ws://localhost:8080/ws/events` - WebSocket endpoint for real-time updates

## Features in Detail

### Real-time Synchronization
- **WebSocket Integration**: Instant updates across all connected clients
- **Connection Monitoring**: Visual indicator showing connection status
- **Automatic Reconnection**: Robust reconnection logic with exponential backoff

### User Interface
- **Modern Design**: Dark theme with gradient backgrounds
- **Responsive Layout**: Works seamlessly on desktop and mobile
- **Interactive Calendar**: Monthly view with event indicators
- **Smooth Animations**: CSS transitions and keyframe animations

### Role-based Access Control
- **Admin Users**: Full CRUD operations on events, tasks, and attendees
- **Regular Users**: View-only access with task completion capabilities
- **Secure Authentication**: Protected routes and API endpoints

## Testing

### Frontend Testing
```bash
cd frontend
npm test
```

### Backend Testing
```bash
cd backend/demo
mvn test
```

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit your changes: `git commit -m 'Add new feature'`
4. Push to the branch: `git push origin feature/new-feature`
5. Submit a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Authors

- **Payal Lenka** - *Initial Development* - [payallenka](https://github.com/payallenka)

## Acknowledgments

- Built as part of Webknot Technologies internship assignment
- React.js and Spring Boot communities for excellent documentation
- Contributors and testers who provided valuable feedback

## Support

For support and questions:
- Email: payalm.lenka@example.com
- GitHub Issues: [Create an issue](https://github.com/payallenka/event-management/issues)

---

**Made with care for efficient event management**
