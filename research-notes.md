# Packing one hundred six-subsets with pairwise intersection at most one

[MathOverflow 原题](https://mathoverflow.net/questions/349545/packings-with-block-size-equal-to-6) · [题库](https://lefttosolve.com/p/mo-349545) · [Brouwer 常重编码表](https://aeb.win.tue.nl/codes/Andw.html) · [58 点种子](https://aeb.win.tue.nl/codes/cwc/d10/a58.10.6.99H)

一个点至多属于 $\lfloor(v-1)/5\rfloor$ 个六元块。若 $v\le55$，则最多有 $\lfloor55\cdot10/6\rfloor=91$ 块。已知 59 点可放 100 块，因此最小点数在 56 到 59 之间。查到的表在 56、57、58 点上分别给出 93、96、99 块的下界。

## 在 56 点上需要什么结构

若 56 点上放 100 块，记每点的缺额为 $d_x=11-r_x$，其中 $r_x$ 是点的重复次数，则 $\sum d_x=16$，未覆盖点对组成的图在 $x$ 处度数为 $5d_x$。正缺额点至多 16 个。若有 $d_x\ge3$，正缺额点数至多 14，却需要至少 16 点容纳其邻边，矛盾。因此正缺额只能是 1 或 2。缺额为 2 的点若有 $t$ 个，正缺额点数为 $16-t$，须至少 11，故 $t\le5$。若能放 101 块，总缺额只有 10，正缺额全为 1，未覆盖图是在 10 个点上的五正则图。

## 一项有限排除

从 Brouwer 的 58 点 99 块公开构造出发，保持其余旧块时，删除至多 5 个旧块，无法换入相同数量或更多的全新块。该结果只适用于给定种子的这个邻域。最优点数以及 58 点是否能够放 100 块仍未确定。

每个可能的新六元块对应于与它至少共享两个点的全体旧块。称这个集合为它的冲突集。要只删至多五个旧块，新块们的冲突集并集必须包含于这些被删的块。反过来，多删而未发生冲突的旧块总能放回。程序枚举全部 $\binom{58}{6}$ 个六元块（通过单调剪枝剔除已有六个冲突的前缀），再对冲突集的所有可能并集穷尽检验。最后选取的新六元块之间也须两两最多交一点。

| 并集大小 | 单个冲突集的不同取值数 | 所有可能并集数 | 含至少同等数量候选的并集 | 可保持块数的交换 |
|---|---:|---:|---:|---:|
| 0、1、2 | 0 | 0 | 0 | 无非空交换 |
| 3 | 72 | 72 | 0 | 0 |
| 4 | 3,864 | 3,864 | 12 | 0 |
| 5 | 24,102 | 32,886 | 864 | 0 |

`fetch_seed.py` 复核原始 99 个十六进制编码和其全部 4,851 个点对交集条件。`trades.c` 用 64 位掩码枚举新块。`exhaust_trades.py` 在有限域大小不超过五时验证上述表格。在 Windows 上使用工具链自带的 clang 与 lld，可以执行

```powershell
..\lean-4.33.1-windows\bin\clang.exe --target=x86_64-pc-windows-msvc -O3 -mpopcnt -ffreestanding -fno-stack-protector -c trades.c -o trades.obj
..\lean-4.33.1-windows\bin\lld.exe -flavor link /dll /noentry /out:trades.dll trades.obj
python fetch_seed.py
python exhaust_trades.py
```
