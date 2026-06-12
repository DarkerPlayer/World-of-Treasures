# 珍宝江湖 — Android 本地应用完整 PRD（大模型实现文档）

> **文档说明**：本文档面向大模型（LLM，Large Language Model，大型语言模型），描述「珍宝江湖」Android 本地应用的完整实现需求。
> 技术架构完整继承 **BlueFir Companion** 的成熟架构模式（请将 ARCHITECTURE.md 一同提供）。
> 实现时请严格按照第 12 节的分步计划，**每个阶段单独完成，不要一次性生成整个项目**。

---

## 1. 产品概览

### 1.1 产品定位

**珍宝江湖** 是一款「将现实人生 RPG（Role-Playing Game，角色扮演游戏）化」的本地 Android 应用。

核心机制：
- 用户通过发布和完成「悬赏任务」获取「珍宝金币」
- 再通过发布「快活记录」消费金币，记录现实中的快乐时刻
- 形成完整闭环：**发布目标 → 完成目标 → 获得奖励 → 消费奖励 → 记录快乐 → 沉淀轨迹**

产品本质：**游戏化（Gamification）、仪式化、资产化的个人成长与奖励循环系统**，融合了 TODO（待办事项）、RPG、悬赏系统、个人成长记录、延迟满足、自我奖励机制、时间价值衰减等设计理念。

### 1.2 产品标识

| 项目 | 值 |
|---|---|
| 产品名称 | 珍宝江湖 |
| 英文名 | ZhenbaoJianghu |
| 包名（App Identifier） | `com.hitpointcloud.zhenbao` |
| 目标平台 | Android（APK，Android Package） |
| APK 文件名 | `ZhenbaoJianghu-arm64-debug.apk` |

### 1.3 核心虚拟资产：珍宝金币

- 非金融化精神奖励积分，代表个人行动力的量化沉淀
- **绝对约束：不能提现、不涉及人民币、不可交易、不可赌博**
- 来源：完成悬赏任务（发布人确认完成后自动发放）
- 消耗：发布快活记录（消费一定数量金币记录快乐）

### 1.4 技术栈

与 BlueFir Companion 完全一致：

| 层 | 技术 | 版本 |
|---|---|---|
| 移动端壳 | Tauri v2 (Rust) | 2.x |
| 数据库插件 | tauri-plugin-sql (SQLite) | 2.x |
| UI 框架（用户界面框架） | React | 19.x |
| 状态管理 | Zustand | 5.x |
| 构建工具 | Vite + @vitejs/plugin-react | 8.x |
| 语言 | TypeScript（前端）、Rust（后端） | TS 6.x, Rust 2021 edition |

### 1.5 与 BlueFir Companion 架构的关键差异

本项目**完整继承** BlueFir 的四层架构、Repository 模式、Zustand Store、无路由页面切换等核心模式，但有以下三处差异：

| 差异点 | BlueFir Companion | 珍宝江湖 |
|---|---|---|
| Android 数据库 | Android WebView 使用 LocalStorage | **全平台统一使用 SQLite**（数据关系复杂，不降级） |
| 用户体系 | 单用户应用 | **多用户档案（Profile）**，本地切换 |
| Legacy Web 模式 | 有 Express.js 后端 | **无**，纯本地，无服务端 |

---

## 2. 世界观体系

### 2.1 四大角色

每个用户档案在不同操作时扮演不同角色，角色由行为决定，不是固定标签：

| 系统角色 | 显示称号 | 职责 | 触发条件 |
|---|---|---|---|
| Publisher（发布人） | 悬赏者 | 创建悬赏任务，确认完成 | 发布任务时 |
| Executor（执行人） | 接榜人 | 接受并完成任务 | 接取任务时 |
| Reviewer（审核人） | 老刀把子 | 审核悬赏任务的合法性 | 仅 ADMIN 用户专属 |
| HappyMaker（快活人） | 快乐孩子 | 消费金币，记录现实快乐 | 发布快活记录时 |

> **核心规则**：第一个创建的用户档案自动成为 `ADMIN`（老刀把子），拥有且**仅有** ADMIN 拥有审核权限。其余用户为普通 `USER`。

### 2.2 四大区域

| 区域 ID | 江湖名称 | 核心作用 | 可见性 |
|---|---|---|---|
| `noisyMarket` | 珍宝闹市 | 任务发布区 / 待审核暂存区 | 公开 / 私人 |
| `bountyMarket` | 悬赏集市 | 审核通过后的可接取任务区 | 公开 / 私人 |
| `happyForest` | 快活林 | 消费金币、发布快活记录，停留 24 小时后归档 | 公开 / 私人 |
| `timeRiver` | 光阴长河 | 已完成/过期任务、已归档快活的历史沉淀区 | 公开 / 私人 |

### 2.3 区域流转规则总览

```
新建任务 → [珍宝闹市] → 审核通过 → [悬赏集市] → 完成/过期 → [光阴长河]
新建快活 → [快活林] → 24 小时后 → [光阴长河]
```

---

## 3. 目录结构

```
project-root/
├── src/
│   ├── main.tsx                        # React 入口
│   ├── App.tsx                         # 主组件（page 状态 + 所有页面 + 底部导航）
│   ├── lib/
│   │   ├── types.ts                    # 全局 TypeScript 类型（替代 BlueFir 的 schedule.ts）
│   │   ├── constants.ts                # 常量（状态枚举、配置值）
│   │   └── utils.ts                    # 工具函数（UUID、时间格式、金币计算）
│   ├── repositories/
│   │   ├── database.ts                 # 数据库初始化 + 完整 schema + 连接管理
│   │   ├── userRepository.ts           # 用户档案 CRUD
│   │   ├── bountyTaskRepository.ts     # 悬赏任务 CRUD + 按状态查询
│   │   ├── taskClaimRepository.ts      # 接榜记录 CRUD
│   │   ├── happyRecordRepository.ts    # 快活记录 CRUD + 过期归档
│   │   ├── coinTransactionRepository.ts# 金币流水 CRUD
│   │   └── settingsRepository.ts       # 键值设置（继承 BlueFir 原版）
│   ├── stores/
│   │   ├── userStore.ts                # 用户状态 + 当前用户 + 多档案管理
│   │   ├── bountyTaskStore.ts          # 悬赏任务状态 + 所有任务操作
│   │   ├── taskClaimStore.ts           # 接榜记录状态
│   │   ├── happyRecordStore.ts         # 快活记录状态
│   │   ├── coinStore.ts                # 金币余额 + 流水
│   │   └── settingsStore.ts            # 应用设置（继承 BlueFir）
│   └── services/
│       ├── coinService.ts              # 金币计算 + 发放 + 扣除
│       ├── taskLifecycleService.ts     # 任务状态机（State Machine）
│       └── backupService.ts            # 备份导出 / 导入（继承 BlueFir）
├── src-tauri/
│   ├── Cargo.toml
│   ├── tauri.conf.json
│   ├── capabilities/
│   │   └── default.json
│   └── src/
│       ├── main.rs
│       └── lib.rs
├── package.json
├── vite.config.ts
├── tsconfig.json
└── index.html
```

---

## 4. 架构分层（四层，完整继承 BlueFir）

```
┌────────────────────────────────────────────────┐
│                 UI 层（React）                   │
│  App.tsx — page 状态 + 所有页面组件 + 底部导航   │
└──────────────────┬─────────────────────────────┘
                   │ 调用 store actions
┌──────────────────▼─────────────────────────────┐
│              Store 层（Zustand）                 │
│  userStore / bountyTaskStore / taskClaimStore   │
│  happyRecordStore / coinStore / settingsStore   │
│  职责：UI 状态管理 + 调用 Repository            │
└──────────────────┬─────────────────────────────┘
                   │ 调用 repository methods
┌──────────────────▼─────────────────────────────┐
│              Repository 层                       │
│  userRepo / bountyTaskRepo / taskClaimRepo      │
│  happyRecordRepo / coinTransactionRepo / settingsRepo │
│  职责：所有数据持久化操作（SQL 封装）            │
└──────────────────┬─────────────────────────────┘
                   │ SQL 查询
┌──────────────────▼─────────────────────────────┐
│           数据库层（SQLite）                      │
│  database.ts — 初始化所有表、索引、连接管理      │
└────────────────────────────────────────────────┘
```

**关键设计决策（继承 BlueFir）**：
- 每个 Repository 遵循：**接口定义 + SQLite 实现 + 工厂函数（Factory Function）** 三件套
- Store 层只做状态管理，不直接操作 SQL
- `database.ts` 集中管理所有 `CREATE TABLE` 和索引，保证 schema 版本一致
- **与 BlueFir 差异**：不需要 LocalStorage 降级实现，全平台统一 SQLite

---

## 5. 核心数据模型

所有类型定义集中在 `src/lib/types.ts`（替代 BlueFir 中 `schedule.ts` 的角色）。

### 5.1 User（用户档案）

```typescript
type UserRole = 'ADMIN' | 'USER';

interface User {
  id: string;            // UUID（Universally Unique Identifier，通用唯一标识符）
  nickname: string;      // 江湖名号（昵称）
  avatarBase64: string;  // 头像（base64 编码字符串，初始为空字符串 ''）
  bio: string;           // 江湖简介
  coinBalance: number;   // 珍宝金币余额
  role: UserRole;        // ADMIN = 老刀把子，USER = 普通江湖人
  createdAt: number;     // 注册时间戳（毫秒）
}
```

> **自动 ADMIN 规则**：`createUser()` 时检测 `users.length === 0`，若为首位用户，自动设 `role = 'ADMIN'`。

### 5.2 BountyTask（悬赏任务）

```typescript
// 任务状态枚举（State Machine 的全部合法状态）
type BountyTaskStatus =
  | 'DRAFT'            // 草稿，未提交审核
  | 'PENDING_REVIEW'   // 待审核（位于珍宝闹市）
  | 'REJECTED'         // 审核失败
  | 'OPEN'             // 可接榜（位于悬赏集市）
  | 'ACCEPTED'         // 已被接榜，执行中
  | 'PENDING_CONFIRM'  // 执行人已提交完成，等待发布人确认
  | 'COMPLETED'        // 已完成，金币已发放
  | 'EXPIRED'          // 已过期（到截止日期未被完成）
  | 'ARCHIVED';        // 历史归档（位于光阴长河）

interface BountyTask {
  id: string;
  publisherId: string;          // 发布人（悬赏者）用户 ID
  title: string;                // 任务标题
  description: string;          // 任务描述
  imagesJson: string;           // JSON 数组字符串，存储 base64 图片列表
  baseCoins: number;            // 初始珍宝金币奖励
  decayPerDay: number;          // 每日递减金币数（0 = 不递减）
  isPublic: boolean;            // true = 公开悬赏，false = 私人悬赏
  isAnonymous: boolean;         // true = 隐藏发布人身份
  targetUserId: string | null;  // 私人悬赏的指定接受人（null = 不限定）
  status: BountyTaskStatus;
  publishedAt: number | null;   // 进入待审核的时间戳（用于递减计算起点）
  deadline: number | null;      // 截止时间戳（null = 无期限）
  reviewedAt: number | null;    // 审核时间戳
  reviewerId: string | null;    // 审核人（老刀把子）用户 ID
  rejectReason: string | null;  // 拒绝原因（仅 REJECTED 状态有值）
  claimerId: string | null;     // 当前接榜人（接榜人）用户 ID
  createdAt: number;
  updatedAt: number;
}
```

### 5.3 TaskClaim（接榜记录）

```typescript
type TaskClaimStatus = 'ACTIVE' | 'PENDING_CONFIRM' | 'COMPLETED' | 'CANCELLED';

interface TaskClaim {
  id: string;
  taskId: string;               // 关联悬赏任务 ID
  claimerId: string;            // 接榜人（接榜人）用户 ID
  claimedAt: number;            // 接榜时间戳
  submittedAt: number | null;   // 执行人提交完成申请时间戳
  confirmedAt: number | null;   // 发布人确认完成时间戳
  coinsAwarded: number | null;  // 实际发放金币（锁定于提交时，含递减结果）
  status: TaskClaimStatus;
}
```

### 5.4 HappyRecord（快活记录）

```typescript
type HappyRecordStatus = 'ACTIVE' | 'ARCHIVED';

interface HappyRecord {
  id: string;
  authorId: string;      // 快活人（快乐孩子）用户 ID
  title: string;         // 快活标题（如"看了场好电影"）
  description: string;   // 描述（如"陪着吃了顿火锅"）
  imagesJson: string;    // JSON 数组字符串，存储 base64 图片列表
  coinsSpent: number;    // 本次消耗的珍宝金币数
  isPublic: boolean;     // true = 公开（他人可在快活林看见）
  createdAt: number;     // 发布时间戳
  expiredAt: number;     // 过期时间戳 = createdAt + 86400000（24 小时）
  status: HappyRecordStatus;
}
```

### 5.5 CoinTransaction（金币流水）

```typescript
type CoinTransactionType =
  | 'BOUNTY_REWARD'  // 完成悬赏任务，获得金币
  | 'HAPPY_SPEND'    // 发布快活记录，消耗金币
  | 'INIT';          // 系统初始化（可给初始余额）

interface CoinTransaction {
  id: string;
  userId: string;           // 归属用户 ID
  amount: number;           // 正数 = 收入，负数 = 支出
  type: CoinTransactionType;
  relatedId: string | null; // 关联的任务 ID 或快活记录 ID
  description: string;      // 流水描述（如"完成任务：清理车库"）
  createdAt: number;
}
```

### 5.6 AppSettings（应用设置）

```typescript
interface AppSettings {
  currentUserId: string | null;    // 当前登录用户 ID（存于 settings 表）
  themeMode: 'light' | 'dark' | 'auto';
  updateManifestUrl: string;       // OTA（Over-The-Air，空中下载）更新检测地址
}
```

---

## 6. 数据库 Schema（SQLite）

完整定义在 `src/repositories/database.ts`，初始化时按顺序执行：

```sql
-- ========== 用户档案表 ==========
CREATE TABLE IF NOT EXISTS users (
  id           TEXT    PRIMARY KEY,
  nickname     TEXT    NOT NULL,
  avatar_base64 TEXT   NOT NULL DEFAULT '',
  bio          TEXT    NOT NULL DEFAULT '',
  coin_balance INTEGER NOT NULL DEFAULT 0,
  role         TEXT    NOT NULL DEFAULT 'USER',   -- 'ADMIN' | 'USER'
  created_at   INTEGER NOT NULL
);

-- ========== 悬赏任务表 ==========
CREATE TABLE IF NOT EXISTS bounty_tasks (
  id              TEXT    PRIMARY KEY,
  publisher_id    TEXT    NOT NULL,
  title           TEXT    NOT NULL,
  description     TEXT    NOT NULL DEFAULT '',
  images_json     TEXT    NOT NULL DEFAULT '[]',
  base_coins      INTEGER NOT NULL DEFAULT 0,
  decay_per_day   INTEGER NOT NULL DEFAULT 0,
  is_public       INTEGER NOT NULL DEFAULT 1,     -- 1=公开, 0=私人
  is_anonymous    INTEGER NOT NULL DEFAULT 0,     -- 1=匿名, 0=显示发布人
  target_user_id  TEXT,                           -- 私人悬赏目标用户（NULL=不限）
  status          TEXT    NOT NULL DEFAULT 'DRAFT',
  published_at    INTEGER,                        -- 进入待审核时间戳（递减计算起点）
  deadline        INTEGER,                        -- 截止时间戳（NULL=无期限）
  reviewed_at     INTEGER,
  reviewer_id     TEXT,
  reject_reason   TEXT,
  claimer_id      TEXT,
  created_at      INTEGER NOT NULL,
  updated_at      INTEGER NOT NULL,
  FOREIGN KEY (publisher_id) REFERENCES users(id),
  FOREIGN KEY (reviewer_id)  REFERENCES users(id),
  FOREIGN KEY (claimer_id)   REFERENCES users(id)
);

-- ========== 接榜记录表 ==========
CREATE TABLE IF NOT EXISTS task_claims (
  id           TEXT    PRIMARY KEY,
  task_id      TEXT    NOT NULL,
  claimer_id   TEXT    NOT NULL,
  claimed_at   INTEGER NOT NULL,
  submitted_at INTEGER,
  confirmed_at INTEGER,
  coins_awarded INTEGER,                          -- 锁定于提交时的实际金币
  status       TEXT    NOT NULL DEFAULT 'ACTIVE', -- 'ACTIVE'|'PENDING_CONFIRM'|'COMPLETED'|'CANCELLED'
  FOREIGN KEY (task_id)    REFERENCES bounty_tasks(id),
  FOREIGN KEY (claimer_id) REFERENCES users(id)
);

-- ========== 快活记录表 ==========
CREATE TABLE IF NOT EXISTS happy_records (
  id          TEXT    PRIMARY KEY,
  author_id   TEXT    NOT NULL,
  title       TEXT    NOT NULL,
  description TEXT    NOT NULL DEFAULT '',
  images_json TEXT    NOT NULL DEFAULT '[]',
  coins_spent INTEGER NOT NULL DEFAULT 0,
  is_public   INTEGER NOT NULL DEFAULT 1,
  created_at  INTEGER NOT NULL,
  expired_at  INTEGER NOT NULL,                   -- = created_at + 86400000
  status      TEXT    NOT NULL DEFAULT 'ACTIVE',  -- 'ACTIVE' | 'ARCHIVED'
  FOREIGN KEY (author_id) REFERENCES users(id)
);

-- ========== 金币流水表 ==========
CREATE TABLE IF NOT EXISTS coin_transactions (
  id          TEXT    PRIMARY KEY,
  user_id     TEXT    NOT NULL,
  amount      INTEGER NOT NULL,                   -- 正数=收入，负数=支出
  type        TEXT    NOT NULL,                   -- 'BOUNTY_REWARD'|'HAPPY_SPEND'|'INIT'
  related_id  TEXT,
  description TEXT    NOT NULL DEFAULT '',
  created_at  INTEGER NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- ========== 设置表（键值对，继承 BlueFir 原版结构）==========
CREATE TABLE IF NOT EXISTS settings (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
);

-- ========== 索引（Index）==========
CREATE INDEX IF NOT EXISTS idx_bounty_tasks_publisher  ON bounty_tasks(publisher_id);
CREATE INDEX IF NOT EXISTS idx_bounty_tasks_status     ON bounty_tasks(status);
CREATE INDEX IF NOT EXISTS idx_bounty_tasks_created    ON bounty_tasks(created_at DESC);
CREATE INDEX IF NOT EXISTS idx_bounty_tasks_claimer    ON bounty_tasks(claimer_id);
CREATE INDEX IF NOT EXISTS idx_task_claims_task        ON task_claims(task_id);
CREATE INDEX IF NOT EXISTS idx_task_claims_claimer     ON task_claims(claimer_id);
CREATE INDEX IF NOT EXISTS idx_happy_records_author    ON happy_records(author_id);
CREATE INDEX IF NOT EXISTS idx_happy_records_status    ON happy_records(status, expired_at);
CREATE INDEX IF NOT EXISTS idx_coin_tx_user_time       ON coin_transactions(user_id, created_at DESC);
```

---

## 7. Repository 层

### 7.1 数据库初始化（`database.ts`）

```typescript
import Database from '@tauri-apps/plugin-sql';

let db: Database | null = null;

// 与 BlueFir 相同的单例模式
export async function initDatabase(): Promise<Database> {
  if (db) return db;
  db = await Database.load('sqlite:zhenbao.db');
  await runMigrations(db);  // 执行上述所有 CREATE TABLE IF NOT EXISTS
  return db;
}

export function getDb(): Database {
  if (!db) throw new Error('[珍宝江湖] 数据库未初始化，请先调用 initDatabase()');
  return db;
}

// 注意：本项目全平台使用 SQLite，不再有 BlueFir 中 shouldUseSqlite() 的区分逻辑
```

### 7.2 Repository 接口定义

所有接口定义在各自的 `xxxRepository.ts` 文件开头：

```typescript
// ===== userRepository.ts =====
interface UserRepository {
  listUsers(): Promise<User[]>;
  getUserById(id: string): Promise<User | null>;
  createUser(data: Omit<User, 'createdAt'> & { createdAt?: number }): Promise<User>;
  updateUser(id: string, updates: Partial<Omit<User, 'id' | 'createdAt'>>): Promise<void>;
  getAdminUser(): Promise<User | null>;
  updateCoinBalance(userId: string, delta: number): Promise<number>; // 返回新余额
}

// ===== bountyTaskRepository.ts =====
interface BountyTaskRepository {
  createTask(data: Omit<BountyTask, 'id' | 'createdAt' | 'updatedAt'>): Promise<BountyTask>;
  getTaskById(id: string): Promise<BountyTask | null>;
  updateTask(id: string, updates: Partial<Omit<BountyTask, 'id' | 'createdAt'>>): Promise<void>;
  listByStatus(status: BountyTaskStatus | BountyTaskStatus[]): Promise<BountyTask[]>;
  listByPublisher(publisherId: string): Promise<BountyTask[]>;
  listPublicByStatus(status: BountyTaskStatus): Promise<BountyTask[]>;
  listForUser(userId: string, status: BountyTaskStatus): Promise<BountyTask[]>; // 公开+自己私人
}

// ===== taskClaimRepository.ts =====
interface TaskClaimRepository {
  createClaim(data: Omit<TaskClaim, 'id'>): Promise<TaskClaim>;
  getClaimById(id: string): Promise<TaskClaim | null>;
  getActiveClaimByTaskId(taskId: string): Promise<TaskClaim | null>;
  updateClaim(id: string, updates: Partial<Omit<TaskClaim, 'id'>>): Promise<void>;
  listByUser(userId: string): Promise<TaskClaim[]>;
}

// ===== happyRecordRepository.ts =====
interface HappyRecordRepository {
  createRecord(data: Omit<HappyRecord, 'id'>): Promise<HappyRecord>;
  getRecordById(id: string): Promise<HappyRecord | null>;
  listActiveRecords(): Promise<HappyRecord[]>;       // 所有 status='ACTIVE'
  listPublicActiveRecords(): Promise<HappyRecord[]>; // is_public=1 且 status='ACTIVE'
  listArchivedRecords(authorId?: string): Promise<HappyRecord[]>;
  archiveExpiredRecords(): Promise<number>;           // 批量归档过期记录，返回归档数量
  updateStatus(id: string, status: HappyRecordStatus): Promise<void>;
}

// ===== coinTransactionRepository.ts =====
interface CoinTransactionRepository {
  createTransaction(data: Omit<CoinTransaction, 'id'>): Promise<CoinTransaction>;
  listByUser(userId: string, limit?: number): Promise<CoinTransaction[]>;
}

// ===== settingsRepository.ts（完全继承 BlueFir 原版）=====
interface SettingsRepository {
  get(key: string): Promise<string | null>;
  set(key: string, value: string): Promise<void>;
  getAll(): Promise<Record<string, string>>;
}
```

### 7.3 工厂函数模式（继承 BlueFir）

每个 Repository 文件末尾导出工厂函数：

```typescript
// 示例：userRepository.ts 末尾
export function createUserRepository(): UserRepository {
  return new SqliteUserRepository(getDb());
}

// bountyTaskRepository.ts 末尾
export function createBountyTaskRepository(): BountyTaskRepository {
  return new SqliteBountyTaskRepository(getDb());
}

// 其余 Repository 同理，命名模式：create[Entity]Repository()
```

---

## 8. Store 层（Zustand）

所有 Store 使用 Zustand 的 `create` 函数，每个实体一个 Store，与 BlueFir 模式一致。

### 8.1 userStore（用户 + 多档案管理）

```typescript
interface UserState {
  users: User[];          // 本地所有用户档案列表
  currentUser: User | null;  // 当前登录用户
  loading: boolean;

  loadUsers: () => Promise<void>;
  createUser: (nickname: string, avatarBase64?: string) => Promise<User>;
  switchUser: (userId: string) => Promise<void>;
  updateProfile: (updates: Partial<Pick<User, 'nickname' | 'avatarBase64' | 'bio'>>) => Promise<void>;
  isAdmin: () => boolean;  // 快捷判断当前用户是否为 ADMIN
}
```

### 8.2 bountyTaskStore（悬赏任务 + 所有任务操作）

```typescript
interface BountyTaskState {
  pendingTasks: BountyTask[];  // 珍宝闹市：待审核任务（当前用户发布的）
  openTasks: BountyTask[];     // 悬赏集市：公开可接榜任务
  activeTasks: BountyTask[];   // 我的进行中任务（我接取的 ACCEPTED/PENDING_CONFIRM）
  loading: boolean;

  loadNoisyMarket: () => Promise<void>;    // 加载珍宝闹市数据
  loadBountyMarket: () => Promise<void>;   // 加载悬赏集市数据
  loadMyActiveTasks: () => Promise<void>;  // 加载我的进行中任务

  // 发布人操作
  createTask: (data: CreateTaskInput) => Promise<BountyTask>;
  submitForReview: (taskId: string) => Promise<void>;    // DRAFT → PENDING_REVIEW
  confirmCompletion: (taskId: string) => Promise<void>;  // PENDING_CONFIRM → COMPLETED（+ 发放金币）
  deleteTask: (taskId: string) => Promise<void>;         // 仅 DRAFT / PENDING_REVIEW 可删

  // 审核人操作（调用前需验证 isAdmin()）
  approveTask: (taskId: string) => Promise<void>;                 // PENDING_REVIEW → OPEN
  rejectTask: (taskId: string, reason: string) => Promise<void>;  // PENDING_REVIEW → REJECTED

  // 执行人操作
  claimTask: (taskId: string) => Promise<void>;        // OPEN → ACCEPTED
  submitCompletion: (taskId: string) => Promise<void>; // ACCEPTED → PENDING_CONFIRM（锁定金币）
}
```

### 8.3 happyRecordStore（快活记录）

```typescript
interface HappyRecordState {
  activeRecords: HappyRecord[];  // 快活林：24 小时内的公开快活记录
  loading: boolean;

  loadActiveRecords: () => Promise<void>;
  createRecord: (data: CreateHappyInput) => Promise<HappyRecord>; // 扣金币 + 创建记录
  archiveExpired: () => Promise<void>;  // 批量归档过期记录（App 启动时 + 进入快活林时调用）
}
```

### 8.4 coinStore（金币余额 + 流水）

```typescript
interface CoinState {
  balance: number;                   // 当前用户金币余额
  transactions: CoinTransaction[];   // 流水列表
  loading: boolean;

  loadBalance: () => Promise<void>;
  loadTransactions: () => Promise<void>;
  refreshBalance: () => Promise<void>;  // 余额变动后调用（如完成任务/发快活后）
}
```

### 8.5 settingsStore（完整继承 BlueFir 版本）

管理 `AppSettings` 键值对，使用 settings 表，key 前缀为 `app.`：

```typescript
interface SettingsState {
  settings: AppSettings;
  loading: boolean;

  loadSettings: () => Promise<void>;
  updateSetting: <K extends keyof AppSettings>(key: K, value: AppSettings[K]) => Promise<void>;
}
```

---

## 9. Service 层

### 9.1 coinService（珍宝金币计算服务）

```typescript
// ======= 递减金币计算 =======
// 公式：currentCoins = max(baseCoins - decayPerDay * floor((now - publishedAt) / 86400000), 0)
export function calculateCurrentCoins(task: BountyTask, atTime: number = Date.now()): number {
  if (!task.publishedAt || task.decayPerDay === 0) return task.baseCoins;
  const daysPassed = Math.floor((atTime - task.publishedAt) / 86400000);
  return Math.max(task.baseCoins - task.decayPerDay * daysPassed, 0);
}

// ======= 金币锁定（提交完成时调用）=======
// 在 TaskClaim.coinsAwarded 中记录提交瞬间的金币值，后续不再递减
export function lockCoinsAtSubmit(task: BountyTask): number {
  return calculateCurrentCoins(task, Date.now());
}

// ======= 发放金币（Repository 层事务：更新余额 + 写流水）=======
export async function awardCoins(
  userId: string,
  amount: number,
  relatedId: string,
  description: string
): Promise<void>

// ======= 扣除金币（发布快活时调用，需先校验余额充足）=======
export async function spendCoins(
  userId: string,
  amount: number,
  relatedId: string,
  description: string
): Promise<void>
```

### 9.2 taskLifecycleService（任务状态机服务）

```typescript
// 合法的状态转换白名单
const VALID_TRANSITIONS: Record<BountyTaskStatus, BountyTaskStatus[]> = {
  'DRAFT':           ['PENDING_REVIEW'],
  'PENDING_REVIEW':  ['OPEN', 'REJECTED'],
  'OPEN':            ['ACCEPTED', 'EXPIRED'],
  'ACCEPTED':        ['PENDING_CONFIRM', 'OPEN'],  // 后者为取消接榜（可选实现）
  'PENDING_CONFIRM': ['COMPLETED'],
  'COMPLETED':       ['ARCHIVED'],
  'EXPIRED':         ['ARCHIVED'],
  'REJECTED':        ['ARCHIVED'],
  'ARCHIVED':        [],
};

export function validateTransition(from: BountyTaskStatus, to: BountyTaskStatus): boolean {
  return VALID_TRANSITIONS[from]?.includes(to) ?? false;
}

export function assertTransition(from: BountyTaskStatus, to: BountyTaskStatus): void {
  if (!validateTransition(from, to)) {
    throw new Error(`非法状态转换：${from} → ${to}`);
  }
}
```

### 9.3 backupService（完整继承 BlueFir 模式）

```typescript
interface BackupPayload {
  app: 'ZhenbaoJianghu';
  version: 1;
  exportedAt: number;
  users: User[];
  bountyTasks: BountyTask[];
  taskClaims: TaskClaim[];
  happyRecords: HappyRecord[];
  coinTransactions: CoinTransaction[];
  settings: Record<string, string>;
}

export async function createBackupPayload(): Promise<BackupPayload>

// JSON → Blob → 触发文件下载（继承 BlueFir 的 downloadBackup 实现）
export function downloadBackup(payload: BackupPayload): void

// 校验 app 字段和 version 字段，格式不合法则抛出错误
export function parseBackup(text: string): BackupPayload
```

---

## 10. UI 层

### 10.1 页面路由（继承 BlueFir 无路由模式）

```typescript
type PageId =
  | 'userSetup'     // 初入江湖：首次启动创建用户
  | 'home'          // 江湖大厅：四大区域入口 + 金币展示
  | 'noisyMarket'   // 珍宝闹市：我发布的任务（草稿 + 待审核 + 已拒绝）
  | 'bountyMarket'  // 悬赏集市：公开可接榜任务
  | 'happyForest'   // 快活林：24 小时内快活记录
  | 'timeRiver'     // 光阴长河：历史归档
  | 'profile'       // 个人中心：信息编辑 + 用户切换 + 统计
  | 'reviewPanel'   // 老刀把子台：审核面板（仅 ADMIN 可访问）
  | 'taskCreate'    // 悬赏令：创建悬赏任务表单
  | 'taskDetail'    // 令牌详情：任务详情 + 操作按钮
  | 'happyCreate'   // 快活令：创建快活记录表单
  | 'coinLedger'    // 金币账册：金币流水列表
  | 'backup';       // 封存记录：备份导出 / 导入

// App.tsx 中
const [page, setPage] = useState<PageId>('userSetup');
// 条件渲染切换页面（同 BlueFir 模式）
```

**启动逻辑**：App 初始化时：
1. 调用 `initDatabase()`
2. 读取 `settings` 表中 `app.currentUserId`
3. 若为 null（首次启动）→ 导航至 `userSetup`
4. 若有值 → 加载用户数据 → 导航至 `home`

### 10.2 页面功能说明

| 页面 ID | 江湖名称 | 核心功能 |
|---|---|---|
| `userSetup` | 初入江湖 | 首次启动引导：输入昵称 → 创建首位用户（自动 ADMIN） |
| `home` | 江湖大厅 | 四大区域入口卡片 + 当前金币余额 + 待处理事项数量提示 |
| `noisyMarket` | 珍宝闹市 | 我发布的所有任务（草稿/待审核/已拒绝）+ 发布新任务按钮 |
| `bountyMarket` | 悬赏集市 | 公开可接榜任务列表 + 实时金币显示 + 接榜操作 |
| `happyForest` | 快活林 | 24 小时内快活记录 + 发布快活按钮 + 剩余时间倒计时 |
| `timeRiver` | 光阴长河 | 历史记录 Tab 分类展示（已完成/已过期/已归档快活） |
| `profile` | 个人中心 | 编辑昵称/头像/简介 + 用户档案切换 + 统计数据 |
| `reviewPanel` | 老刀把子台 | 待审核任务列表 + 通过/拒绝操作（仅 ADMIN） |
| `taskCreate` | 悬赏令 | 创建悬赏任务表单（标题/描述/金币/递减/截止/可见性/图片） |
| `taskDetail` | 令牌详情 | 完整任务信息 + 根据当前用户角色显示对应操作按钮 |
| `happyCreate` | 快活令 | 创建快活记录表单（标题/描述/消耗金币/图片/可见性） |
| `coinLedger` | 金币账册 | 当前用户金币收支流水 + 当前余额 |
| `backup` | 封存记录 | 导出/导入 JSON 备份文件 |

### 10.3 底部导航栏

```
┌──────┬──────┬──────┬──────┬──────┐
│ 集市  │ 闹市  │快活林│ 长河  │  我  │
│  🏮  │  📜  │  🌿  │  🌊  │  👤  │
└──────┴──────┴──────┴──────┴──────┘
bounty  noisy  happy  time   profile
Market  Market Forest River
```

ADMIN 用户在 `profile` 页面顶部展示「老刀把子台」入口，显示待审核任务数量徽章（Badge）。

### 10.4 核心 UI 组件

| 组件名 | 用途 |
|---|---|
| `TaskCard` | 悬赏任务卡片：标题 + 当前实时金币 + 状态标签 + 截止倒计时 |
| `HappyCard` | 快活记录卡片：标题 + 图片 + 消耗金币 + 剩余时间倒计时 |
| `CoinBadge` | 金币数量徽章（带 💰 图标） |
| `StatusTag` | 状态标签（不同状态不同颜色） |
| `ImagePicker` | 图片选择（拍照/相册，转为 base64，压缩到 200KB 以内） |
| `UserAvatar` | 用户头像（base64 图片，或文字首字母占位符） |
| `ConfirmDialog` | 二次确认对话框（重要操作使用，如接榜/确认完成/拒绝审核） |
| `CoinDecayTimer` | 显示当前任务实时金币 + 下次递减倒计时 |
| `EmptyState` | 空状态占位（区域无数据时展示） |

---

## 11. 核心业务逻辑

### 11.1 任务完整状态机（State Machine）

```
                     ┌─────────────────┐
                     │   DRAFT（草稿）   │
                     └────────┬────────┘
                              │ 用户点击「发往闹市」
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                 PENDING_REVIEW（待审核）                          │
│                       珍宝闹市                                    │
└──────────┬──────────────────────────────────────────┬──────────┘
           │ ADMIN 通过审核                              │ ADMIN 拒绝审核
           ▼                                            ▼
┌──────────────────┐                        ┌──────────────────────┐
│   OPEN（可接榜）  │                        │  REJECTED（已拒绝）   │
│    悬赏集市       │                        └──────────┬───────────┘
└────────┬─────────┘                                   │ 自动归档
         │                       截止日期到 ────────────▼
         │ 执行人接榜            ┌────────────────────────┐
         ▼                       │  EXPIRED（已过期）      │
┌────────────────┐              └──────────┬─────────────┘
│ ACCEPTED（已   │                         │ 自动归档
│ 接榜）         │                         ▼
└──────┬─────────┘              ┌────────────────────────┐
       │ 执行人提交完成          │    ARCHIVED（归档）     │
       ▼                        │      光阴长河            │
┌──────────────────────┐        └────────────────────────┘
│ PENDING_CONFIRM（待  │                 ▲
│ 发布人确认）          │                 │ 所有终态均流入此处
└──────────┬───────────┘
           │ 发布人确认完成 + 发放金币
           ▼
┌──────────────────────┐
│  COMPLETED（已完成）  │──── 自动归档 ──→ ARCHIVED
└──────────────────────┘
```

**核心约束**：
- 任务进入 `PENDING_REVIEW` 后（审核通过后）**永久不可删除**
- 草稿和待审核任务可由发布人删除
- 同一任务在同一时刻最多有一个 `ACTIVE` 状态的接榜记录
- 发布人不能接取自己发布的任务（建议实现，提示错误即可）

### 11.2 递减金币计算规则

```
初始奖励：baseCoins = 100 珍宝金币
每日递减：decayPerDay = 5
发布时间：publishedAt = T0

第 0 天（当天）：100 金币
第 1 天：         95 金币
第 2 天：         90 金币
...
第 20 天：         0 金币（达到下限，保持 0 不变为负数）

计算公式：currentCoins = max(baseCoins - decayPerDay × floor((now - publishedAt) / 86400000), 0)
```

**金币锁定时机**：执行人点击「提交完成」时，系统立即调用 `lockCoinsAtSubmit(task)` 计算并记录在 `TaskClaim.coinsAwarded` 中。此后即便时间继续流逝，发放的金币数量**不再变化**。

### 11.3 快活记录 24 小时过期机制

```typescript
// 创建时：expiredAt = createdAt + 86400000（24 小时 = 24 × 60 × 60 × 1000 毫秒）

// 触发时机：
// 1. App 每次启动时（在 initDatabase 之后）
// 2. 每次进入快活林页面时

// 执行逻辑（happyRecordRepository 实现）：
// UPDATE happy_records SET status = 'ARCHIVED' 
// WHERE status = 'ACTIVE' AND expired_at <= {Date.now()}
```

### 11.4 权限控制矩阵

| 操作 | USER | ADMIN | 备注 |
|---|---|---|---|
| 创建悬赏任务 | ✅ | ✅ | |
| 提交任务审核 | ✅ | ✅ | 仅自己的 DRAFT 任务 |
| 审核（通过/拒绝）任务 | ❌ | ✅ | ADMIN 专属 |
| 接取任务 | ✅ | ✅ | 不能接取自己发布的 |
| 提交任务完成 | ✅ | ✅ | 仅自己接取的任务 |
| 确认任务完成 | ✅ | ✅ | 仅自己发布的任务 |
| 发布快活记录 | ✅ | ✅ | 余额充足时 |
| 查看公开悬赏集市 | ✅ | ✅ | |
| 删除草稿/待审核任务 | ✅ | ✅ | 仅自己的，且状态合法 |
| 删除已审核任务 | ❌ | ❌ | **永久禁止，任何人** |

---

## 12. Tauri 配置

### 12.1 tauri.conf.json

```json
{
  "productName": "珍宝江湖",
  "identifier": "com.hitpointcloud.zhenbao",
  "app": {
    "windows": [{
      "title": "珍宝江湖",
      "width": 400,
      "height": 800,
      "minWidth": 360,
      "minHeight": 640
    }]
  },
  "build": {
    "beforeDevCommand": "npm run dev",
    "devUrl": "http://localhost:1420",
    "beforeBuildCommand": "npm run build",
    "frontendDist": "../dist"
  }
}
```

### 12.2 Rust 插件注册（`src-tauri/src/lib.rs`）

```rust
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_dialog::init())
        .plugin(tauri_plugin_fs::init())
        .plugin(tauri_plugin_notification::init())
        .plugin(tauri_plugin_opener::init())
        .plugin(tauri_plugin_sql::Builder::default().build())
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

### 12.3 权限声明（`capabilities/default.json`）

```json
{
  "identifier": "default",
  "description": "Default permissions",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "dialog:default",
    "fs:default",
    "notification:default",
    "opener:default",
    "sql:default"
  ]
}
```

### 12.4 Rust 依赖（`Cargo.toml` 核心部分）

```toml
[dependencies]
tauri = { version = "2", features = [] }
tauri-plugin-dialog = "2"
tauri-plugin-fs = "2"
tauri-plugin-notification = "2"
tauri-plugin-opener = "2"
serde = { version = "1", features = ["derive"] }
serde_json = "1"

[dependencies.tauri-plugin-sql]
version = "2"
features = ["sqlite"]

[build-dependencies]
tauri-build = { version = "2", features = [] }
```

---

## 13. 分步实现计划

> ⚠️ **实现约束**：向 LLM 请求时，每次只实现**一个阶段**的内容。
> 每个阶段完成后需验证可运行，再进入下一阶段。

---

### 第一阶段：项目初始化 + 架构骨架

**目标**：可运行的空壳 + 底部导航可切换 + 数据库 schema 就绪

**任务清单**：
1. 基于 BlueFir Companion 的 Tauri v2 + React + TypeScript + Vite 配置，初始化新项目
2. 配置 `tauri.conf.json`（产品名 `珍宝江湖`、identifier `com.hitpointcloud.zhenbao`、窗口尺寸 400×800）
3. 注册 Tauri 插件（`lib.rs` + `Cargo.toml` + `capabilities/default.json`）
4. 创建 `src/lib/types.ts`（本文档第 5 节所有 TypeScript 类型定义）
5. 创建 `src/lib/constants.ts`（BountyTaskStatus 枚举、VALID_TRANSITIONS 对象等常量）
6. 创建 `src/lib/utils.ts`（`generateId()` 使用 `crypto.randomUUID()`，时间格式化函数，金币格式化函数）
7. 创建 `src/repositories/database.ts`（`initDatabase()` + 第 6 节完整 SQL schema）
8. 创建 `App.tsx` 骨架：`page` 状态 + 底部导航栏（5 个按钮）+ 每个页面的空占位组件
9. 在 `App.tsx` 的 `useEffect` 中调用 `initDatabase()`

**验收标准**：`npm run tauri dev` 可启动，底部导航可切换 5 个空页面，控制台无报错。

---

### 第二阶段：Repository 层

**目标**：所有数据访问层封装完成，可独立调用验证

**任务清单**：
1. 实现 `src/repositories/settingsRepository.ts`（完整复用 BlueFir 原版 SqliteSettingsRepository）
2. 实现 `src/repositories/userRepository.ts`（SQLite 实现 + `createUserRepository()` 工厂函数）
3. 实现 `src/repositories/bountyTaskRepository.ts`（SQLite 实现 + 工厂函数）
4. 实现 `src/repositories/taskClaimRepository.ts`（SQLite 实现 + 工厂函数）
5. 实现 `src/repositories/happyRecordRepository.ts`（SQLite 实现 + `archiveExpiredRecords()` 实现 + 工厂函数）
6. 实现 `src/repositories/coinTransactionRepository.ts`（SQLite 实现 + 工厂函数）

**验收标准**：每个 Repository 的主要方法（createXxx、getXxxById、listXxx）可被调用且数据正确持久化到 SQLite。

---

### 第三阶段：用户系统

**目标**：多用户档案、首次启动引导、用户切换

**任务清单**：
1. 实现 `src/services/coinService.ts`（`calculateCurrentCoins`、`awardCoins`、`spendCoins`、`lockCoinsAtSubmit`）
2. 实现 `src/stores/settingsStore.ts`（继承 BlueFir 版本，管理 `currentUserId`）
3. 实现 `src/stores/userStore.ts`（`loadUsers`、`createUser` 含 ADMIN 自动判断、`switchUser`、`updateProfile`、`isAdmin`）
4. 实现 `src/stores/coinStore.ts`（`loadBalance`、`loadTransactions`、`refreshBalance`）
5. 实现 `UserSetupPage`（首次启动页）：昵称输入 + 创建首位用户 + 跳转主页
6. 实现 `ProfilePage`（个人中心页）：
   - 展示当前用户昵称/头像/金币余额/简介
   - 编辑昵称/头像（ImagePicker 组件实现图片选取 + base64 转换 + 压缩）
   - 用户列表（切换用户 + 新建用户）
   - ADMIN 专属：老刀把子台入口（显示待审核数量徽章）
7. App 启动逻辑：读取 `currentUserId`，为空则跳 `userSetup`，否则跳 `home`

**验收标准**：可创建用户、切换用户、编辑个人信息、头像正确显示。

---

### 第四阶段：悬赏发布 + 审核系统（珍宝闹市 + 老刀把子台）

**目标**：发布任务 → 待审核 → ADMIN 审核（通过/拒绝）完整流程

**任务清单**：
1. 实现 `src/services/taskLifecycleService.ts`（状态机验证 + `assertTransition`）
2. 实现 `src/stores/bountyTaskStore.ts` 的前半部分：`createTask`、`submitForReview`、`approveTask`、`rejectTask`、`loadNoisyMarket`
3. 实现 `TaskCreatePage`（悬赏令）表单：
   - 标题、描述（文本域）
   - 基础金币数量（数字输入）
   - 每日递减金币（数字输入，0 = 不递减）
   - 截止日期（日期选择器，可为空）
   - 公开/私人切换、是否匿名切换
   - ImagePicker（最多 3 张图片）
   - 「存为草稿」+ 「直接发往闹市」双按钮
4. 实现 `NoisyMarketPage`（珍宝闹市）：
   - 我发布的任务列表（DRAFT + PENDING_REVIEW + REJECTED）
   - TaskCard 展示（含状态标签 StatusTag）
   - 草稿可编辑/删除；待审核/已拒绝不可修改
   - 右下角浮动发布按钮（跳转 `taskCreate`）
5. 实现 `ReviewPanelPage`（老刀把子台，仅 ADMIN 可访问）：
   - 待审核任务列表（全局所有用户的 PENDING_REVIEW 任务）
   - 展开查看任务详情
   - 「通过」按钮（→ OPEN）+ 「拒绝」按钮（弹窗填写拒绝原因 → REJECTED）
6. 实现 `TaskDetailPage`（令牌详情）基础版：展示任务完整信息（暂时无操作按钮）

**验收标准**：完整走通「创建 → 提交审核 → 老刀把子台审核通过」全流程。

---

### 第五阶段：悬赏集市 + 接榜 + 完成确认

**目标**：浏览悬赏集市、接取任务、提交完成、发布人确认发币

**任务清单**：
1. 实现 `src/stores/taskClaimStore.ts`
2. 在 `bountyTaskStore` 中补全：`claimTask`、`submitCompletion`（锁定金币）、`confirmCompletion`（发放金币）、`loadBountyMarket`、`loadMyActiveTasks`
3. 实现 `BountyMarketPage`（悬赏集市）：
   - 公开 OPEN 状态任务列表
   - 每个 TaskCard 显示实时金币（`calculateCurrentCoins`）+ CoinDecayTimer 组件
   - 点击进入 `taskDetail`
4. 完善 `TaskDetailPage`（令牌详情），根据当前用户角色和任务状态，动态显示操作按钮：
   - 任务是 OPEN 且非自己发布 → 显示「接榜」按钮（ConfirmDialog 二次确认）
   - 任务是 ACCEPTED 且我是接榜人 → 显示「提交完成」按钮
   - 任务是 PENDING_CONFIRM 且我是发布人 → 显示「确认完成，发放 X 金币」按钮
5. 确认完成后：调用 `awardCoins()` 发放金币 → 更新 `users.coin_balance` → 写入金币流水 → 任务状态转为 COMPLETED → 自动归档为 ARCHIVED
6. 在 `ProfilePage` 和底部导航 `profile` 位置显示当前金币余额

**验收标准**：完整走通「接榜 → 提交完成 → 发布人确认 → 金币入账 → 余额更新」全流程。

---

### 第六阶段：快活林 + 金币消费

**目标**：发布快活记录、消费金币、24 小时过期归档

**任务清单**：
1. 实现 `src/stores/happyRecordStore.ts`（`loadActiveRecords`、`createRecord`、`archiveExpired`）
2. 实现 `HappyCreatePage`（快活令）表单：
   - 标题、描述（文本域）
   - 消耗珍宝金币数量（数字输入，带当前余额提示，不可超过余额，最小为 1）
   - 公开/私人切换
   - ImagePicker（最多 5 张图片）
   - 发布按钮（扣除金币 + 创建记录 + 写金币流水）
3. 实现 `HappyForestPage`（快活林）：
   - 公开 ACTIVE 状态快活记录列表
   - HappyCard（标题 + 缩略图 + 消耗金币 + 剩余时间倒计时）
   - 右下角浮动发布按钮（跳转 `happyCreate`）
   - 进入页面时自动调用 `archiveExpired()`
4. 实现 `CoinLedgerPage`（金币账册）：
   - 当前余额卡片
   - 金币收支流水列表（时间倒序，正数绿色/负数红色）
5. App 启动时在 `initDatabase()` 之后调用 `happyRecordStore.archiveExpired()`

**验收标准**：发布快活 → 金币扣除 → 快活林展示 → 24 小时后归档到光阴长河。

---

### 第七阶段：光阴长河 + 统计 + 备份 + UI 收尾

**目标**：历史沉淀、数据统计、备份功能、整体 UI 武侠风格化

**任务清单**：
1. 实现 `TimeRiverPage`（光阴长河），Tab 分类展示：
   - Tab 1「已完成任务」：status = COMPLETED + ARCHIVED 的悬赏任务（我发布 + 我接取）
   - Tab 2「已归档快活」：status = ARCHIVED 的快活记录（我发布的）
   - Tab 3「已过期/拒绝」：EXPIRED + REJECTED 的任务
2. 完善 `HomePage`（江湖大厅）：
   - 四大区域入口卡片（图标 + 名称 + 数量徽章）
   - 当前用户信息条（头像 + 昵称 + 金币余额）
   - 待处理提示：「待审核 X 个」（ADMIN 专属）、「我的接榜任务 X 个」
3. 在 `ProfilePage` 增加统计面板：
   - 累计完成任务数 / 累计获得金币 / 累计消耗金币 / 加入江湖时间
4. 实现 `backupService.ts`（继承 BlueFir 的 `downloadBackup` + `parseBackup` 逻辑）
5. 实现 `BackupPage`（封存记录）：导出 JSON + 导入 JSON（导入后刷新所有 Store）
6. UI 整体风格：
   - 主色调参考：深墨绿 + 金色（江湖/水墨风格）
   - 状态标签颜色：OPEN=金色、ACCEPTED=蓝色、COMPLETED=绿色、REJECTED=红色、EXPIRED=灰色
   - 字体：区域名称使用较大字号，突出江湖感
   - 空状态（EmptyState）配武侠风格提示文案

**验收标准**：所有区域数据正确流转，备份导出/导入正确，整体视觉统一。

---

## 14. 关键约束与实现注意事项

### 14.1 MVP 范围外（不做）

- ❌ 即时聊天 / 消息通知系统
- ❌ 网络联机 / 服务端同步
- ❌ 支付 / 真实货币
- ❌ AI 审核 / AI 教练
- ❌ 排行榜
- ❌ WebSocket（Web Socket，网络套接字）
- ❌ 复杂好友关系系统

### 14.2 图片处理规范

MVP 阶段使用 base64 存储，简单可靠：

```typescript
// ImagePicker 组件内部处理逻辑
async function compressAndConvertToBase64(file: File, maxSizeKB: number = 200): Promise<string> {
  // 使用 Canvas API 压缩图片，确保 base64 体积在 200KB 以内
  // 返回格式：'data:image/jpeg;base64,...'
}

// 存储格式（imagesJson 字段）：
// JSON.stringify(['data:image/jpeg;base64,...', 'data:image/jpeg;base64,...'])
```

> ⚠️ 注意：单张图片 base64 过大会导致 SQLite 行体积膨胀，务必在存储前压缩。

### 14.3 时间处理统一规范

- 所有时间戳：毫秒级 Unix 时间戳，使用 `Date.now()`，SQLite 存为 `INTEGER`
- 24 小时换算：`86400000`（毫秒）
- 时间显示：使用 `utils.ts` 中统一的格式化函数（如「3 天前」、「剩余 2 小时 15 分」）

### 14.4 UUID 生成

```typescript
// utils.ts
export function generateId(): string {
  return crypto.randomUUID();  // 现代浏览器和 Tauri WebView 均支持
}
```

### 14.5 数据库操作约束

- 金币发放操作（`awardCoins`）必须原子性（Atomic）执行：更新余额 + 写流水必须在同一逻辑单元中，任一失败应回滚
- 接榜操作（`claimTask`）执行前需检查任务仍为 `OPEN` 状态（防并发，虽然本地应用并发概率极低）
- `archiveExpiredRecords()` 使用单条 SQL 批量更新，不逐条处理

---

## 15. 依赖清单

### 前端运行时依赖

```json
{
  "@tauri-apps/api": "^2.11.0",
  "@tauri-apps/plugin-dialog": "^2.7.1",
  "@tauri-apps/plugin-fs": "^2.5.1",
  "@tauri-apps/plugin-notification": "^2.3.3",
  "@tauri-apps/plugin-opener": "^2.5.4",
  "@tauri-apps/plugin-sql": "^2.4.0",
  "react": "^19.2.7",
  "react-dom": "^19.2.7",
  "zustand": "^5.0.14"
}
```

### 前端开发依赖

```json
{
  "@tauri-apps/cli": "^2.11.2",
  "@types/react": "^19.2.16",
  "@types/react-dom": "^19.2.3",
  "@vitejs/plugin-react": "^6.0.2",
  "typescript": "^6.0.3",
  "vite": "^8.0.16"
}
```

### Rust 依赖（`Cargo.toml`）

```toml
[dependencies]
tauri = { version = "2", features = [] }
tauri-plugin-dialog = "2"
tauri-plugin-fs = "2"
tauri-plugin-notification = "2"
tauri-plugin-opener = "2"
serde = { version = "1", features = ["derive"] }
serde_json = "1"

[dependencies.tauri-plugin-sql]
version = "2"
features = ["sqlite"]

[build-dependencies]
tauri-build = { version = "2", features = [] }
```

---

## 附录：向 LLM 的实现提示

### 每阶段 Prompt（提示词）模板

```
我在开发一个名为「珍宝江湖」的 Android 本地应用，基于 Tauri v2 + React + TypeScript + Zustand 架构。
现在实现【第 X 阶段：XXXXX】。

请参考以下两份文档：
1. ARCHITECTURE.md（BlueFir Companion 架构文档，本项目完整继承其架构模式）
2. 珍宝江湖_PRD_完整实现文档.md（本项目 PRD，当前阶段任务见第 13 节第 X 阶段）

第 X 阶段任务清单：
1. [从 PRD 第 13 节复制对应任务清单]

请严格按照 PRD 中的类型定义、接口签名、数据库 Schema 实现，不要自行发挥增加未定义的功能。
```

### 调试 APK 构建命令

```bash
# 开发模式（Hot Reload，热重载）
npm run tauri dev

# 构建 Android APK（Android Package）
npm run tauri android build

# 产物路径
# src-tauri/gen/android/app/build/outputs/apk/universal/debug/
```

---

> **文档版本**：v1.0
> **生成日期**：2026-06-12
> **架构基础**：BlueFir Companion ARCHITECTURE.md
> **目标平台**：Android（APK）
> **Namespace（命名空间）**：com.hitpointcloud.zhenbao
