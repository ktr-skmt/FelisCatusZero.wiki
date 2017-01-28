You can get the world history textbook dataset after you register as an NTCIR QA Lab participant and you send the agreement to NTCIR.  
[[http://research.nii.ac.jp/qalab/]]

* World history textbook in Japanese (distributed by QA Lab task in NTCIR)
 - 東京書籍株式会社・世界史A（平成２０年度発行）（世A・020）
 - 東京書籍株式会社・新選世界史B（平成１９年度発行）（世B・013）
 - 東京書籍株式会社・世界史B（平成１９年度発行）（世B・012）
 - 株式会社山川出版社・世界史B 詳説世界史 改訂版（平成２０年度発行）（世B・016）
* World history glossary in Japanese (non-distribution)
 - 株式会社山川出版社・世界史B用語集 改訂版（平成２０年度発行）

You can use the Wikipedia index data instead of the above dataset.  
[[http://warehouse.ntcir.nii.ac.jp/openaccess/qalab/11QALab-ja-wikipediadata.html]]  
To install the index data, you have to change the following configuration parameters of [[Config.scala|https://github.com/ktr-skmt/FelisCatusZero/blob/master/src/main/scala/util/Config.scala]].

* characterLevelIndriSegmentations
* wordLevelIndriSegmentations
* characterLevelIndriIndices
* wordLevelIndriIndices
* trecTextFormatData