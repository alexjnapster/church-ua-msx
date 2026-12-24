# church-ua-msx

Serves one file, `http://msx.rescueukraine.com/msx/start.json`, so Media Station X can start Church UA Екран without the HTTPS lock.
It only points to `https://churches.tools/msx/content.json`; the app itself always loads over HTTPS.

Keep "Enforce HTTPS" off in Settings → Pages: a redirect from http breaks loading on TVs.
