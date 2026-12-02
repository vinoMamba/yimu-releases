# yimu-releases

[一目 Yimu](https://yimu.vino.build) 的发布仓库，只放发布产物（安装包、自动更新清单、校验文件）。

- **官网 / 下载**：https://yimu.vino.build
- **全部版本**：https://github.com/vinoMamba/yimu-releases/releases

安装包由私有源码仓库按版本 tag 触发本仓库的 workflow 自动构建，应用内的自动更新也从这里的 Release 读取。安装包未做代码签名，首次打开被 Gatekeeper / SmartScreen 拦截时的放行方法见 Release 说明。

二进制按"保留所有权利"发布，不随附源码。
