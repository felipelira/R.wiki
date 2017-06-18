Welcome to the R wiki!

R
+library(vegan)
+library(RColorBrewer)
+library(gplots)
+#biocLite("Heatplus")
+library(Heatplus)
+library(vegan)
+library(RColorBrewer)
+library(phyloseq)
+library(ape)
+#libraries to calculate UniFrac
+library("doParallel")
+library("foreach")

# prepare data to rarefy the distribution of Otus in the samples
thomas_selected = read.table(file="selected.counts", sep="\t", header=T, row.names=1)
thomas_selected_df = data.frame(selected)
#min(colSums(selected_df))
#[1] 52994
thomas_selected_df_rarefied = t( rrarefy( t( selected_df), min( colSums( thomas_selected_df ) )))
#eliminate NULL values
thomas_selected_df_rarefied_noNULL = selected_df_rarefied[rowSums(selected_df_rarefied)>0,]
#write table contaning rarefied data
write.table(data.frame("Otus"=rownames(selected_df_rarefied_noNULL),selected_df_rarefied_noNULL), file="selected_df_rarefied_noNULL", sep='\t', quote=F, row.names=FALSE ) # ./selected_df_rarefied_noNULL 

