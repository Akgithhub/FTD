
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

ARG REACT_APP_API_URL
ENV REACT_APP_API_URL=$REACT_APP_API_URL

# Print environment and dependency versions
RUN node --version && npm --version
RUN npm ls react-scripts

# Build with verbose output
RUN CI=false npm run build -- --verbose

RUN npm install -g serve

EXPOSE 3000

CMD ["serve", "-s", "build", "-l", "3000"]
