# awamwang scoop bucket

个人 Scoop bucket，收录自己开发的应用。

## 安装

```powershell
scoop bucket add awamwang https://github.com/awamwang/scoop-bucket
scoop install awamwang/a-file-manager
```

更新：

```powershell
scoop update
scoop update awamwang/a-file-manager
```

卸载：

```powershell
scoop uninstall awamwang/a-file-manager
```

## 收录

| Manifest | 应用 | 官网 |
| --- | --- | --- |
| `a-file-manager` | A File Manager —— 双栏文件管理器，工作现场持久化、虚拟文件系统、内置 AI 智能体接入 | https://software.awam.wang/a-file-manager/ |

## 说明

- 这些应用同时发布在 GitHub Releases，manifest 用 `checkver` + `autoupdate` 跟随 release，无需人工改版本号。
- 因为项目较新（未达 Scoop Extras 的 100 star 门槛），先放在自有 bucket；达到门槛后会另行提交到 Extras，届时这里的命令仍可用。
