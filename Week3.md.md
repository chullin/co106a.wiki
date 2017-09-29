脈衝電路 : http://ccckmit.wikidot.com/dl:ptd (陳鐘誠的網站)
每個電路都有很多作法，但要考慮閘延遲的問題。

* 半加器(Half adder)真值表
```
  a   b     C   S

  0   0     0   0

  0   1     0   1

  1   0     0   1

  1   1     1   0

sum = a XOR b

carry = ab
```

* 全加器(Full adder)真值表
```
  a   b   c     C   S

  0   0   0     0   0

  0   0   1     0   1

  0   1   0     0   1

  0   1   1     1   0

  1   0   0     0   1

  1   0   1     1   0

  1   1   0     1   0

  1   1   1     1   1

sum = a XOR b XOR c

carry = ab + ac + bc
```