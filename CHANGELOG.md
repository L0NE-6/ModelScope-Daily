# 更新日志

## v1.1.0（2026-12-29）

- 任务中心补全：按 `/openapi/v1/magicubes/earn/rules` 的剩余次数自动完成 `interaction_like`（最多 10 次/日）、`interaction_comment`、`infocomplement_profile_experience`、`infocomplement_profile_banner`，并汇总任务魔粒。
- 任务中心可通过 `MODELSCOPE_TASKS=0` 关闭；点赞/评论间隔由 `MODELSCOPE_TASK_DELAY_MS` 控制。
- 需人工/外部条件的任务（邮箱验证码、绑定阿里云、邀请注册、影响力、AIGC 发布）跳过并记录原因。
- 新增离线测试覆盖任务中心规则解析、执行与跳过逻辑。

## v1.0.2（2026-10-27）

- 修复：HTTP `401` 与 `403` 分开判定。`401` 表示令牌失效或站点不匹配；`403` 是魔搭风控拦截，不再被当成登录失效。
- 修复：余额接口缺少 `data` 或 `available_balance` 时直接报错，不再静默返回 0；没有 ModelScope 响应信封（代理错误页、空响应等）也按失败处理。
- 保留：`/openapi/v1/magicubes/transactions` 的国内站到账回读、北京时间自然日筛选和 `daily_active / aliyun_bindlogin` 汇总逻辑不变。
- 测试：新增 7 项离线回归测试，覆盖 401、403、缺少 data、非信封响应、非对象 JSON、合法 0 余额和账单读取；共 11 项测试全部通过。
- 说明：本轮未使用真实账号，未发送真实签到请求。

## v1.0.1（2026-10-23）

- 国内站新增魔粒账单到账回读：不再把 `login/info` 返回账号身份直接当作签到成功。
- 按北京时间自然日筛选 `type=EARN` 且 `rule_key=daily_active / aliyun_bindlogin` 的账单记录，汇总实际到账魔粒。
- 初次回读为空时默认等待 2 秒再查一次，兼容账单异步写入；可用 `MODELSCOPE_VERIFY_DELAY` 调整。
- 国内站未查到到账记录时明确标记“未确认”，不再计为签到成功；国际站没有账单协议，保持登录触发口径。
- 新增 4 项离线测试，覆盖账单筛选、CN 到账确认、CN 无到账和 INTL 兼容。

## v1.0.0（2026-10-20）

- 新增 ModelScope 国内版与国际版每日签到。
- 新增账号身份、魔粒余额与今日调用次数回读。
- 新增多账号、代理和多通道推送。
- 兼容大小写两套上游响应信封。
