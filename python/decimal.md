# Python：decimal，钱不要用 float 算

```python
from decimal import Decimal, ROUND_HALF_UP

print(0.1 + 0.2)                        # 0.30000000000000004
print(Decimal("0.1") + Decimal("0.2"))  # 0.3

price = Decimal("19.99")
tax = (price * Decimal("0.13")).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
print(tax)  # 2.60
```

- 构造时传字符串 `Decimal("0.1")`，传 float 会把二进制误差一起带进来。
- `quantize` 控制保留位数和舍入方式，财务常用 `ROUND_HALF_UP`（四舍五入）。
- Decimal 运算比 float 慢，普通科学计算没必要，金额/费率才值得。
