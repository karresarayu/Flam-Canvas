 Demo Link - https://flam-canvas.onrender.com/

# Drawing Canvas - Real-Time Collaborative Drawing Application

A real-time multi-user drawing application that allows multiple users to draw on the same canvas simultaneously. Users can collaborate, see each other's drawings in real-time, and interact with various drawing tools.

## Features

- Real-time collaborative drawing
- Multiple users can draw simultaneously
- Live cursor tracking
- Color picker and brush size selection
- Undo/redo functionality 
- User authentication system
- Responsive design

## Tech Stack

- **Frontend**: HTML5 Canvas, JavaScript
- **Backend**: Node.js, Express.js
- **Real-time Communication**: Socket.IO
- **Database**: MongoDB
- **Authentication**: JWT (JSON Web Tokens)

## Prerequisites

- Node.js (v14 or higher)
- MongoDB installed and running
- Modern web browser with WebSocket support

## Setup Instructions

1. Clone the repository:
   ```bash
   git clone https://github.com/karresarayu/Flam-Canvas.git
   cd Flam-Canvas
   ```

2. Install dependencies:
   ```bash
   npm install
   ```



4. Start the application:
   ```bash
   npm start
   ```

The application will be available at `http://localhost:5050`

## Testing with Multiple Users

To test the collaborative features with multiple users:

1. Open the application in multiple browser windows or tabs
2. Register different user accounts or log in with existing ones
3. Each window will represent a different user
4. Start drawing in any window to see real-time updates across all sessions
5. Try different features like:
   - Drawing with different colors
   - Using various brush sizes
   - Testing the undo/redo functionality
   - Observing cursor movements across sessions



## Time Spent on Project

The project development time was distributed across the following areas:

- Initial Setup and Planning: 8 hours
- Backend Development: 20 hours
  - Server setup
  - WebSocket implementation
  - Authentication system
  - Database integration
- Frontend Development: 25 hours
  - Canvas implementation
  - Real-time drawing features
  - UI/UX design
  - User authentication interface
- Testing and Bug Fixes: 15 hours
- Documentation: 5 hours

Total Time: Approximately 73 hours

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License.
