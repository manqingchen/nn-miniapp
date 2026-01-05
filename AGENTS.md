<INSTRUCTIONS>

# 项目：情侣私房菜菜单 & 下单 微信小程序

本项目目标：把“女朋友给我做的饭”以菜单形式展示，并支持“下单 → 女朋友在小程序端收到订单并处理”的闭环。

## 1) 产品范围（必须支持）

- 菜单展示：按分类/标签展示菜品，支持菜品详情（图、简介、口味/忌口提示、可选备注）。
- 菜单排期：支持“今日菜单/每周菜单”配置与展示（从菜品库挑选加入某日/某周）。
- 下单流程：优先从“今日菜单”选择菜品（数量）→ 备注 → 提交订单 → 生成订单号 → 订单状态流转；若女朋友未配置今日菜单，则我可从“全量可售菜品”中挑选下单。
- 接单端（女朋友）：查看新订单、更新状态（已接单/制作中/已完成/已取消）、可查看历史订单。
- 消息通知：必须使用订阅消息完成通知闭环（下单通知女朋友；状态变化通知我）。

## 2) 推荐技术路线（默认采用）

- 后端采用 **Supabase**：Postgres（表结构）+ Storage（菜品图片）+ Edge Functions（鉴权/下单/接单/通知）+ Realtime（可选，用于管理员端新订单实时更新）。
- 身份：小程序端通过 `wx.login` 拿到 `code`；由 Supabase Edge Function 调用微信接口换取 `openid`（以及 `session_key`），并在后端创建/更新 `users` 记录。
- 数据访问：默认 **不让小程序端直连数据库**；统一走 Edge Functions（使用 service role 访问 DB，并在函数内做权限校验）。
- 权限：仅两人使用；`users.role` 区分 `admin`（女朋友）与 `user`（我）；只有 `admin` 可以管理菜品、修改订单状态；`user` 只能下单与查看自己的订单。

## 3) 页面与路由（建议）

- `pages/menu/index`：菜单列表（分类/搜索/筛选）。
- `pages/dish/detail`：菜品详情（数量、备注入口）。
- `pages/order/confirm`：确认下单（地址/时间可选，默认仅备注）。
- `pages/order/list`：我的订单（状态、详情）。
- `pages/admin/order`：接单端订单列表（新订单置顶、状态筛选）。
- `pages/admin/menu`：菜品管理（新增/编辑/上下架）。

## 4) 数据模型（Supabase Postgres 表）

### `users`
- `_id`
- `openid`：唯一
- `role`：`user | admin`
- `nickname`、`avatarUrl`
- `createdAt`、`updatedAt`

### `dishes`
- `_id`
- `name`
- `desc`
- `images`：`string[]`
- `tags`：`string[]`（如：微辣/不吃葱）
- `category`：如“家常/汤/主食”
- `available`：是否上架
- `sort`：排序权重
- `createdAt`、`updatedAt`

### `menu_plans`
- `_id`
- `type`：`daily | weekly`
- `date`：当 `daily` 时必填（YYYY-MM-DD）
- `weekStart`：当 `weekly` 时必填（该周周一 YYYY-MM-DD）
- `dishIds`：`string[]`（从 `dishes` 选择）
- `note`：可选（如“本周想吃清淡点”）
- `createdAt`、`updatedAt`

### `orders`
- `_id`
- `orderNo`：展示用编号
- `buyerOpenid`
- `items`：`{ dishId, name, count, image }[]`（下单快照，避免菜品改名影响历史）
- `note`：备注
- `status`：`pending | accepted | cooking | done | canceled | rejected`
- `rejectReason`：可选（仅 `rejected`）
- `cancelReason`：可选（仅 `canceled`）
- `statusHistory`：`{ status, at }[]`
- `createdAt`、`updatedAt`

## 5) 订单状态规则（必须遵守）

- 用户提交创建订单：`pending`
- 女朋友接单：`accepted`
- 制作开始：`cooking`
- 完成：`done`
- 取消：我仅可在女朋友未确认前（`pending`）取消为 `canceled`（可选原因）；一旦 `accepted` 后不允许取消
- 拒单：仅女朋友可对 `pending` 执行 `rejected`（可填写原因）
- 所有状态变更必须写入 `statusHistory`

## 6) 通知策略（必须做“能收到”）

- 仅采用：订阅消息（两端都必须能收到；模板 ID 由项目配置提供）。
  - 我下单后：由 Supabase Edge Function 调用微信“订阅消息发送”接口，给女朋友发送“新订单提醒”
  - 女朋友变更状态（接单/制作中/完成/拒单）后：由 Edge Function 给我发送“订单状态更新”
  - 我取消订单（`pending`）后：由 Edge Function 给女朋友发送“订单已取消”提醒
- 备注：不做“兜底方案”作为验收通过条件，但页面仍需支持手动刷新以防网络异常。

## 7) 代码与工程规范（必须遵守）

1. 本项目不做多语言：界面文案统一使用中文，不需要 i18n key，也不需要生成语言包 json 文件。
2. 完成任务之后如果我没有要求，不需要输出文档说明。
3. 尽量保证每个组件不超过 200 行（拆分为子组件/ hooks / 工具函数）。
4. 外部组件样式：只能在使用位置通过 `className`/`custom-class` 等方式控制，不直接修改外部组件源码。
5. 注释请使用中文进行书写。
6. 样式使用 scss 文件进行书写。
7. 本项目为微信小程序端，不需要考虑 h5/pc 双端样式兜底与冲突问题。
8. 需要用到 ts 类型：如果是新页面，在当前组件或页面根节点创建 `type.d.ts`，直接书写类型，供项目全局使用。
9. 组件导出不要使用默认导出，使用具名导出：`export function Xxx()`。
10. `components` 下的组件应当有自己的文件夹。
11. 任何情况下都需要使用中文回复。

## 8) 目录结构建议（可按实际框架微调）

- `miniprogram/`（原生小程序）或 `src/`（uni-app/taro）
  - `pages/`
  - `components/`
    - `DishCard/`
    - `OrderStatusTag/`
  - `services/`（云函数/接口封装）
  - `utils/`（时间、编号、校验等）
  - `styles/`（全局变量与 mixin）
  - `locales/`（不需要，本项目不做多语言）

## 9) 开发与验收清单（交付时自检）

- 菜单页可正常加载并展示图片/分类。
- 下单后订单写入数据库；我的订单可查看详情与状态。
- 管理员端能看到新订单并能改状态；状态变更有历史记录。
- 下单后女朋友能收到提醒（订阅消息或应用内实时/刷新兜底至少一条生效）。
- 组件 <200 行、scss、无默认导出、多语言 key 与 json 同步。

</INSTRUCTIONS>
