### Stage 1: build the SPA ####################################################
FROM node:26-alpine@sha256:e88a35be04478413b7c71c455cd9865de9b9360e1f43456be5951032d7ac1a66 AS build

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .

# Point the built app at the nginx proxy path (same host, /api/ prefix)
ENV VITE_API_BASE_URL=""

RUN npm run build

### Stage 2: serve with nginx #################################################
FROM nginx:alpine@sha256:54f2a904c251d5a34adf545a72d32515a15e08418dae0266e23be2e18c66fefa

COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
