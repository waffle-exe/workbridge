# WorkBridge marketing site / Alpha 3

Deploy `index.html` as a static site (Vercel: Other / no build command). It preserves the supplied bilingual website, responsive navigation, animation and synthetic demo. It includes the user's Firebase browser configuration and loads the Firebase SDK only after analytics consent or explicit inquiry submission. No Firebase Analytics SDK, fake counters or automatic sending.

Edit `window.WORKBRIDGE_CONFIG` near the first script: `workspaceUrl` = actual deployed, approved workspace URL (leave empty for local installation docs); `githubUrl` = actual public CLI repo; `contactEmail` = verified business email for optional draft fallback. Do not use localhost for public customers. Enable providers, authorized domains and secure database rules per FIREBASE-SETUP.md before public launch. Keep admin separate. The public CLI and live customer workspace are not static websites.
