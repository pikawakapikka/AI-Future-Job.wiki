# 『AI Future Job』API設計書（v1）

---

## 1. ユーザー関連

### POST /api/v1/users/signup
- ユーザー新規登録

```json
Request:
{
  "email": "user@example.com",
  "password": "securepass123",
  "name": "田中 太郎"
}

Response:
{
  "userId": "abc123",
  "token": "jwt-token"
}
```

---

### POST /api/v1/users/login
- ログイン

```json
Request:
{
  "email": "user@example.com",
  "password": "securepass123"
}

Response:
{
  "token": "jwt-token",
  "userId": "abc123"
}
```

---

## 2. AIリスク診断

### POST /api/v1/diagnosis/risk
- 職種のAI代替リスク診断

```json
Request:
{
  "jobTitle": "営業事務",
  "description": "営業担当のアシスタントとして見積・請求・電話対応などを行う"
}

Response:
{
  "riskLevel": "高",
  "riskScore": 0.82,
  "explanation": "この職種はデータ処理と定型作業が中心であり、AIによる代替可能性が高いと見られます。"
}
```

---

## 3. AI適性チェック

### POST /api/v1/diagnosis/aptitude
- 適性テスト（簡易）

```json
Request:
{
  "answers": [3, 5, 2, 4, 1, 5, 2, 3, 4, 5]
}

Response:
{
  "score": {
    "logic": 4.1,
    "creativity": 2.7,
    "collaboration": 4.8
  },
  "suggestedJobs": ["プロンプトエンジニア", "AI導入支援コンサル"]
}
```

---

## 4. 学習ルートマップ

### GET /api/v1/learning/map?goal=プロンプトエンジニア
- 学習ルートの取得

```json
Response:
{
  "goal": "プロンプトエンジニア",
  "steps": [
    {
      "title": "基礎ITリテラシー",
      "courses": [
        { "provider": "Udemy", "title": "ITパスポート対策講座", "url": "https://..." }
      ]
    },
    {
      "title": "Python入門",
      "courses": [
        { "provider": "N予備校", "title": "Python基礎編", "url": "https://..." }
      ]
    }
  ]
}
```

---

## 5. 求人情報

### GET /api/v1/jobs?type=ai
- AI活用職の求人一覧取得

```json
Response:
[
  {
    "jobId": "j101",
    "title": "AI活用営業",
    "company": "TechCorp",
    "toolsUsed": ["ChatGPT", "Salesforce"],
    "location": "東京",
    "tags": ["営業", "生成AI", "SaaS"]
  },
  ...
]
```

---

### GET /api/v1/jobs/human-centered
- 非AI代替職の求人取得

```json
Response:
[
  {
    "jobId": "j202",
    "title": "保育士",
    "company": "未来キッズ園",
    "location": "神奈川",
    "tags": ["ケア", "共感", "保育"]
  },
  ...
]
```

---

## 6. 企業向け：求人掲載

### POST /api/v1/employer/jobs
- 新規求人の投稿（企業ログイン必須）

```json
Request:
{
  "title": "プロンプトエンジニア",
  "description": "LLMを活用した社内業務改善を推進するポジションです。",
  "location": "東京",
  "skills": ["ChatGPT", "プロンプト設計"],
  "type": "ai"
}

Response:
{
  "jobId": "j303",
  "status": "created"
}
```

---

## 7. 企業向け：求職者診断情報の取得

### GET /api/v1/employer/applicants/{applicantId}/diagnosis
- AI診断・学習履歴（許可ユーザーのみ）

```json
Response:
{
  "aptitudeScore": {
    "logic": 4.5,
    "creativity": 3.8
  },
  "learningProgress": [
    { "title": "Python基礎", "status": "完了" },
    { "title": "LLM活用法", "status": "未受講" }
  ]
}
```

---

## 共通事項

- 認証方式: Bearer Token（JWT）
- エラーレスポンス例:
```json
{
  "error": "Unauthorized",
  "message": "認証トークンが無効です"
}
```

---
