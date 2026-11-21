# 文档协作说明

## daily 目录组织约定

### docs/sdd/daily

docs/sdd/daily 下的开发计划按照日期目录划分并不需要完全按照真实日期进行开发，仅仅是将日期作为拆分任务的一个方式一个编号，比如 docs/sdd/daily/2026-12-05 表示 "第 12-05 编号" 的任务，但是当需要完成当日工作总结或者临时生成了工作测试文件时，需要按照日期整理生成的素材和文档时，依然要按照日期编号放入对应当日的文件夹内。该协作方式解决了，计划和实际执行不一定同步的问题。

### docs/daily

注意 docs/daily 和 docs/sdd/daily 含义并不相同，前者以日常维护任务为主，比如每日BUG修复。后者围绕 SDD驱动的需求为主，比如 docs/sdd/ai-translation-standalone-toolkit 是AI翻译的主线任务，围绕这个主线任务进行每日开发放在 docs/sdd/daily 目录下。