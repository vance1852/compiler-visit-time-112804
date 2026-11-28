# 联票到访时段的民用时钟编译与双端兑现

examples/source.txt 是场地方提交的演练源码。examples/scenario.json 保存合成场景、设备回执及交接记录。引用均指本地虚构地点和对象。

## 资料约定

clock 表只用于演练，offset 以分钟计。当地日期是否关闭由站点日历给出，遗漏比赛结束值表示尚未确认。夜场可跨当地日，终端 horizon_days 从装载时站时钟起算。visits 中 accepted 来源于机器的实际承诺，released 表示该终端已确认退出。

## 检查交接

使用 Python 3.11 或更新版本，依赖为标准库。根目录执行 `python3 -m unittest -v` 检查输入及字节指纹。运行 `python3 bundle.py` 查看资料清单和源行数，运行 `python3 bundle.py --source` 查看原文。可以传入同结构的目录。manifest.json 保存源码与场景的字节指纹。
