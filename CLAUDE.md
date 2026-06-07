# ccrl71477001 - Coding Task

修复 `TaskTable.tsx` 中任务筛选功能的bug：目前筛选下拉框（状态/优先级）切换时，表格内容会立即变化，但未重置已输入的搜索关键词，导致筛选和搜索组合使用时出现数据不一致（比如搜索"bug"后切换状态，结果仍包含旧关键词）。另外，当筛选结果为空时，表格区域直接显示空白，没有友好的空状态提示。请修复这两个问题，确保筛选和搜索独立且正确联动，并补充空状态UI。

## Requirements
- Language: TypeScript
- Type: 外部前端bug修复
- Please implement a complete solution in the appropriate files
- Create files in the src/ directory
- Make sure the code is runnable