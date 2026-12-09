# CODE_STYLE_PERSONAL.md · admin

> 个人代码习惯文档。
> **来源：复用 `fe/CODE_STYLE_PERSONAL.md`（个人习惯跨项目统一），补充 admin 的 React / antd 条目。**
> 根 `CLAUDE.md` 已声明个人风格为最高优先级，与项目规范冲突时以项目规范为准。

---

## τ 执行报告

```json
{
  "version": "1.2",
  "source": "pattern-reused",
  "reused_from": "fe/CODE_STYLE_PERSONAL.md",
  "tau": {
    "complexity": "light",
    "total_budget": 4000,
    "total_consumed": 600,
    "remaining": 3400,
    "folding_applied": false,
    "pattern_reused": true,
    "tau_saved": 2900,
    "folding_notes": [
      "个人习惯已在 fe 收集并确认，server 复用，admin 再次复用（K4 模式）",
      "仅新增 React / antd / CSS Modules 相关条目，未重新提问"
    ]
  },
  "quality": {
    "overall_score": 95,
    "consistency_score": 100,
    "consistency_note": "与 fe / server 的个人习惯表逐项一致"
  }
}
```

---

## 个人编码习惯（key points）

### 格式化规范

| 规则项 | 个人偏好 |
|--------|---------|
| **缩进** | 4 空格 |
| **引号（TS/JS）** | 单引号 |
| **引号（JSX 属性）** | 双引号 |
| **带变量字符串** | 模板字符串（反引号） |
| **分号** | 不需要 |
| **尾随逗号** | 不使用 |
| **行长度** | 无限制 |
| **大括号风格** | 同行（K&R） |

### 命名规范

| 命名对象 | 个人偏好 |
|---------|---------|
| **变量 / 函数** | camelCase（例：messageList, isLoading） |
| **常量** | UPPER_SNAKE_CASE（例：MAX_COUNT, API_URL） |
| **类型 / 接口** | PascalCase，Props 后缀 `Props` |
| **文件名** | kebab-case（例：use-table-query.ts, reset-password-modal.tsx） |
| **组件名** | PascalCase（例：StatusTag, DangerConfirm） |
| **CSS 类名** | kebab-case |
| **目录名** | kebab-case |

### TypeScript 偏好

| 规则项 | 个人偏好 |
|---------|---------|
| **strict 模式** | 看情况（按项目配置；admin 为 `true`） |
| **interface vs type** | 两者结合（对象结构用 interface，联合/别名用 type） |
| **any 使用** | 未明确限制，按项目规范；泛型兜底可用 `Record<string, any>` |
| **可选字段** | 按项目规范 |
| **类型导入** | 一律 `import type` |

### React / antd 偏好（admin 补充）

| 规则项 | 个人偏好 |
|---------|---------|
| **组件写法** | `export default function Component(props)`，不用 `const` + 箭头函数 |
| **Props 定义** | `interface XxxProps`，组件文件内定义 |
| **入参** | 直接解构：`({ type, value }: StatusTagProps)` |
| **状态管理** | 页面内 `useState`；跨页面共享态用 Context |
| **自定义 Hook** | `useXxx` 命名，文件 `use-xxx.ts`，返回具名对象 |
| **异步副作用** | `void promise` 显式丢弃；竞态用自增序号守卫 |
| **列表页** | 统一复用 `use-table-query`，不重复造 |
| **antd 用法** | 直接用 antd 组件，不二次封装基础控件；自定义封装只做业务编排 |
| **主题色** | 只取 `theme/tokens.ts` / `--admin-*` 变量，不写死色值 |
| **样式方案** | CSS Modules（`*.module.scss`），一组件一份 |

### 工程实践

| 规则项 | 个人偏好 |
|---------|---------|
| **async/await 错误处理** | 关键位置处理（不需要每处都 try-catch） |
| **日志方式** | `message.error` 由 `api/http.ts` 统一拦截，页面不重复 |
| **Git commit 格式** | 简短前缀（feat: / fix: / docs:） |
| **测试** | 未明确，按项目规范 |
| **路径导入** | 相对路径（admin 现存代码 0 处使用 `@/` 别名） |

---

## 规范示例

```tsx
import { Tag } from 'antd'
import {
    DISH_PUBLISH,
    FAMILY_STATUS
} from '../../utils/constants'
import type { StatusType } from './types'

interface StatusTagProps {
    type: StatusType
    value: number | string
}

// ✅ 常量用 UPPER_SNAKE_CASE，变量用 camelCase
const TAG_COLORS: Record<string, string> = {
    success: 'green',
    warning: 'orange'
}

/** ✅ 导出函数用 JSDoc 中文注释说明职责 */
export default function StatusTag({ type, value }: StatusTagProps) {
    // ✅ 带变量用模板字符串
    const seq = `tag-${type}-${value}`

    // ✅ 关键位置 try-catch
    const handleClick = async () => {
        try {
            await fetchDetail(seq)
        } catch {
            // ✅ 错误提示交给 http 拦截器
            return
        }
    }

    // ✅ JSX 属性用双引号，无分号
    return <Tag color={TAG_COLORS.success} onClick={handleClick}>{String(value)}</Tag>
}
```

---

**复用自 personal-code-habits-generator v1.2（fe 版）** | **admin 补充时间**：2026-12-08
**个人风格待补充**：如需重新确认偏好，运行 `/personal-code-habits-generator`
