# UML Diagram
<a href="https://github.com/ktr-skmt/FelisCatusZero/blob/master/tutorial/image/type_system.png?raw=true" target="_blank">
<img src="https://github.com/ktr-skmt/FelisCatusZero/blob/master/tutorial/image/type_system.png?raw=true"/>
</a>

# Type System Descriptor
[[typeSystem.xml|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/resources/desc/ts/typeSystem.xml]]

参考：UIMA Type System Descriptorとは  
[[https://uima.apache.org/d/uimaj-2.4.0/tutorials_and_users_guides.html#ugr.tug.aae.defining_types]]

# CAS Type
[[jeqa.types|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/java/jeqa/types]]

参考：UIMA CAS Typeとは  
[[https://uima.apache.org/d/uimaj-2.4.0/tutorials_and_users_guides.html#ugr.tug.aae.generating_jcas_sources]]

# JCasGen
Type System DescriptorからJavaのソースコードとしてCAS Typeを自動生成するプログラム  
[[JCasGen.scala|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/scala/util/JCasGen.scala]]

コマンドラインから実行する場合のオプション  
[[JCasGenOption.scala|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/scala/util/JCasGenOption.scala]]

参考： UIMA JCasGenとは  
[[https://uima.apache.org/d/uimaj-2.4.0/tutorials_and_users_guides.html#ugr.tug.aae.generating_jcas_sources]]
