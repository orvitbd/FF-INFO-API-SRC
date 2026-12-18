
<div align="center">

# 🎮 OrViT Free Fire Info API

[![Free Fire OB56](https://img.shields.io/badge/Free_Fire-OB56_API-FF6600?style=for-the-badge&logo=garena&logoColor=white)](https://github.com/orvitbd/FF-INFO-API-SRC)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Vercel](https://img.shields.io/badge/Vercel-Serverless-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com)
[![License](https://img.shields.io/badge/License-MIT-4CAF50?style=for-the-badge)](LICENSE)
[![100% Free](https://img.shields.io/badge/API-100%25_FREE-00C853?style=for-the-badge)](https://github.com/orvitbd/FF-INFO-API-SRC)

**Powering Free Fire Player Information — 100% Free, Powered by OrViT.**

A high-performance, Vercel serverless-ready RESTful API to retrieve Free Fire OB56 player information, identity, rank scores, guild details, equipment, and battle statistics.

**সম্পূর্ণ ফ্রিতে Free Fire Player Information সংগ্রহ করার জন্য তৈরি একটি REST API।**

[Features](#-key-features) • [Endpoints](#-api-endpoints) • [Examples](#-integration-examples) • [Response](#-response-schema) • [Deployment](#-vercel-deployment) • [Developer](#-developer)

</div>

---

## 📌 Keywords & Metadata

`orvit` `orvit-api` `free-fire-api` `ff-player-info` `freefire-uid-lookup` `garena-freefire-ob56` `ff-stats-api` `free-fire-guild-lookup` `vercel-python-api` `flask-freefire`

---

## ✨ Key Features | প্রধান বৈশিষ্ট্য

- ⚡ **OB56 Protocol Support:** Connects to Free Fire OB56 backend using binary Protobuf framing.
- 🆔 **Player Identity:** UID, In-Game Name, Server Region, Level, EXP, Likes, Bio, Account Age and Last Online.
- 🏆 **Rank Information:** Battle Royale (BR) and Clash Squad (CS) points and maximum rank.
- 🏠 **Guild Information:** Guild ID, Name, Level, Members, Leader Name and Leader Level.
- 🎽 **Equipment Details:** Avatar, Banner, Character, Outfit, Weapon Skin and Equipped Item IDs.
- 📊 **Battle Statistics:** Solo, Duo and Squad matches, wins, kills, headshots, damage, survival time, K/D and win rate.
- 🚀 **Serverless Hosting:** Vercel deployment support.
- 🆓 **100% Free:** No paid plans or premium subscriptions.

---

## 📁 Repository Structure

```text
FF-INFO-API-SRC/
├── app.py
├── iad_proto.py
├── requirements.txt
├── vercel.json
├── README.md
└── LICENSE
```

---

## 🚀 Local Installation & Setup

### Requirements

- Python 3.9+
- pip package manager
- Internet connection

### Installation

```bash
git clone https://github.com/orvitbd/FF-INFO-API-SRC.git

cd FF-INFO-API-SRC

pip install -r requirements.txt

python3 app.py
```

The API server will run locally at:

```text
http://localhost:5003
```

---

## ⚡ API Endpoints

### 1. Health Check

```http
GET /
```

**Sample Response**

```json
{
  "service": "OrViT Free Fire OB56 Player Info API",
  "developer": "OrViT",
  "status": "online",
  "endpoint": "/info?uid={ff_uid}"
}
```

### 2. Player Information

```http
GET /info?uid={ff_uid}
```

**Example**

```http
GET /info?uid=1704140050
```

### POST Request

```http
POST /info
Content-Type: application/json
```

```json
{
  "uid": "1704140050"
}
```

---

## 💻 Integration Examples

### cURL

```bash
curl -X GET "https://YOUR-VERCEL-DOMAIN.vercel.app/info?uid=1704140050"
```

### Python

```python
import requests

url = "https://YOUR-VERCEL-DOMAIN.vercel.app/info?uid=1704140050"

response = requests.get(url)
data = response.json()

print(f"Player Name: {data['identity']['name']}")
print(f"Level: {data['profile']['level']}")
print(f"Likes: {data['profile']['likes_formatted']}")
```

### JavaScript / Node.js

```javascript
const axios = require('axios');

async function getPlayerInfo(uid) {
    const res = await axios.get(
        `https://YOUR-VERCEL-DOMAIN.vercel.app/info?uid=${uid}`
    );

    console.log(res.data);
}

getPlayerInfo('1704140050');
```

### PHP

```php
<?php

$uid = "1704140050";

$url = "https://YOUR-VERCEL-DOMAIN.vercel.app/info?uid=" . urlencode($uid);

$json = file_get_contents($url);

$data = json_decode($json, true);

echo "Player: " . $data['identity']['name'];

?>
```

---

## 📋 Response Schema

| Object | Field | Type | Description |
|---|---|---|---|
| identity | uid | String | Player UID |
| identity | name | String | In-Game Name |
| identity | region | String | Server Region |
| profile | level | Integer | Account Level |
| profile | likes | Integer | Total Likes |
| profile | account_age | String | Account Age |
| rank_info | br_points | Integer | BR Points |
| rank_info | cs_points | Integer | CS Points |
| guild | guild_name | String | Guild Name |
| guild | guild_level | Integer | Guild Level |
| battle_statistics | solo | Object | Solo Statistics |
| battle_statistics | duo | Object | Duo Statistics |
| battle_statistics | squad | Object | Squad Statistics |

---

## 📋 Full Sample JSON Response

```json
{
  "status": "success",
  "developer": "OrViT",
  "identity": {
    "uid": "1704140050",
    "name": "^_^Masud^_^",
    "region": "BD"
  },
  "profile": {
    "level": 58,
    "prime_level": 1,
    "likes": 2545,
    "likes_formatted": "2,545",
    "exp": 732079,
    "exp_formatted": "732,079",
    "bio": "Telegram: @xviberz",
    "created_at": "2019-12-30 11:53 UTC",
    "account_age": "6 years and 11 months",
    "last_login": "45 minutes ago",
    "last_update": "2026-12-18 03:00 UTC"
  },
  "rank_info": {
    "br_points": 3136,
    "br_points_formatted": "3,136",
    "br_max_rank": 306,
    "cs_points": 314,
    "cs_points_formatted": "314",
    "cs_max_rank": 306
  },
  "account": {
    "title_id": 904090026,
    "release": "OB56",
    "season": 54,
    "credit_score": 100,
    "credit_state": "REWARD_STATE_UNCLAIMED",
    "language": "En",
    "gender": "Male"
  },
  "pet": {
    "pet_name": "Falco",
    "pet_level": 4,
    "pet_exp": 540,
    "pet_skin_id": 1310000095
  },
  "guild": {
    "guild_id": "3108525374",
    "guild_name": "ᴅᴀʀᴋɴᴇssㅤメ⟁",
    "guild_level": 1,
    "members_formatted": "20/20",
    "leader": "^_^Masud^_^",
    "leader_level": 58
  },
  "equipment": {
    "avatar_id": 901051015,
    "banner_id": 902051034,
    "equipped_character_id": 102000019,
    "equipped_outfit_id": 1001,
    "equipped_weapon_skin_id": 910031004,
    "skills": [
      102000019,
      5806,
      5306,
      4906,
      2706
    ],
    "all_equipped_item_ids": [
      4,
      1001000103,
      1001,
      904090026,
      306,
      314,
      910031004
    ]
  },
  "pass_and_badges": {
    "booyah_pass_badges": 14
  },
  "battle_statistics": {
    "solo": {
      "matches_played": 545,
      "wins": 24,
      "kills": 1282,
      "headshots": 126,
      "damage_dealt": 1427082,
      "survival_time_seconds": 198337,
      "knockdowns": 521,
      "kd_ratio": 2.46,
      "win_rate_percentage": 4.4
    },
    "duo": {
      "matches_played": 787,
      "wins": 44,
      "kills": 1394,
      "headshots": 186,
      "damage_dealt": 1890139,
      "survival_time_seconds": 299141,
      "knockdowns": 743,
      "kd_ratio": 1.88,
      "win_rate_percentage": 5.59
    },
    "squad": {
      "matches_played": 1066,
      "wins": 71,
      "kills": 942,
      "headshots": 208,
      "damage_dealt": 3687343,
      "survival_time_seconds": 603600,
      "knockdowns": 995,
      "kd_ratio": 0.95,
      "win_rate_percentage": 6.66
    }
  }
}
```

---

## 🌐 Vercel Deployment

This project is configured for Vercel serverless deployment.

### Step 1: Upload to GitHub

Push your project files to:

https://github.com/orvitbd/FF-INFO-API-SRC

### Step 2: Deploy with Vercel

1. Open https://vercel.com
2. Import your GitHub repository.
3. Configure the project if required.
4. Deploy.

### Step 3: Test Your API

```text
https://YOUR-VERCEL-DOMAIN.vercel.app/
```

Player information:

```text
https://YOUR-VERCEL-DOMAIN.vercel.app/info?uid=1704140050
```

---

## 🎥 YouTube Tutorial

YouTube tutorial coming soon.

---

## 👨‍💻 Developer

<div align="center">

# OrViT

**Powering Free Fire Player Information — 100% Free.**

[![GitHub](https://img.shields.io/badge/GitHub-orvitbd-181717?style=for-the-badge&logo=github)](https://github.com/orvitbd)
[![Telegram](https://img.shields.io/badge/Telegram-Join_Channel-26A5E4?style=for-the-badge&logo=telegram)](https://t.me/O0o0o0_0O0o0)

**GitHub:** [@orvitbd](https://github.com/orvitbd)

**Telegram:** [OrViT Channel](https://t.me/O0o0o0_0O0o0)

</div>

---

## ⚖️ Disclaimer

This project is intended for educational and research purposes only.

Free Fire and Garena are trademarks of their respective owners. This project is not affiliated with, endorsed by, or officially connected to Garena.

Use this API responsibly and respect the applicable platform terms and policies.

---

## 📜 License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

---

<div align="center">

**🔥 ORVIT — 100% FREE API 🔥**

*Made with ❤️ by OrViT*

</div>
