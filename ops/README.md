# 算子与 Kernel 加速

每个算子一个子目录：

```
ops/
└── flash-attention-variant/
    ├── README.md
    ├── design.md
    └── refs/          # 仅小文件；大代码可链到子 module
```

新算子请从 `templates/operator-dev.md` 复制起步。
