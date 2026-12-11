# pto-filepin

将指定文件一次性复制到 Linux 内存盘，供同机进程直接读取。命令退出、工具崩溃或升级后，已发布的数据仍在原路径。无需后台服务。关机和卸载挂载点会丢失内存副本。

## 使用

```bash
pto-filepin pin model-a /data/disk2/model-a
pto-filepin list
pto-filepin release model-a
```

`pin` 成功时输出可传给 vLLM 的模型目录。指定整个目录会保留其内部结构，包括索引和模型配置。也可指定多个文件或带引号的通配符，例如 `pto-filepin pin shards '/data/disk2/model-a/*.safetensors'`；单独选择的文件按文件名发布。同名目标冲突会报错。文件软链接使用链接名，复制其目标内容。目录树中的目录软链接需显式选择。源文件可以位于调用者有读权限的任何目录，复制期间应保持稳定。

共享模式下，同一主机上的用户共用组名空间。任何用户都可以读取、列出和释放其他用户发布的组。已发布组不会被覆盖。更新模型时可用新组名，加载方切换路径后再释放旧组。复制中断的临时目录不会出现在列表；重新提交同名组或执行 `release` 可清除残留。共享组的发布和释放串行执行。空间不足时新申请失败，已有组继续可用。`list` 返回容量上限、已用和可用空间，以及可见组的大小和路径。用量包含同一文件系统中所有文件，包括已解除路径但仍被读取进程打开的文件。

## 部署

要求 Linux、Python 3.7+、util-linux 的 `findmnt` 和启用 POSIX ACL 的 tmpfs，多用户访问还需要 `setfacl` 和 sudo。正式程序默认安装在 `/home/pypto-tools/pto-filepin/app/`，公开入口是 `/usr/local/bin/pto-filepin`。同级有 `config/`、`state/`、`logs/`、`tmp/`。安装和升级都用 `sudo ./install.sh`。安装本身只放置文件，活动数据始终保存在独立挂载中。

管理员在主机上准备一次带容量上限的内存盘。以下 32 GiB 仅为示例，新建挂载前应确认目标路径未被占用。root 持有挂载目录及其上级目录，其他用户不能修改这些目录。正式部署的程序和配置也只允许管理员写入。

```bash
sudo install -d -m 0755 /mnt/pto-cache
sudo mount -t tmpfs -o size=32G,noswap,nodev,nosuid,noexec,mode=0755 tmpfs /mnt/pto-cache
findmnt -T /mnt/pto-cache -o FSTYPE,OPTIONS
```

工具核实文件系统为 `tmpfs,noswap`。内核需要支持该选项，普通用户命名空间不足以创建这种挂载。容量是按需使用的上限。管理员可在线扩容，例如 `sudo mount -o remount,size=64G,noswap,nodev,nosuid,noexec /mnt/pto-cache`。同一挂载上的文件路径保持有效。安装器不会修改 fstab、sudoers 或系统 swap 设置。

`config/filepin.json` 的 `cache_root` 指定内存盘目录，`groups` 可保存常用选择。例如：

```json
{
  "cache_root": "/mnt/pto-cache",
  "access": "shared",
  "groups": {"model-a": ["/data/disk2/model-a"]}
}
```

随后只需 `pto-filepin pin model-a`。建议配置使用绝对源路径；命令行相对路径以调用时工作目录为准。

新安装的配置使用 `"access": "shared"`，发布路径为 `<cache_root>/shared/<组名>/`。用户显式选择并发布的副本对本机账号公开。旧配置缺省 `access` 时沿用私有模式；切换模式只改变新命令使用的命名空间，原有私有数据仍可按原路径访问。私有模式可通过 `"access": "private"` 选择。

用户直接运行 `pto-filepin`。查询和读取走普通文件权限。管理员可单独启用所有本机账号的发布和释放权限。以下规则文件适用于默认安装路径，授权范围限于正式程序的 `pin`、`release` 两个子命令。程序始终按调用者权限打开源文件。

```bash
sudo visudo -cf config/pto-filepin.sudoers
sudo install -o root -g root -m 0440 config/pto-filepin.sudoers /etc/sudoers.d/pto-filepin
```

## 验证

```bash
python3 -m unittest discover -s tests -v
```

测试使用独立的临时数据，覆盖退出后读取、异常回收、容量、同名竞争、升级保留配置，以及挂载检查。内存盘集成测试的运行方式见 `tests/smoke.sh`。测试数据不代表实际模型加载速度。
