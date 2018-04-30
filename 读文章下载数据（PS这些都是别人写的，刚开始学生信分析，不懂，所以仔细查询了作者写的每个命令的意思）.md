# 读文章拿到测序数据

数据来自于发表在Nature commmunication上的一篇文章 “Temporal dynamics of gene expression and histone marks at the Arabidopsis shoot meristem during flowerin”。原文用RNA-Seq的方式研究在开花阶段，芽分生组织在不同时期的基因表达变化。

实验设计： 4个时间段（0,1,2,3），分别有4个生物学重复，一共有16个样品。

# 1. 创建一个文件夹，用来存放FASTQ文件（公司返回的原始数据）
mkdir -p rna_practice/data/fastq

# 2. 获取样本信息
wget http://www.ebi.ac.uk/arrayexpress/files/E-MTAB-5130/E-MTAB-5130.sdrf.txt

# 3. 下载数据
# 通过head命令将样本信息文件的第一行输出，然后通过tr命令将输出的内容中的制表符（\t）用换行符（\n）替换，即每个字段变成了一行。nl表示列出前面输出内容的行号。通过grep命令搜索含有URI的内容，结果就会输出第33行内容，因为这行包含URI。
# head -n1 E-MTAB-5130.sdrf.txt | tr '\t' '\n' | nl | grep URI
# tail命令是将样本信息文件中的内容从第2行输出，然后通过cut命令获取第33行内容。xargs -i是用前面输出的内容替换字符串{}，由于第33行是文件下载地址，所以通过wget命令就可以将文件下载下来。
# tail -n +2 E-MTAB-5130.sdrf.txt | cut -f 33 | xargs -i wget {}

reference：https://github.com/shenmengyuan/RNA_seq_Biotrainee