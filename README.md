# VoxFlow AI — Voice-First Retail OS for Bharat

**Live Demo:** https://voxflow-ai-rouge.vercel.app

VoxFlow AI enables India's 1.2+ crore kirana retailers to manage daily credit (udhaar), itemized billing, inventory alerts, and WhatsApp UPI collections purely through natural Hinglish/Hindi voice commands.

## Quick Start (Docker Compose)
The application starts and renders the full interactive dashboard even without a `.env` file or API keys:

\`\`\`bash
docker compose up --build
\`\`\`
Open `http://localhost:5173` in Chrome/Edge.

## Environment Variables
See `.env.example`. No secret keys are required to launch and test the core voice ledger, fractional math parser, UPI QR generator, and WhatsApp receipt workflows.
