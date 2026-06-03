# Script Frontend Documentation

A reference for all communication between the **backend → frontend** (events) and **frontend → backend** (callbacks) in the NUI layer.

---

## Table of Contents

- [Events (Backend → Frontend)](#events-backend--frontend)
  - [openTablet](#1-opentablet)
  - [startGsr](#2-startgsr)
  - [startBloodMinigame](#3-startbloodminigame)
  - [startCollectionMinigame](#4-startcollectionminigame)
  - [startTireGrabMinigame](#5-starttiregrabminigame)
  - [notification](#6-notification)
  - [progress](#7-progress)
- [Callbacks (Frontend → Backend)](#callbacks-frontend--backend)
  - [fetchGsrResults](#1-fetchgsrresults)
  - [report-submit](#2-report-submit)
  - [fetchPlayerName](#3-fetchplayername)
  - [evidenceList](#4-evidencelist)
  - [reportsList](#5-reportslist)
  - [nearbyPlayers](#6-nearbyplayers)
  - [evidence_collected](#7-evidence_collected)
  - [setCursor](#8-setcursor)
- [Asset Path Rules](#asset-path-rules)
- [Misc Notes](#misc-notes)

---

## Events (Backend → Frontend)

> Every event payload **must** include an `action` key. All other fields are optional unless stated otherwise.

---

### 1. `openTablet`

Opens the tablet UI.

```json
{
  "action": "openTablet"
}
```

---

### 2. `startGsr`

Opens the GSR (Gunshot Residue) screen for a specific player.

```json
{
  "action": "startGsr",
  "player_id": 12
}
```

| Field | Type | Description |
|---|---|---|
| `player_id` | `number` | ID of the player to run GSR on |

---

### 3. `startBloodMinigame`

Opens the blood evidence collection minigame screen.

```json
{
  "action": "startBloodMinigame",
  "evidence_id": 1002
}
```

| Field | Type | Description |
|---|---|---|
| `evidence_id` | `number` | ID of the blood evidence |

---

### 4. `startCollectionMinigame`

Opens the bullet evidence collection screen and displays a specific evidence image.

```json
{
  "action": "startCollectionMinigame",
  "evidence_id": 1001,
  "evidence_image_path": "bullet_grab/bullet&casing/bullet/pistol.png"
}
```

| Field | Type | Description |
|---|---|---|
| `evidence_id` | `number` | ID of the evidence being collected |
| `evidence_image_path` | `string` | Path to the image shown on screen (relative to `dist/`) |

---

### 5. `startTireGrabMinigame`

Opens the tire evidence collection screen.

```json
{
  "action": "startTireGrabMinigame",
  "evidence_id": 1003
}
```

| Field | Type | Description |
|---|---|---|
| `evidence_id` | `number` | ID of the tire impression evidence |

---

### 6. `notification`

Triggers a notification toast in the frontend.

```json
{
  "action": "notification",
  "variant": "success",
  "title": "Evidence Collected",
  "description": "Blood sample has been bagged and tagged.",
  "time": 4000
}
```

| Field | Type | Description |
|---|---|---|
| `variant` | `"info" \| "success" \| "warning" \| "error"` | Visual style of the notification |
| `title` | `string` | Short heading |
| `description` | `string` | Body text |
| `time` | `number` (ms) | *(Optional)* Duration before auto-dismiss |

---

### 7. `progress`

Triggers a progress bar overlay in the frontend.

```json
{
  "action": "progress",
  "time": 5000,
  "label": "Analyzing Sample..."
}
```

| Field | Type | Description |
|---|---|---|
| `time` | `number` (ms) | Duration of the progress bar |
| `label` | `string` | Text shown on the progress bar |

---

## Callbacks (Frontend → Backend)

> Callbacks are triggered by the frontend and may optionally return data via a server callback.

---

### 1. `fetchGsrResults`

Fetches GSR scan results for a specific player.

**Sends:**
```json
{
  "id": 12
}
```

**Expects back:**
```json
{
  "name": "John Doe",
  "gender": "Male",
  "age": 34,
  "csn": 100042,
  "gsr": true
}
```

| Return Field | Type | Description |
|---|---|---|
| `name` | `string` | Player's full name |
| `gender` | `string` | Player's gender |
| `age` | `number` | Player's age |
| `csn` | `number` | Citizen serial number |
| `gsr` | `boolean` | Whether GSR was detected |

---

### 2. `report-submit`

Submits a completed evidence report. No return value expected.

**Sends:**
```json
{
  "title": "Blood sample near warehouse",
  "mesh": "3d_mesh/blood_bag.glb",
  "evidence_id": 1002,
  "evidence_type": "blood",
  "creation_time": 1718201500,
  "officer": "Sgt. K. Sharma",
  "suspect": "John Doe",
  "scan_results": {
    "blood_person_name": "John Doe",
    "blood_type": "AB+"
  },
  "summary": "Blood sample found near the east entrance of the warehouse."
}
```

| Field | Type | Description |
|---|---|---|
| `title` | `string` | Report title |
| `mesh` | `string` | Path to the 3D mesh asset |
| `evidence_id` | `number` | Evidence ID |
| `evidence_type` | `string` | e.g. `"drug"`, `"blood"`, `"bullet_casing"` |
| `creation_time` | `number` | Unix timestamp |
| `officer` | `string` | Officer who filed the report |
| `suspect` | `string \| null` | Suspect name, or `null` if unknown |
| `scan_results` | `object` | Key-value scan data (varies by evidence type) |
| `summary` | `string` | Narrative summary of findings |

**Returns:** nothing

---

### 3. `fetchPlayerName`

Fetches the name of the local player.

**Sends:** nothing

**Expects back:** a plain `string` (the player's name)

---

### 4. `evidenceList`

Fetches all collected evidence items.

**Sends:** nothing

**Expects back:** an array of evidence objects. Each object has a `type` that determines the shape of `scan_results`.

<details>
<summary>View full example response</summary>

```json
[
  {
    "type": "drug",
    "mesh": "3d_mesh/mock.glb",
    "creation_time": 1718200000,
    "evidence_id": 1231,
    "scan_results": {
      "drug_type": "weed"
    }
  },
  {
    "type": "bullet_casing",
    "mesh": "3d_mesh/pistol_bullet.glb",
    "creation_time": 1718200000,
    "evidence_id": 1001,
    "scan_results": {
      "weapon_ammo_type": "9mm",
      "weapon_gun_type": "Pistol",
      "weapon_gun_serial_number": "SN-4821-X"
    }
  },
  {
    "type": "blood",
    "mesh": "3d_mesh/blood_bag.glb",
    "creation_time": 1718201500,
    "evidence_id": 1002,
    "scan_results": {
      "blood_person_name": "John Doe",
      "blood_birth_date": "1990-03-14",
      "blood_gender": "Male",
      "blood_finger_print": "FP-0029-A",
      "blood_person_country": "United States",
      "blood_type": "AB+"
    }
  },
  {
    "type": "tire_impression",
    "mesh": "3d_mesh/mock.glb",
    "creation_time": 1718203000,
    "evidence_id": 1003,
    "scan_results": {
      "tire_vehicle_model": "Vapid Dominator"
    }
  }
]
```
</details>

**`scan_results` shape by type:**

| `type` | Keys in `scan_results` |
|---|---|
| `drug` | `drug_type` |
| `bullet_casing` | `weapon_ammo_type`, `weapon_gun_type`, `weapon_gun_serial_number` |
| `blood` | `blood_person_name`, `blood_birth_date`, `blood_gender`, `blood_finger_print`, `blood_person_country`, `blood_type` |
| `tire_impression` | `tire_vehicle_model` |

---

### 5. `reportsList`

Fetches all submitted reports.

**Sends:** nothing

**Expects back:** an array of report objects. Same shape as what `report-submit` sends.

<details>
<summary>View full example response</summary>

```json
[
  {
    "title": "Blood sample near warehouse",
    "evidence_id": 1231,
    "evidence_type": "blood",
    "mesh": "3d_mesh/mock.glb",
    "creation_time": 1748000000,
    "officer": "Sgt. K. Sharma",
    "suspect": "John Doe",
    "scan_results": {
      "blood_person_name": "John Doe",
      "blood_birth_date": "12/04/1988",
      "blood_gender": "Male",
      "blood_type": "O+",
      "blood_person_country": "USA",
      "blood_finger_print": "FP-00291"
    },
    "summary": "Blood sample found near the east entrance of the warehouse. Likely left during the altercation."
  },
  {
    "title": "Shell casing at parking lot",
    "evidence_id": 212123,
    "evidence_type": "bullet_casing",
    "mesh": "3d_mesh/mock.glb",
    "creation_time": 1748001000,
    "officer": "Sgt. K. Sharma",
    "suspect": null,
    "scan_results": {
      "weapon_gun_type": "Pistol",
      "weapon_gun_serial_number": "SN-48291",
      "weapon_ammo_type": "9mm"
    },
    "summary": "Single casing recovered near vehicle 3. Consistent with a Glock-pattern pistol."
  },
  {
    "title": "Tire tracks behind the depot",
    "evidence_id": 412423,
    "evidence_type": "tire_impression",
    "mesh": "3d_mesh/mock.glb",
    "creation_time": 1748002000,
    "officer": "Cpl. R. Mehta",
    "suspect": "Jane Smith",
    "scan_results": {
      "tire_vehicle_model": "Sultan RS"
    },
    "summary": "Deep tire impressions found on soft ground behind the depot. Matches suspect vehicle."
  },
  {
    "title": "Impact mark on wall",
    "evidence_id": 122434,
    "evidence_type": "bullet_impact",
    "mesh": "3d_mesh/mock.glb",
    "creation_time": 1748003000,
    "officer": "Cpl. R. Mehta",
    "suspect": null,
    "scan_results": {
      "weapon_gun_type": "Rifle",
      "weapon_gun_serial_number": null,
      "weapon_ammo_type": ".308"
    },
    "summary": "Impact found at approximately 1.8m height on the north wall. Angle suggests elevated firing position."
  }
]
```
</details>

---

### 6. `nearbyPlayers`

Fetches a list of players near the local player.

**Sends:** nothing

**Expects back:**
```json
[
  { "id": 2, "distance": 15 },
  { "id": 36, "distance": 5 },
  { "id": 42, "distance": 30 }
]
```

| Field | Type | Description |
|---|---|---|
| `id` | `number` | Player's server ID |
| `distance` | `number` | Distance in units from the local player |

---

### 7. `evidence_collected`

Notifies the backend that an evidence collection minigame was completed.

**Sends:**
```json
{
  "id": 1001
}
```

| Field | Type | Description |
|---|---|---|
| `id` | `number` | ID of the collected evidence |

**Returns:** nothing

---

### 8. `setCursor`

Toggles NUI focus (mouse cursor visibility and input capture).

**Sends:**
```json
{
  "enabled": true
}
```

| Field | Type | Description |
|---|---|---|
| `enabled` | `boolean` | `true` to enable cursor/focus, `false` to disable |

**Returns:** nothing

---

## Asset Path Rules

All asset paths are relative to the `dist/` folder. **Do not** include a leading slash or a full URL.

| ✅ Correct | ❌ Incorrect |
|---|---|
| `"tire.webp"` | `"/tire.webp"` |
| `"3d_mesh/blood_bag.glb"` | `"https://scriptname/web/dist/3d_mesh/blood_bag.glb"` |
| `"bullet_grab/bullet&casing/bullet/pistol.png"` | `"/bullet_grab/bullet&casing/bullet/pistol.png"` |

---

## Misc Notes

- **Do not set NUI focus from the backend.** Focus is toggled entirely by the frontend via the [`setCursor`](#8-setcursor) callback.