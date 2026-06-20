# Mini Project Management Portal

A simple task management portal built to match the project requirements.

## Setup

### Backend
```bash
cd backend
npm install
cp .env.example .env
# set MONGO_URI and JWT_SECRET in .env
npm start
```

### MongoDB Setup (Windows)
If MongoDB is not installed, install MongoDB Community Server from https://www.mongodb.com/try/download/community.
Then start MongoDB manually in PowerShell:
```powershell
mongod --dbpath "C:\data\db"
```
If MongoDB is installed as a Windows service, start it with:
```powershell
net start MongoDB
```

### Frontend
```bash
cd frontend
npm install
npm start
```

### Running Tests
```bash
cd backend
npm test
```

## Folder Structure
```
project-root/
frontend/
├─ src/
├─ components/
├─ pages/
└─ services/
backend/
├─ routes/
├─ controllers/
├─ models/
└─ config/
```

## Technical Constraints
Frontend:
- React.js
- Axios
- CSS

Backend:
- Node.js + Express

## API Endpoints
- `POST /auth/register`
- `POST /auth/login`
- `GET /tasks`
- `POST /tasks`
- `PUT /tasks/:id`
- `DELETE /tasks/:id`

## Authentication
The API uses JWT bearer tokens for task route protection.
After logging in, store the token locally and send it in the `Authorization: Bearer <token>` header.

## Example Request
POST /tasks
```json
{
  "title": "Build Login Page",
  "description": "Create a responsive login page",
  "status": "Pending"
}
```

## Database Design
Task Table
| Field | Type |
| --- | --- |
| id | Integer / ObjectId |
| title | String |
| description | Text |
| status | String |
| created_at | Timestamp |

## Assumptions
- This implementation uses MongoDB.
- The frontend and backend are run separately in development.
- Task status values are `Pending`, `In Progress`, and `Completed`.
