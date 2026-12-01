# personal-site

Static site for leeransetton.com. Files are in `site/`, served by nginx (`nginx.conf`, port 8080).

Pushing to `master` builds `ghcr.io/leeransetton/personal-site` (`.github/workflows/release.yml`);
the devops repo's Flux deploys the new image automatically.
