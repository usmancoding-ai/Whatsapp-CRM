<img width="1595" height="773" alt="Untitled Design (5)" src="https://github.com/user-attachments/assets/b5777b6a-b27b-4971-90e4-10b73622b2f5" />
<img width="1598" height="769" alt="Untitled Design (1)" src="https://github.com/user-attachments/assets/ff37615c-023c-4ffa-b2da-8fb35f1ed400" />



# WhatsApp CRM & Broadcast Platform

A full-stack WhatsApp Customer Relationship Management (CRM) and marketing broadcast platform powered by the official **Meta WhatsApp Cloud API**. It allows businesses to manage real-time customer conversations, run template campaigns, and handle media messaging from a centralized web dashboard.

---

## Core Features

- **Real-Time Two-Way Chat:** Instant text, media, and voice messaging powered by WebSockets.
- **Message Status Tracking:** Live delivery receipts (`Sent`, `Delivered`, `Read`) and error alerts.
- **Broadcast Campaigns:** Bulk template messaging with tag filters and contact segmentation.
- **Template Management:** Create, preview, and submit Meta-approved message templates with variables and action buttons.
- **Voice Notes & Media:** In-browser audio recording with native WhatsApp voice note conversion, plus image, video, and PDF sharing.
- **Multi-Tenant Client Portals:** Independent CRM accounts for different clients—each managing their own dedicated WhatsApp business number, contacts, and chat history with 100% data isolation.
- **Super Admin Control Center:** Centralized management dashboard for platform administrators to monitor client accounts, daily message limits, and system analytics.
- **Smart Contact Management:** Infinite scroll contact list, optimistic chat pinning, and status filters.

---

## Technologies Used

- **Frontend:** React 18, Vite, Tailwind CSS, Lucide React, Axios, Socket.io-client
- **Backend:** Node.js, Express.js, Socket.io, BullMQ, Redis, Multer, ffmpeg
- **Database & Storage:** MongoDB Atlas, Cloudinary
- **External Integration:** Meta WhatsApp Cloud API (Graph API)

---

## Installation & Setup

1. **Clone Repository:**
```bash
git clone https://github.com/usmancoding-ai/Whatsapp-CRM.git
cd Whatsapp-CRM
```

2. **Backend Setup:**
```bash
cd backend
npm install
npm run dev
```

3. **Frontend Setup:**
```bash
cd ../frontend
npm install
npm run dev
```

---

## License

This project is licensed under the MIT License.
