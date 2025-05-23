### 🧑‍💼 users（ユーザー）

| カラム名         | データ型        | 制約                            |
|------------------|------------------|---------------------------------|
| id               | SERIAL           | PRIMARY KEY                     |
| name             | VARCHAR(100)     | NOT NULL                        |
| email            | VARCHAR(255)     | NOT NULL, UNIQUE                |
| password_hash    | TEXT             | NOT NULL                        |
| current_job      | VARCHAR(255)     |                                 |
| share_diagnosis  | BOOLEAN          | DEFAULT FALSE                   |
| created_at       | TIMESTAMP        | DEFAULT CURRENT_TIMESTAMP       |

---

### 🧠 ai_risk_diagnoses（AIリスク診断）

| カラム名         | データ型        | 制約                                      |
|------------------|------------------|-------------------------------------------|
| id               | SERIAL           | PRIMARY KEY                               |
| user_id          | INTEGER          | NOT NULL, FOREIGN KEY → users(id)         |
| job_title        | VARCHAR(255)     | NOT NULL                                  |
| risk_score       | INTEGER          | NOT NULL（0〜100の範囲）                   |
| diagnosis_data   | JSONB            |                                           |
| diagnosed_at     | TIMESTAMP        | DEFAULT CURRENT_TIMESTAMP                 |

---

### 🧪 ai_aptitude_checks（AI適性診断）

| カラム名             | データ型        | 制約                                      |
|----------------------|------------------|-------------------------------------------|
| id                   | SERIAL           | PRIMARY KEY                               |
| user_id              | INTEGER          | NOT NULL, FOREIGN KEY → users(id)         |
| result_summary       | TEXT             |                                           |
| logical_score        | INTEGER          | NOT NULL                                  |
| creativity_score     | INTEGER          | NOT NULL                                  |
| communication_score  | INTEGER          | NOT NULL                                  |
| tested_at            | TIMESTAMP        | DEFAULT CURRENT_TIMESTAMP                 |

---

### 📘 learning_paths（学習ルートマップ）

| カラム名       | データ型        | 制約                                  |
|----------------|------------------|---------------------------------------|
| id             | SERIAL           | PRIMARY KEY                           |
| user_id        | INTEGER          | NOT NULL, FOREIGN KEY → users(id)     |
| career_goal    | VARCHAR(100)     | NOT NULL                              |
| created_at     | TIMESTAMP        | DEFAULT CURRENT_TIMESTAMP             |

---

### 📗 learning_steps（学習ステップ）

| カラム名       | データ型        | 制約                                         |
|----------------|------------------|----------------------------------------------|
| id             | SERIAL           | PRIMARY KEY                                  |
| path_id        | INTEGER          | NOT NULL, FOREIGN KEY → learning_paths(id)   |
| step_number    | INTEGER          | NOT NULL                                     |
| title          | VARCHAR(255)     | NOT NULL                                     |
| description    | TEXT             |                                              |
| course_url     | TEXT             |                                              |
| status         | VARCHAR(50)      | DEFAULT 'not_started'                        |

---

### 💼 job_posts（求人情報）

| カラム名       | データ型        | 制約                                               |
|----------------|------------------|----------------------------------------------------|
| id             | SERIAL           | PRIMARY KEY                                        |
| company_id     | INTEGER          | NOT NULL, FOREIGN KEY → companies(id)             |
| title          | VARCHAR(255)     | NOT NULL                                           |
| description    | TEXT             |                                                    |
| job_type       | VARCHAR(50)      | CHECK (job_type IN ('ai', 'non_ai'))              |
| ai_tools       | TEXT[]           | 例：["ChatGPT", "Copilot"]                         |
| location       | VARCHAR(100)     |                                                    |
| created_at     | TIMESTAMP        | DEFAULT CURRENT_TIMESTAMP                          |

---

### 🏢 companies（企業）

| カラム名       | データ型        | 制約                            |
|----------------|------------------|---------------------------------|
| id             | SERIAL           | PRIMARY KEY                     |
| name           | VARCHAR(255)     | NOT NULL                        |
| email          | VARCHAR(255)     | NOT NULL, UNIQUE                |
| password_hash  | TEXT             | NOT NULL                        |
| created_at     | TIMESTAMP        | DEFAULT CURRENT_TIMESTAMP       |

---

### 🏷️ job_skill_tags（求人スキルタグ）

| カラム名       | データ型        | 制約                                    |
|----------------|------------------|-----------------------------------------|
| id             | SERIAL           | PRIMARY KEY                             |
| job_id         | INTEGER          | NOT NULL, FOREIGN KEY → job_posts(id)   |
| skill_name     | VARCHAR(100)     | NOT NULL                                |

---

### 📄 applications（応募）

| カラム名           | データ型        | 制約                                    |
|--------------------|------------------|-----------------------------------------|
| id                 | SERIAL           | PRIMARY KEY                             |
| user_id            | INTEGER          | NOT NULL, FOREIGN KEY → users(id)       |
| job_id             | INTEGER          | NOT NULL, FOREIGN KEY → job_posts(id)   |
| shared_diagnosis   | BOOLEAN          | DEFAULT FALSE                           |
| applied_at         | TIMESTAMP        | DEFAULT CURRENT_TIMESTAMP               |
