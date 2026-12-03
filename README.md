# robots-validator

Checks a robots.txt against what the main crawlers look for.

Paste one in and it walks the file per platform and flags the rules that would block or let through the wrong thing. The comparison files are in public/, one folder per platform, with each expected rule sitting under a `# TYPE | Comment` line.

npm install, npm run dev.
