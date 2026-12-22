FROM node:26.15.1-alpine

# Pull in any apk security patches that haven't yet landed in the upstream
# node:26-alpine tag (the trivy/grype scan in delivery.yml fails the build on
# fixable CRITICALs, so we can't wait for Docker Hub to rebuild the base).
RUN apk -U --no-cache upgrade

WORKDIR /app

# Install deps first for layer caching. npm is removed afterwards: every npm
# release bundles its own copies of tar/glob/minimatch, which the image scan
# flags and which can't be patched from here. The app runs on node alone.
COPY package.json package-lock.json* ./
RUN npm install --no-audit --no-fund \
 && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx /root/.npm

# Source + seed
COPY tsconfig.json ./
COPY src ./src
COPY db.seed.json ./

RUN mkdir -p /data

EXPOSE 3001

# Same as `npm run start` (npm is not in the image).
CMD ["node_modules/.bin/tsx", "src/index.ts"]
