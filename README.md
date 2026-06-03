# Warehouse PLC Automation Dashboard

Interactive React/Vite dashboard for a warehouse PLC automation simulation.

## Features

- Dashboard overview
- Lighting and roof control
- HVAC and temperature control
- Fire emergency sequence
- Rack storage logic
- Tank and drain control
- Physical PLC panel reference with interactive hotspots
- Leak sensor logic: alarm + emergency lights ON, primary and backup pumps OFF, immediate reset when leak clears

## Run locally

```bash
npm install
npm run dev
```

Open the local URL shown by Vite, usually:

```text
http://localhost:5173
```

## Build

```bash
npm run build
```

The production files will be created in the `dist` folder.

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload all files from this folder.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **GitHub Actions**.
5. Push to the `main` branch.
6. Open the **Actions** tab and wait for the deploy workflow to finish.
7. Your shareable link will appear in **Settings → Pages**.

## Notes

The PLC panel image is embedded directly in `src/App.tsx`, so no separate image upload is required.
