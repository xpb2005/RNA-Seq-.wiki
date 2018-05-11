fastqc [-o output dir] [--(no)extract] [-f fastq|bam|sam] [-c contaminant file] seqfile1 .. seqfileN
# -o用来指定输出文件的所在目录，注意是不能自动新建目录的。输出的结果是.zip文件，默认自动解压缩，命令里加上--noextract则不解压缩。
# -f用来强制指定输入文件格式，默认会自动检测。
# -c用来指定一个contaminant文件，fastqc会把overrepresented sequences往这个contaminant文件里搜索。contaminant文件的格式是"Name\tSequences"，#开头的行是注释。加上 -q 会进入沉默模式，即不出现下面的提示：
# Started analysis of target.fq
# Approx 5% complete for target.fq
# Approx 10% complete for target.fq
# 如果输入的fastq文件名是target.fq，fastqc的输出的压缩文件将是target.fq_fastqc.zip。解压后，查看html格式的结果报告。

# 例如：
# 数据都在文件夹input中，可以在终端中切换到该文件夹下，输入
# fastqc -o /home/manager/rnaseq/output *.gz             # *.gz代表input文件夹中所有的gz压缩文件

# 运行完fastqc后，结果文件都会保存在output文件夹中，可以切换到output文件夹中，输入
# multiqc .
