# pairwise-microfrontend-isolation

## 领域

应用开发

## 主题

微前端子应用隔离

## 说明

样式按作用域、路由按前缀、卸载按清理。

## 目录

- `web/__init__.py`
- `web/microfe.py`：15 个待实现函数，当前全部抛出 `NotImplementedError`
- `tests/test_microfe.py`：15 个参数化用例
- `conftest.py`：把仓库根目录加入 `sys.path`

## 运行

```bash
python -m pytest -q
```

初始状态：15 个用例全部失败。
