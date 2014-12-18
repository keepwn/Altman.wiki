1. Q: 在kali\ubuntu下运行程序的时候报如下错误：

  ``` C#
Unhandled Exception:
System.IO.FileNotFoundException: Could not load file or assembly 'Altman, Version=3.0.0.37363, Culture=neutral, PublicKeyToken=null' or one of its dependencies.
File name: 'Altman, Version=3.0.0.37363, Culture=neutral, PublicKeyToken=null'
[ERROR] FATAL UNHANDLED EXCEPTION: System.IO.FileNotFoundException: Could not load file or assembly 'Altman, Version=3.0.0.37363, Culture=neutral, PublicKeyToken=null' or one of its dependencies.
File name: 'Altman, Version=3.0.0.37363, Culture=neutral, PublicKeyToken=null'
  ```
  A: 这似乎是mono的一个bug，原因是找不到指定目录下的dll文件。将Bin目录下的`Altman.*.dll`和`Eto.*.dll`剪切到程序根目录就ok了。