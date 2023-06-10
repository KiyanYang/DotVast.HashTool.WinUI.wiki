# HashTool

使用侧栏查看软件功能、设置以及隐私声明等内容。

## 反馈和讨论

请使用 [Issues](https://github.com/KiyanYang/DotVast.HashTool.WinUI/issues) 来反馈错误和功能请求。注意，使用 Issues 时请依照模板填写。

对于一般问题请使用 [Discussions](https://github.com/KiyanYang/DotVast.HashTool.WinUI/discussions), 发布时选择适合的标签有助于问题的快速解决。

## Get-FileHash

如果仅仅只需要校验文件的 `MD5`、`SHA1`、`SHA256`、`SHA384`、`SHA512` 的哈希值，可以使用 Windows PowerShell 的 [Get-FileHash](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-5.1) 命令来计算文件哈希值。示例：

```ps1
Get-FileHash C:\Users\user1\Downloads\Contoso8_1_ENT.iso -Algorithm SHA384 | Format-List
```
