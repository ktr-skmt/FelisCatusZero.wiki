# Overall Pipeline
<a href="https://github.com/ktr-skmt/FelisCatusZero/blob/master/tutorial/image/pipeline.png?raw=true" target="_blank"><img src="https://github.com/ktr-skmt/FelisCatusZero/blob/master/tutorial/image/pipeline.png?raw=true"/></a>
# Algorithm
TBA

# UIMA Collection Processing Engine
What is UIMA Collection Processing Engine (CPE)?  
[[https://uima.apache.org/d/uimaj-2.8.1/tutorials_and_users_guides.html#ugr.tug.cpe]]
## CPE Descriptor
[[cpeDescriptor.xml|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/resources/desc/cpe/cpeDescriptor.xml]]  
[[cpeFromIntermediatePointDescriptor.xml|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/resources/desc/cpe/cpeFromIntermediatePointDescriptor.xml]]
## CPE Runner
* Receives options from command line arguments.
* Switches the two Collection Readers through switching the two CPE descriptors.
* Changes the Analysis Engines and the CAS Consumers through the four Flow Controllers.
* Prints the execution times for each UIMA Component and the end-to-end pipeline by StatusCallbackListener.

[[CPERunner.scala|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/scala/uima/cpe/CPERunner.scala]]  
[[CPERunnerOption.scala|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/scala/uima/cpe/CPERunnerOption.scala]]


# UIMA Flow Controller
What is UIMA Flow Controller?  
[[https://uima.apache.org/d/uimaj-2.8.1/tutorials_and_users_guides.html#ugr.tug.fc]]
## Flow Controller Descriptor
aaeDescriptor flow controller descriptor  
[[flowControllerDescriptor.xml|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/resources/desc/fc/flowControllerDescriptor.xml]]

questionAnalyzerAAEDescriptor flow controller descriptor  
[[questionAnalyzerFlowControllerDescriptor.xml|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/resources/desc/fc/questionAnalyzerFlowControllerDescriptor.xml]]

informationRetrieverAAEDescriptor flow controller descriptor  
[[informationRetrieverFlowControllerDescriptor.xml|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/resources/desc/fc/informationRetrieverFlowControllerDescriptor.xml]]

essayGeneratorAAEDescriptor flow controller descriptor  
[[essayGeneratorFlowControllerDescriptor.xml|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/resources/desc/fc/essayGeneratorFlowControllerDescriptor.xml]]

## Flow Controller
aaeDescriptor flow controller  
[[FlowController.scala|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/scala/uima/fc/FlowController.scala]]

questionAnalyzerAAEDescriptor flow controller  
[[QuestionAnalyzerFlowController.scala|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/scala/uima/fc/QuestionAnalyzerFlowController.scala]]

informationRetrieverAAEDescriptor flow controller  
[[InformationRetrieverFlowController.scala|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/scala/uima/fc/InformationRetrieverFlowController.scala]]

essayGeneratorAAEDescriptor flow controller  
[[EssayGeneratorFlowController.scala|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/scala/uima/fc/EssayGeneratorFlowController.scala]]