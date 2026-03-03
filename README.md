# Nuxt 3 OpenCode Template

> Nuxt 3 全端開發專案模板，整合 OpenCode AI Agent 自動化開發流程。

## 快速開始

### 1. 安裝 OpenCode CLI

```bash
# macOS/Linux
curl -fsSL https://opencode.ai/install.sh | bash

# Windows (PowerShell)
iwr https://opencode.ai/install.ps1 | iex

# 或透過 Homebrew
brew install opencode
```

### 2. 使用此模板

```bash
# 複製此模板到新專案
cp -r nuxt-opencode-template my-new-project
cd my-new-project

# 初始化 Git
git init
git add -A
git commit -m "init: project setup from nuxt-opencode-template"
```

### 3. 開始開發

```bash
# 啟動 OpenCode
opencode

# 或指定模型
opencode --model anthropic/claude-sonnet-4
```

## 目錄結構

```
.
├── .opencode/
│   ├── agents/              # Agent 定義
│   │   ├── orchestrator.md  # 流程主控者
│   │   ├── architect.md     # 系統架構師
│   │   ├── backend-dev.md   # 後端開發者
│   │   ├── frontend-dev.md  # 前端開發者
│   │   ├── tester.md        # 測試工程師
│   │   └── reviewer.md      # 程式碼審查者
│   └── skills/
│       ├── workflow-playbook/     # 8 階段開發流程
│       │   ├── SKILL.md
│       │   ├── phases/
│       │   └── templates/
│       ├── nuxt3-fullstack-guide/ # Nuxt 3 全端開發指南
│       ├── frontend-design/       # 前端設計技能
│       ├── ui-ux-pro-max/         # UI/UX 設計技能
│       └── skill-creator/         # 技能建立指南
├── docs/
│   ├── context/             # Agent 狀態檔案
│   │   ├── progress.md      # 開發進度
│   │   ├── decisions.md     # 技術決策
│   │   ├── completed-files.md
│   │   ├── issues.md
│   │   ├── locks.md
│   │   └── automated-checks.md
│   └── design/              # 設計文件（Phase 1-2 產出）
├── opencode.json            # OpenCode 配置
├── AGENTS.md                # 專案指引（相當於 CLAUDE.md）
└── README.md
```

## 開發流程（8 Phase Workflow）

```
Phase 1 → Phase 2 → Phase 3 → Phase 4 ──→ Phase 6 → Phase 7 → Phase 8
需求分析   架構設計   環境掃描   後端開發      測試     程式碼審查  完成交付
                     與驗證
                                Phase 5 ──┘
                                前端開發
```

| Phase | 負責者 | 產出 |
|-------|--------|------|
| 1. 需求分析 | orchestrator | `docs/design/feature-spec.md` |
| 2. 架構設計 | @architect | `docs/design/architecture.md`, `types/` |
| 3. 環境掃描 | orchestrator | 已驗證的開發環境 |
| 4. 後端開發 | @backend-dev | `server/api/`, `prisma/` |
| 5. 前端開發 | @frontend-dev | `app/pages/`, `app/components/` |
| 6. 測試 | @tester | `tests/` |
| 7. 審查 | @reviewer | 審查報告 |
| 8. 交付 | orchestrator | 最終驗證 |

## Agent 調用語法

OpenCode 使用 `@agent-name` 語法調用 subagent：

```
# 調用 architect agent
@architect 為購物車功能設計系統架構

# 調用 backend-dev agent
@backend-dev 實作購物車的後端 API

# 調用 frontend-dev agent
@frontend-dev 實作購物車的前端頁面
```

## 技術棧

- **框架**: Nuxt 3.14+ / Vue 3.5+
- **語言**: TypeScript 5.x (strict mode)
- **樣式**: Tailwind CSS 4.x (@tailwindcss/vite)
- **資料庫**: Prisma 6.x ORM + SQLite
- **驗證**: Zod 3.x
- **測試**: Vitest + @nuxt/test-utils

## 配置說明

### opencode.json

```json
{
  "model": "anthropic/claude-sonnet-4",
  "instructions": ["AGENTS.md", ".opencode/skills/workflow-playbook/SKILL.md"],
  "permission": {
    "bash": { "npm *": "allow", "rm -rf *": "deny" }
  },
  "agent": {
    "orchestrator": { "tools": { "write": true, "bash": true } },
    "reviewer": { "tools": { "write": false, "bash": false } }
  }
}
```

### AGENTS.md

專案指引檔案，定義：
- 技術棧與版本
- 開發規範
- Path Alias 對照
- API 回應格式
- SSR 安全規則

## 與 GitHub Copilot 整合

此模板可搭配 VS Code 的多 Agent 功能使用：

1. 安裝 OpenCode VS Code 擴展
2. 在 VS Code 中啟用 Claude Agent
3. 使用 Agent Sessions 視圖管理多個 agent

## 授權

MIT License
