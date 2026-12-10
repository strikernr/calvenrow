# Calvenrow LLC website

Static site, no build step.

## Adding your business address later
Search the .html files for "Calvenrow LLC<br>" (policy pages) and the footer Contact column, and add the address there.

## Deploy (GitHub + Netlify)
1. Create a GitHub repo and push these files to the root.
2. In Netlify: Add new site > Import from Git > pick the repo. Leave build command empty, publish directory `.`.
3. Forms tab > Enable form detection, then redeploy.
4. Add a form-submission email notification to contact@calvenrowmedia.com.
5. Add calvenrow.com under Domain management.
