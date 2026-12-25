# 初始化文件清单

两份文件内容不同，均按原路径保留。以下为首次纳入管理时的 SHA-256。

| 路径 | 角色 | 校验值 |
|---|---|---|
| 仿真/AM信号源_射频放大.ms14 | 当前参考基线，待验证 | 58BDE2D1AF538E7E3F3BA190F0F085A36A9340C69B39E01FFFD056C63F5AFC49 |
| AM信号源_射频放大.ms14 | 独立版本，保留供对照 | 0E7A020C6D384839DC416ACF1453E023A4E40EE292FB3C1D8EAA4218B81D3D9A |

Multisim 自动生成的 Security copy 留在本地。

原始工程只在本地留存。公开版位于 04_仿真/01_RF_LNA，RF_LNA_Baseline 对应仿真目录版本，RF_LNA_Alternate 对应根目录版本。公开版替换了路径中的用户标识和临时目录名，已做解压和 XML 检查，尚未在 Multisim 中运行。
