# 🎯 WackyFlip-Challenges

**System for Daily & Weekly Missions + Limited-Time Objectives**

`WackyFlip-Challenges` powers the **mission system** across the [Wacky Flip](https://wackyflip.com) platform, giving players fresh reasons to return every day. From quick tasks to special limited-time challenges, it keeps gameplay exciting and rewards consistent engagement.

---

## ✨ Features

| Feature                       | Description                                                                            |
| ----------------------------- | -------------------------------------------------------------------------------------- |
| 📅 **Daily Missions**         | Rotating simple tasks (e.g., complete 5 flips, win 3 games) for quick rewards          |
| 📆 **Weekly Missions**        | Larger, progressive challenges for bigger prizes (skins, gems, coins)                  |
| ⏳ **Limited-Time Objectives** | Event-based or seasonal missions tied to tournaments or promotions                     |
| 🔄 **Dynamic Refresh**        | Automatic reset of missions at fixed intervals                                         |
| 🏆 **Tiered Rewards**         | Scale rewards based on mission difficulty or streak completion                         |
| 🌍 **Cross-Platform Sync**    | Missions and progress persist across web and mobile                                    |
| 🧩 **Integration Ready**      | Connects with `WackyFlip-Rewards`, `WackyFlip-Tournaments`, and `WackyFlip-Storefront` |

---

## 🛠 Tech Stack

* **Backend:** Node.js + Express / NestJS
* **Database:** PostgreSQL (mission templates, player progress, timers)
* **Frontend Modules:** React hooks/components for mission UI
* **Integrations:**

  * `WackyFlip-Rewards` → reward distribution
  * `WackyFlip-Storefront` → promo offers linked to challenges
  * `WackyFlip-Tournaments` → event-specific missions

---

## 📁 Repository Structure

```
WackyFlip-Challenges/
├── backend/
│   ├── models/
│   │   └── Mission.ts
│   ├── routes/
│   │   ├── getMissions.ts
│   │   ├── updateProgress.ts
│   │   └── claimReward.ts
│   └── services/
│       └── scheduler.ts
├── frontend/
│   ├── components/
│   │   ├── MissionCard.tsx
│   │   └── ChallengeBoard.tsx
│   └── hooks/
├── utils/
└── README.md
```

---

## 🚀 Getting Started

1. Clone the repo:

```bash
git clone https://github.com/wackyflipgame/WackyFlip-Challenges.git
cd WackyFlip-Challenges
npm install
```

2. Setup environment variables in `.env`:

```
DATABASE_URL=your-database-uri
REWARDS_API_KEY=your-rewards-service-key
```

3. Run development:

```bash
npm run dev
```

---

## 🔄 Example Usage

```ts
// Fetch current missions for a player
GET /api/missions?playerId=12345

// Example response
{
  "daily": [
    { "id": "flip-5", "desc": "Complete 5 flips", "progress": 3, "goal": 5, "reward": "50_coins" }
  ],
  "weekly": [
    { "id": "win-10", "desc": "Win 10 matches", "progress": 7, "goal": 10, "reward": "gem_pack" }
  ]
}
```

---

## 📬 Contribution Guidelines

* Follow **clean architecture** principles for backend services
* Ensure **rewards are validated** via `WackyFlip-Rewards` before granting
* Test **time-based resets** for daily/weekly cycles
* Write **unit tests** for mission progress tracking and reward claiming

---

## 🔗 Related Repositories

* [`WackyFlip-Rewards`](https://github.com/wackyflipgame/WackyFlip-Rewards) – Manages achievements & unlockables
* [`WackyFlip-Storefront`](https://github.com/wackyflipgame/WackyFlip-Storefront) – Connects promotions with challenge rewards
* [`WackyFlip-Tournaments`](https://github.com/wackyflipgame/WackyFlip-Tournaments) – Event missions and limited objectives

---

## 📜 License

MIT © 2025 Wacky Flip Studios
