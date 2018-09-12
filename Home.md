记录在老式CPU上无法运行tensorflow的问题

环境：cpu酷睿2 windows10系统

基于anaconda安装tensorflow时，出现报错“Failed to load the native TensorFlow runtime.”

查询问题后发现，问题源于1.5版本以后的tensorflow需要cpu支持AVX，参考链接“https://github.com/tensorflow/tensorflow/issues/18503”

解决办法：安装低版本tensorflow ： pip install tensorflow-gpu==1.1.0，根据需要取舍gpu字样

低版本运行无问题