Welcome to the python_learn wiki!

在.py文件中，写明#coding:utf-8后，在cmd输出对象时，可能还是会输出成ASSIC码。

1. str类型的数据，输出时中文显示正常。无需特殊处理。
2. list类型的数据，输出时中文显示未ASSIC码，需要处理。有两种处理方法：
* import uniout
  1. download https://pypi.python.org/packages/source/u/uniout/uniout-0.3.7.tar.gz
  2. 解压出一个目录：uniout-0.3.7
  3. cmd下进入这个目录，然后pip setup.py install
  4. 装成功后，在.py文件中，import uniout，然后正常输出即可
* 使用decode('string_escape')
  1. 原语句：`print list`
  2. 新语句：`print str(list).decode('string_escape')`
