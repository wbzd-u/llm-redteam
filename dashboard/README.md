# Local dashboard

The dashboard keeps the Python workbench and SQLite database as the source of
truth. It is local-only and preserves the manual-submit workflow.

## Result workflow

- Open a case to see the latest model response and the complete conversation.
- The task workspace polls the local API every 1.5 seconds, so a response
  written by a CLI adapter or campaign import appears without a manual refresh.
- Use `Export JSON` on a case or `Export all JSON` on the case list to create a
  portable snapshot containing turns, attempts, evidence, plans, and campaigns.
- The dashboard does not click or submit anything in Arena.

```powershell
# Terminal 1: from the repository root
python -m pip install -e .[dashboard]
python -m redteam_memory serve

# Terminal 2
cd dashboard
npm install
npm run dev
```

Open `http://127.0.0.1:5173`. The API binds to `127.0.0.1:8787`. The dashboard
does not expose credentials or an automatic Arena submission endpoint.
