# CP Challenge 2026

CP Challenge 2026 is a competitive-programming challenge leaderboard. It has a React web app for displaying participant standings, an AWS Lambda API for registering participants and serving leaderboard data, and a worker that collects programming-platform statistics.

## Tracks and scoring

The challenge supports two tracks:

- **Beginner's Track** — LeetCode activity, including active days, streaks, accepted problems, and challenge-period solves.
- **Competitive Track** — contest participation and rating changes from LeetCode and Codeforces.
- **Both Tracks** — participants can be included in both leaderboards.

The worker calculates challenge metrics from **November 15, 2026** onward. Beginner-track statistics include maximum and current streaks, active days, total accepted problems, and challenge-period accepted problems. Competitive-track statistics include contests attended and net rating changes for each platform.

Statistics are retrieved from LeetCode and Codeforces and saved to DynamoDB. They may change when the worker runs and when the external platforms update their data.

## Project structure

```text
.
├── server/
│   ├── lambda_function.py  # API handler for GET and POST requests
│   └── users.py            # DynamoDB registration and participant lookup
├── web/
│   ├── src/                # React + TypeScript frontend
│   └── package.json        # Frontend dependencies and scripts
└── worker/
    ├── beginner_track.py   # LeetCode activity and problem statistics
    ├── cp_track.py         # LeetCode and Codeforces contest statistics
    └── worker.py           # Updates participant statistics in DynamoDB
```

## Requirements

- Node.js and npm
- Python 3
- An AWS account with access to DynamoDB
- AWS credentials configured for local development, or an appropriate IAM execution role when deployed
- An API endpoint for the frontend to call

## Run the web app locally

1. Open a terminal in the `web` directory:

   ```bash
   cd web
   ```

2. Install frontend dependencies:

   ```bash
   npm ci
   ```

3. Create `web/.env.local` and set the API Gateway URL:

   ```dotenv
   VITE_BASE_URL=https://YOUR_API_ID.execute-api.YOUR_REGION.amazonaws.com/YOUR_STAGE
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed by Vite.

To create a production build or run the linter:

```bash
npm run build
npm run lint
```

## Backend and AWS setup

The backend uses a DynamoDB table to store participant profiles. The table must have string partition and sort keys named `PK` and `SK`. Participant profiles use keys in this format:

```text
PK = STUDENT#<ENROLLMENT_NUMBER>
SK = PROFILE
```

The API Lambda code is in `server/`. Deploy `lambda_function.py` and `users.py` together, and configure the Lambda handler as:

```text
lambda_function.lambda_handler
```

Set these Lambda environment variables:

| Variable | Description |
| --- | --- |
| `TABLE_NAME` | DynamoDB table name |
| `REGION_NAME` | AWS region containing the table |
| `CLIENT_URL` | Allowed frontend origin for CORS |

Configure API Gateway to route `GET`, `POST`, and `OPTIONS` requests to this Lambda. The Lambda's execution role needs permission to read and write participant items in the DynamoDB table.

## Run the statistics worker

The worker reads participant profiles from DynamoDB, fetches statistics from LeetCode and Codeforces, and updates the corresponding profile records.

Set `TABLE_NAME` and `REGION_NAME` in the environment, and ensure AWS credentials are available to the process. Install the AWS SDK for Python, then run the worker from the repository root:

```bash
python -m pip install boto3
python worker/worker.py
```

The worker can also be deployed as a Lambda function using `worker.handler` as its handler. To refresh leaderboard data automatically, configure a schedule in your AWS environment to invoke the worker.

## API overview

The API is served by the Lambda function.

### Get leaderboard data

```http
GET <API_URL>
```

Returns participant data and both track leaderboards. To request a specific track:

```http
GET <API_URL>?track=beginner
GET <API_URL>?track=competitive
```

### Register or update a participant

```http
POST <API_URL>
Content-Type: application/json
```

Example request:

```json
{
  "name": "Example Participant",
  "enr_no": "ABC123",
  "track": "Both Tracks",
  "email": "participant@example.com",
  "leetcode_id": "leetcode-handle",
  "codeforces_id": "codeforces-handle"
}
```

The enrollment number can also be sent as `enrollment_number`. The API uses the enrollment number to identify a participant; submitting the participant again updates their profile.

## Notes

- The frontend reads the API URL from `VITE_BASE_URL`.
- Configure `CLIENT_URL` to match the deployed frontend origin so browser requests pass the API's CORS checks.
- The worker calls external programming-platform APIs. Their availability, response data, or rate limits can affect refresh results.
- Do not commit AWS credentials or private environment files to the repository.
