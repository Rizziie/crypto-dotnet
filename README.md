# Exchange liveness check in Windows .NET

Adds passive liveness to account checks on a trading app. I put this together in C# for Windows .NET.

Liveness runs on the selfie before the user reaches the document step.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

Keep the engine files next to the built executable, or the service can't find them.

Not production code. Review the thresholds before you ship anything.
