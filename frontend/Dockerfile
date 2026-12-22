FROM node:26.15.1-alpine

# Pull in any apk security patches that haven't yet landed in the upstream
# node:26-alpine tag (the trivy/grype scan in delivery.yml fails the build on
# fixable CRITICALs, so we can't wait for Docker Hub to rebuild the base).
RUN apk -U --no-cache upgrade

WORKDIR /app

# npm is removed after the install: every npm release bundles its own copies
# of tar/glob/minimatch, which the image scan flags and which can't be patched
# from here. The dev server runs on node alone.
COPY package.json package-lock.json* ./
RUN npm install --no-audit --no-fund \
 && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx /root/.npm

COPY . .

EXPOSE 5173

# Same as `npm run dev -- --host … --port …` (npm is not in the image).
CMD ["sh", "-c", "exec node_modules/.bin/vite --host ${HOST:-0.0.0.0} --port ${PORT:-5173}"]
