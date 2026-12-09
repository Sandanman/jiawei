# CODE_STYLE.md · admin 管理后台

> 来源：扫描 `admin/src`（56 个文件）+ `tsconfig.json` 实测推断，非人工约定。
> admin 目录内**没有**独立的 ESLint / Prettier / EditorConfig 配置文件；格式化由**仓库根** `.prettierrc` 与 `.editorconfig` 向上继承生效（`semi:false` / `singleQuote:true` / `tabWidth:4` / `printWidth:120` / `trailingComma:"none"`）。本文件记录实际代码风格，以及它与根配置对齐或冲突之处。
> **没有 lint 工具链**：admin 未接入 ESLint，不要假设 `npm run lint` 存在。

---

## 一、格式化

| 规则项 | 实测值 | 依据 |
|---|---|---|
| 缩进 | **4 空格** | 4 空格缩进行 867 处，2 空格 0 处 |
| 引号（TS/TSX） | **单引号** | `from '` 215 处，`from "` 0 处 |
| 分号 | **不使用** | 行尾 `;` 0 处 |
| 尾随逗号 | **不使用** | 多行对象/数组末项不带逗号 |
| 字符串拼接 | 模板字符串 | 带变量的字符串统一用反引号 |
| JSX 属性 | 双引号 | JSX 内取值一律 `"` |
| 行宽 | **120** | 仓库根 `.prettierrc` 的 `printWidth: 120`，超长行折行后缩进 +4 |

```ts
// ✅
const MAX_PAGE_SIZE = 100
const label = `共 ${total} 条`

// ❌
const label = '共 ' + total + ' 条';
```

---

## 二、命名

| 对象 | 规则 | 示例 |
|---|---|---|
| 目录 | kebab-case | `components/danger-confirm/` |
| 组件文件 | kebab-case，目录内固定 `index.tsx` | `components/status-tag/index.tsx` |
| 非组件文件 | kebab-case | `hooks/use-table-query.ts`、`utils/constants.ts` |
| 组件名 | PascalCase | `StatusTag`、`PageContainer` |
| 函数 / 变量 | camelCase | `handleSearch`、`isLoading` |
| 常量 | UPPER_SNAKE_CASE | `TAG_COLORS`、`DISH_PUBLISH` |
| 类型 / 接口 | PascalCase | `StatusTagProps`、`TableQueryResult` |
| Props 接口 | `XxxProps` | `DangerConfirmProps` |
| CSS 类名 | kebab-case | `.reason-input` |
| CSS Modules 文件名 | `index.module.scss` | 与组件同级 |

页面按业务模块分目录，列表与详情分文件：

```
pages/<模块>/list.tsx
pages/<模块>/detail.tsx
pages/<模块>/<动作>-modal.tsx       # 如 users/reset-password-modal.tsx
```

---

## 三、TypeScript

`tsconfig.json` 已开启的强约束，写代码时不能绕过：

- `strict: true`
- `noUnusedLocals` / `noUnusedParameters` —— 未使用的变量和参数会直接编译失败
- `noFallthroughCasesInSwitch`
- `jsx: "react-jsx"` —— 不写 `import React`
- `moduleResolution: "bundler"`

类型书写约定：

- 类型导入统一 `import type { ... } from '...'`（实测 39 处），避免把类型带进运行时
- `interface` 用于对象结构（Props、服务返回结构）；`type` 用于联合类型与别名
- 泛型内部兜底可用 `Record<string, any>`（见 `use-table-query`），对外暴露的 API 用具体类型
- 联合类型直接内联字面量：`type StatusType = 'family' | 'user' | 'dishPublish' | 'order' | 'reward'`

---

## 四、React 约定

- 组件统一 `export default function Component(props: XxxProps)`，不用箭头函数 + `const`
- Props 用 `interface XxxProps`，定义在组件文件内、紧跟 import 之后
- 解构入参：`function StatusTag({ type, value }: StatusTagProps)`
- 自定义 hook 命名 `useXxx`，文件 `use-xxx.ts`，返回具名对象而非数组
- 异步副作用显式丢弃 Promise：`void load()`
- 并发竞态用自增序号守卫，不依赖 `AbortController`：

```ts
const seq = ++seqRef.current
const result = await fetcherRef.current(params)
if (seq !== seqRef.current) return
```

- 列表页统一走 `useTableQuery`，不要在页面里重写筛选 + 分页 + 请求逻辑
- Context 只放跨页面共享态（登录态），页面内状态用 `useState`

---

## 五、样式

- 一律 CSS Modules：一组件一份 `index.module.scss`，`import styles from './index.module.scss'`
- 只在 `src/styles/global.scss` 写全局样式（reset、body、字体）
- **颜色、圆角、间距禁止写死**，只能取 `theme/tokens.ts` 或 CSS 变量 `--admin-*`
- SCSS 同样 4 空格缩进、类名 kebab-case
- 主色 `#ff6b35` 与小程序端保持一致，由 `theme/tokens.ts` 单一来源下发

```scss
.reason-input {
    padding: var(--admin-space-md);
    border-radius: var(--admin-radius-sm);
    color: var(--admin-text);
}
```

---

## 六、导入

顺序固定：

1. 第三方包（`react` / `antd` / `axios` / `dayjs` / `react-router-dom`）
2. 项目内部模块（相对路径）
3. 类型导入（`import type`）

多成员导入跨行时：

```ts
import {
    DISH_PUBLISH,
    FAMILY_STATUS,
    ORDER_STATUS
} from '../../utils/constants'
```

> **注意**：`tsconfig.json` 声明了 `paths: { "@/*": ["./src/*"] }`，但现存代码 **0 处使用**，全部走相对路径。新增代码沿用相对路径，避免两套导入方式并存。

---

## 七、注释

- 模块头与导出函数用 JSDoc 块注释，一句话说清职责（实测 71 处）
- **中文注释**
- 只在"为什么这么做"不显然的地方写行内注释，不复述代码

```ts
/**
 * 列表页通用查询状态：筛选条件 + 分页 + 请求
 * fetcher 与初始筛选放在 ref 中，调用方无需 useCallback 也不会触发重复请求
 */
```

---

## 八、工程约束

- 无 lint 工具链：**不要假设 `npm run lint` 存在**（admin 未接入 ESLint）
- 格式化继承仓库根 `.prettierrc` / `.editorconfig`，不在 admin 内另建配置
- **已知冲突**：`.editorconfig` 声明 `[*.scss] indent_size = 2`，但 admin 现存 SCSS 实际使用 4 空格缩进。生成新样式时以 **4 空格**为准（与 `admin/CLAUDE.md` 一致），并建议后续修正 `.editorconfig` 的 scss 段
- 验证入口：`npm run typecheck`（`tsc --noEmit`）与 `npm run build`（`tsc --noEmit && vite build`）
- 接口层统一在 `src/api/`，`http.ts` 拦截器负责业务错误提示与 401 跳转，页面不重复处理
- 高危操作一律用 `DangerConfirm`（展示影响范围 + 必填操作原因 4–200 字）
