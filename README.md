# Background image uploads in Flutter

Take a photo offline, close the app, and have it upload later. This demo is how I found out what iOS and Android really allow.

It queues images in Hive and uploads them with [workmanager](https://pub.dev/packages/workmanager). A small Flask server receives them and can fail on purpose, so you can watch the retries.

## What I found

| App state | Android | iOS |
| :-- | :-- | :-- |
| Open | Runs | Runs |
| In the background | Runs | Runs, when iOS decides to |
| Closed by the user | Runs | Doesn't run |

**On iOS, the background task couldn't read the image file** from the app's documents directory. So the queue stores the image's bytes in Hive instead of a path to a file.

## How it works

```mermaid
flowchart LR
  A[Camera or gallery] --> Q[(Hive queue<br/>image bytes)]
  Q --> O[One-off task<br/>on every launch]
  Q --> P[Periodic task<br/>every 15 minutes]
  Q --> B[Buttons in the app]
  O --> S[Upload]
  P --> S
  B --> S
  S -->|200| D[Removed from queue]
  S -->|error| Q
```

- **Two background tasks.** The one-off task clears the queue soon after launch. The periodic one catches what is left.
- **Limits that fit iOS.** A background run stops at 25 seconds to stay under the system's 30. It sends three images at most and gives each one 10 seconds.
- **Retries that end.** After five failed background attempts, an image is marked as failed and waits for you. Retrying by hand doesn't count towards the five.

The code to read first is [`workmanager_service.dart`](lib/services/workmanager_service.dart) and [`upload_service.dart`](lib/services/upload_service.dart).

## Try it

Start the server on macOS or Linux. The script installs its Python packages if they are missing, and prints the address to use:

```bash
./start_server.sh
```

Then run the app with `flutter run`, on a phone on the same Wi-Fi. Paste the server's address into the app and press **Save**.

To see the retries, make the server refuse uploads:

```bash
curl -X POST http://localhost:5001/api/config \
  -H "Content-Type: application/json" \
  -d '{"simulateFailure": true}'
```

On an iPhone, turn on Background App Refresh. iOS treats 15 minutes as the shortest gap and picks the real time itself.
