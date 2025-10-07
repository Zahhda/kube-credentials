# Kube Credential System

A modern credential issuance and verification system built with React, TypeScript, and Node.js. Easily deploy to Vercel for a seamless user experience.

![Kube Credential System](https://via.placeholder.com/800x400?text=Kube+Credential+System)

## 🚀 Live Demo

Check out the live demo: [Kube Credential System](https://kube-credential.vercel.app)

## ✨ Features

- **Issue Digital Credentials** - Create and manage verifiable credentials
- **Verify Credentials** - Validate credentials with a simple interface
- **Modern UI** - Clean, responsive design with Tailwind CSS
- **Mock Mode** - Test the application without backend services

## 📋 Project Structure

```
kube-credential/
├── frontend/            # React frontend application
│   ├── src/             # Source code
│   ├── public/          # Static assets
│   └── ...              # Configuration files
├── issuance-service/    # Service for issuing credentials
├── verification-service/ # Service for verifying credentials
├── k8s/                 # Kubernetes manifests
└── docker-compose.yml   # Local development setup
```

## 🔧 Quick Start

### Local Development

```bash
# Navigate to the frontend directory
cd frontend

# Install dependencies
npm install

# Start the development server
npm run dev

# Access the frontend at http://localhost:3000
```

### Using Docker Compose (Full Stack)

```bash
# Build and start all services
docker-compose up --build

# Access the frontend at http://localhost:3000
```

## 🚀 Deploying to Vercel

### One-Click Deployment

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fyourusername%2Fkube-credential)

### Manual Deployment

1. **Fork or Clone the Repository**

2. **Connect to Vercel**
   - Sign up or log in to [Vercel](https://vercel.com)
   - Click "New Project" and import your repository
   - Select the frontend directory as the root directory

3. **Configure Project**
   - Framework Preset: Vite
   - Root Directory: `frontend`
   - Build Command: `npm run build`
   - Output Directory: `dist`

4. **Environment Variables** (optional)
   - Add `VITE_ISSUANCE_API` and `VITE_VERIFICATION_API` if you have deployed backend services

5. **Deploy**
   - Click "Deploy" and wait for the build to complete
   - Your app will be available at `https://your-project-name.vercel.app`

### Using Mock Mode

The application includes a mock mode that works without backend services, perfect for Vercel deployment:

- Mock API responses simulate backend functionality
- Green "Mock Mode" indicator shows when using simulated data
- Ideal for demonstrations and UI testing

## API Endpoints

### Issuance Service (http://localhost:3001)

- `POST /issue`: Issue a new credential
  - Request body: `{ "id": "string", "data": object }`
  - Response: `{ "success": true, "message": "Credential issued", "workerId": "string" }`

### Verification Service (http://localhost:3002)

- `POST /verify`: Verify a credential
  - Request body: `{ "id": "string", "data": object }`
  - Response: `{ "success": true, "verified": true, "workerId": "string" }`

## Development

### Prerequisites

- Node.js 14+
- Docker and Docker Compose
- Kubernetes cluster (for production deployment)

### Building Services Individually

#### Issuance Service

```bash
cd issuance-service
npm install
npm run build
npm start
```

#### Verification Service

```bash
cd verification-service
npm install
npm run build
npm start
```

#### Frontend

```bash
cd frontend
npm install
npm run dev  # Development mode
# or
npm run build
```

## License

MIT"# kube-credentials" 
