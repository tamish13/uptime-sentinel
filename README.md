
   # UptimeSentinel

   UptimeSentinel is a tool for automated uptime monitoring and cron job management for distributed systems.

   ## API Documentation

   ### GET /api/uptime

   * Returns the current uptime of the system
   * Response: `{ uptime: number }`

   ### POST /api/cron

   * Creates a new cron job
   * Request Body: `{ jobName: string, jobExpression: string }`
   * Response: `{ message: string }`

   ### GET /api/task

   * Simulates a complex task
   * Query Parameters: `taskId: string`
   * Response: `{ result: string }`

   ## Getting Started

   1. Clone the repository
   2. Install dependencies with `npm install`
   3. Start the server with `npm start`
   4. Open `http://localhost:3000` in your browser
   