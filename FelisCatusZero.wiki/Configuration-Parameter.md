本システムのconfiguration parameterは、reference.confで管理されており、Config.scalaを通して値にアクセスしています。
[[Ficus|https://github.com/iheartradio/ficus]]を使用して実装しております。
# Configuration Parameter API
[[Config.scala|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/scala/util/Config.scala]]

# Configuration Parameter File
[[reference.conf|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/resources/reference.conf]]

# UIMA Component Configuration Parameter
本システムは、基本的にはUIMA component configuration parameterは使用しておりません。本システムでは、UIMAにはpipeline管理を期待しており、UIMA componentの汎用性は期待していないからです。但し、UIMA componentとしての汎用性が期待されるであろう[[GzipXmiCollectionReader|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/scala/uima/cr/GzipXmiCollectionReader.scala]]と[[GzipXmiCasConsumer|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/scala/uima/cc/GzipXmiCasConsumer.scala]]にはUIMA component configuration parameterを使用しております。

参考：[[https://uima.apache.org/d/uimaj-2.4.0/tutorials_and_users_guides.html#ugr.tug.aae.configuration_parameters]]