1. Install FirebaseAdmin NuGet Package:

cd c:\One0One\Services\ooo.utility
dotnet add package FirebaseAdmin

Correct Steps to Get Firebase Service Account Key:
Go to Firebase Console: [https://console.firebase.google.com](vscode-file://vscode-app/c:/Users/yogesh.pagare/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

Create/Select Project: Click your project (or create new one)

Click the Gear Icon (⚙️) next to "Project Overview" at the top left

Click "Project settings"

Click the "Service accounts" tab (at the top, next to "General", "Cloud Messaging", etc.)

You'll see a section with "Firebase Admin SDK"

Select your language: Choose ".NET" or keep default

Click "Generate new private key" button (at the bottom)

Confirm in the popup dialog

Save the JSON file - It will download automatically (keep it safe!)
